## ADDED Requirements

### Requirement: EventSource 型と構築関数

The system SHALL provide a box struct `Yaynu.Ssec.EventSource::EventSource` with at least the following observable conceptual fields:

- `client`: an `HttpClient` from `httpc-fix` used for sending the request.
- `request`: an `HttpRequest` configured to receive an event stream.
- `max_event_size`: an `I64` upper bound (in bytes) for any single SSE event.
- internal mutable state holding the live `Response` (when connected) and the carry-over byte buffer between reads.

The system SHALL provide the following constructors:

- `EventSource::make : String -> EventSource` — builds an `EventSource` for the given URL string. The URL string SHALL be parsed via `url-fix`. Invalid URLs SHALL surface as an error at `connect` time, not at construction time.
- `EventSource::make_url : Url -> EventSource` — builds an `EventSource` from an already-parsed `Url`.

Both constructors MUST set the following defaults on the underlying `HttpRequest`:

- HTTP method: `GET`.
- Header `Accept: text/event-stream`.
- Header `Cache-Control: no-cache`.
- `with_no_read_timeout` enabled (per `httpc-fix` v0.2 API), so that long-idle streams are not aborted by client-side read timeouts.
- `max_event_size` defaults to `1048576` (1 MiB).

#### Scenario: URL から EventSource を構築する
- **WHEN** `EventSource::make("https://example.com/events")` を呼ぶ
- **THEN** 戻り値の `EventSource` は構築段階ではエラーを返さず、`Accept` / `Cache-Control` ヘッダと no-read-timeout が設定された `HttpRequest` を内部に持つ

#### Scenario: 既にパース済みの Url から構築する
- **WHEN** `Url::parse("https://example.com/events")` で得た `Url` を `EventSource::make_url` に渡す
- **THEN** 戻り値の `EventSource` は `make` と同等の状態（同じ自動ヘッダとタイムアウト設定）を持つ

#### Scenario: 不正な URL は connect 時にエラーになる
- **WHEN** `EventSource::make("not-a-valid-url")` を構築し、続けて `connect` を呼ぶ
- **THEN** `connect` の戻り値は `IOFail` の失敗側（`err`）で、エラーメッセージに URL パース失敗の旨を含む

### Requirement: カスタマイズ用ビルダー関数

The system SHALL provide the following builder functions on `EventSource`:

- `with_client : HttpClient -> EventSource -> EventSource` — replaces the underlying `HttpClient`. Useful when the caller wants a pre-configured client (TLS settings, default Authorization, connection reuse policy).
- `with_header : String -> String -> EventSource -> EventSource` — appends a header `(name, value)` to the request. Calling it multiple times with the same name MUST follow `httpc-fix` semantics for `with_header` (additive — does not overwrite previous values unless that is the underlying behavior).
- `with_max_event_size : I64 -> EventSource -> EventSource` — overrides `max_event_size`. Negative or zero values SHALL be rejected at `connect` time as an error.

These functions MUST be pure with respect to network I/O (they do not open a connection).

#### Scenario: with_header で Authorization が付与される
- **WHEN** `EventSource::make("https://api.example.com/events").with_header("Authorization", "Bearer sk-abc")` を構築する
- **THEN** 戻り値の内部 `HttpRequest` は `Authorization: Bearer sk-abc` を含む

#### Scenario: with_max_event_size で上限を変更できる
- **WHEN** `EventSource::make(url).with_max_event_size(4 * 1024 * 1024)` を構築する
- **THEN** 戻り値の `EventSource` の `max_event_size` は `4194304` である

#### Scenario: with_max_event_size に 0 以下を渡すと connect でエラー
- **WHEN** `EventSource::make(url).with_max_event_size(0).connect` を呼ぶ
- **THEN** 戻り値は `IOFail` の失敗側で、エラーメッセージは max_event_size が無効である旨を含む

### Requirement: connect の戻り値型と接続セマンティクス

The system SHALL provide `EventSource::connect : EventSource -> IOFail (DynIterator (IOFail SseEvent))` with the following semantics:

1. Sends the configured `HttpRequest` via the underlying `HttpClient`.
2. If sending fails (DNS, TCP, TLS, HTTP framing), the outer `IOFail` resolves to `err` with a descriptive message.
3. If the `Response` returns but `Response::is_stream` is `false` (e.g., the server sent a non-streaming body), the outer `IOFail` resolves to `err` with a message stating that the response is not a stream.
4. On success, returns `ok(iter)` where `iter` yields:
   - `ok(event)` for each successfully parsed `SseEvent`.
   - `err(msg)` if a chunk read fails mid-stream OR if the parser receives more than `max_event_size` bytes without a frame boundary.
5. The iterator MUST terminate (return no more elements) when the server closes the connection cleanly (i.e., `Response::read_body_until` returns an empty `Array U8`).
6. After yielding an `err(msg)` element, the iterator MUST terminate on the next `advance`.

The internal read loop SHALL:

- Read frame-sized chunks via `Response::read_body_until` using a `\n\n` terminator and `max_event_size` as the upper bound.
- Pass each received chunk into `Yaynu.Ssec.Parser::split_frames`, prepending any carry-over bytes from the previous read.
- Convert each complete `SseFrame` via `Yaynu.Ssec.Parser::frame_to_event`, emitting `Some(SseEvent)` results as `ok(event)` to the iterator.
- Skip frames that produce `None` (comment-only frames, or frames without a `data:` line) without terminating the iterator.

#### Scenario: 通常のストリームで複数イベントを yield する
- **WHEN** サーバーが 3 つの `data: ...\n\n` ブロックを送り、その後コネクションを閉じる
- **THEN** `connect` が `ok(iter)` を返し、`iter` は `ok(event_1)`, `ok(event_2)`, `ok(event_3)` をこの順で yield し、4 回目の `advance` で終端する

#### Scenario: 接続失敗は外側 IOFail で返る
- **WHEN** `EventSource::make("https://nonexistent.invalid/events").connect` を呼ぶ
- **THEN** 戻り値の `IOFail` は `err` 側で、メッセージは送信失敗を示す

#### Scenario: 非ストリームレスポンスはエラー
- **WHEN** サーバーが `Content-Length` 付き通常レスポンスを返し、`Response::is_stream` が `false` になる
- **THEN** `connect` の戻り値は `err` で、メッセージはレスポンスがストリームでない旨を含む

#### Scenario: コメントのみのフレームはスキップされる
- **WHEN** サーバーが `: heartbeat\n\n` を送り、続けて `data: ping\n\n` を送る
- **THEN** iterator は最初のフレームをスキップし、`ok(event)` （`event="message", data="ping"`）を 1 回だけ yield してから次のフレームを待つ

#### Scenario: ストリーム中のチャンク読みエラーは err として yield される
- **WHEN** ストリーム受信中にネットワーク切断が発生する
- **THEN** iterator は次の `advance` で `err(msg)` を yield し、その次の `advance` で終端する

#### Scenario: max_event_size を超えるフレームはエラー
- **WHEN** サーバーが `max_event_size` バイトを超えても境界を含まないバイト列を送り続ける
- **THEN** iterator は `err(msg)` を yield し、メッセージはサイズ超過を示す

### Requirement: 明示的な close 関数

The system SHALL provide `EventSource::close : EventSource -> IO ()` that closes the underlying `Response` (and its TCP/TLS resources), making it safe to abandon the iterator partway through consumption.

The function MUST:

- Be idempotent: calling it after the iterator has already terminated, or calling it twice, MUST NOT raise an error.
- Not require that the iterator be drained first.
- Release the network connection so that no further bytes are read from the server.

#### Scenario: 受信途中で close するとリソースが解放される
- **WHEN** `connect` で得た iterator から 1 イベントだけ消費した後、`EventSource::close` を呼ぶ
- **THEN** 戻り値の `IO ()` は失敗せず、以降サーバーからの読み取りは行われない

#### Scenario: close を 2 回呼んでもエラーにならない
- **WHEN** `EventSource::close` を 2 回連続で呼ぶ
- **THEN** いずれの呼び出しも例外なく完了する

#### Scenario: iterator 終了後の close も問題なく動く
- **WHEN** iterator を使い切ってから `EventSource::close` を呼ぶ
- **THEN** 例外なく完了する

### Requirement: 公開ファサードからの再エクスポート

The system SHALL re-export the `EventSource` type and the functions `make`, `make_url`, `with_client`, `with_header`, `with_max_event_size`, `connect`, `close` from the `Yaynu.Ssec` facade, so that downstream code can `import Yaynu.Ssec` alone to use the high-level API.

#### Scenario: ファサード経由で全 API が利用できる
- **WHEN** `import Yaynu.Ssec` だけを書いたモジュールから上記 7 関数と `EventSource` 型を参照する
- **THEN** すべて未定義エラーを起こさずに解決される
