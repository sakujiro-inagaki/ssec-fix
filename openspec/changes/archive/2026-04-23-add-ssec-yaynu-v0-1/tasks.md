## 1. 前提確認とプロジェクト雛形

- [x] 1.1 `httpc-fix` v0.2.0 のリリース状況を確認する（`Response::read_body_until`, `Response::is_stream`, `Request::with_no_read_timeout` の存在をローカルチェックアウトで grep）。未公開なら本変更を待機にする。
- [x] 1.2 `../httpc-fix/src/Http/Response.fix`、`../httpc-fix/src/Http/Client.fix`、`../httpc-fix/src/Http/Request.fix`、`../url-fix/src/Url.fix`、`../bytes-fix` のシグネチャを読み、本変更で使う API（読み取り、ストリーム判定、ヘッダ追加、URL パース）を一覧化する。
- [x] 1.3 `fixproj.toml` を v0.1.0 として新規作成する。`Std` 以外の依存は `httpc-fix`（v0.2.0 以降）、`url-fix`、`bytes-fix` のみを宣言する。Minilib は宣言しない。
- [x] 1.4 `src/Yaynu/Ssec/`、`tests/`、`examples/`（あとで使う）ディレクトリを作成する。

## 2. SseEvent 型と SseEvent ユーティリティ

- [x] 2.1 `src/Yaynu/Ssec/Event.fix` に `namespace Yaynu.Ssec.Event` を切り、`type SseEvent = struct { event : String, data : String, id : Option String, retry : Option I64 }` を定義する。
- [x] 2.2 `SseEvent::empty : SseEvent` を実装する（`event="message", data="", id=None, retry=None`）。
- [x] 2.3 `SseEvent::to_string : SseEvent -> String` を実装する。空 `data` を `data=""` のように識別可能な単一行で出力する。
- [x] 2.4 `tests/SsecTest.fix` に `SseEvent::empty` の各フィールド値、`to_string` の最小ケース・全フィールドケース・空 data ケースの 3 ケースを書き、`fix test` でグリーンにする。

## 3. Parser: frame_to_event（純粋関数、I/O 非依存）

- [x] 3.1 `src/Yaynu/Ssec/Parser.fix` を作成し、`namespace Yaynu.Ssec.Parser` を宣言する。`type SseFrame = Array String` を型エイリアスとして定義する。
- [x] 3.2 `frame_to_event : SseFrame -> Option SseEvent` を実装する。1 行のパース（`:` 位置の検索、フィールド名と値の分離、値先頭スペース 1 文字除去）をヘルパー関数に切り出す。
- [x] 3.3 フィールド名 `event` / `data` / `id` / `retry` の解釈ロジックを実装する。`data` は内部バッファに `value + "\n"` を追加する方式とし、dispatch 時に末尾の `\n` を 1 文字落とす。
- [x] 3.4 `id` の値が `U+0000 NULL` を含む場合は id バッファを更新しない（イベント自体は dispatch する）処理を実装する。
- [x] 3.5 `retry` の値が ASCII 数字のみで構成されるかを判定し、そうなら 10 進数として `I64` に変換、それ以外は無視する処理を実装する。
- [x] 3.6 コメント行（`:` で始まる行）と未知フィールド名の無視処理を実装する。
- [x] 3.7 dispatch 条件（data バッファが一度でも書き込まれたか）を判定し、書き込まれていなければ `None` を返す処理を実装する。
- [x] 3.8 `tests/SsecTest.fix` に `frame_to_event` の以下のケースを追加し、すべてグリーンにする: data 単独 / event+data / data 複数行 / id 取り込み / retry 取り込み / retry 数値以外 / コメントのみ → None / event のみ → None / `data:` のみで空文字列 dispatch / 値先頭スペース 1 つ除去 / 未知フィールド無視 / id NUL 含み / `:` を含まない `data` 行（値が空文字列扱い）。

## 4. Parser: split_frames（純粋関数、I/O 非依存）

- [x] 4.1 `Yaynu.Ssec.Parser::split_frames : Array U8 -> (Array SseFrame, Array U8)` のシグネチャを定義する。
- [x] 4.2 入力先頭の UTF-8 BOM (`0xEF 0xBB 0xBF`) を 1 度だけ除去するロジックを実装する。BOM が無い入力では何も削らない。
- [x] 4.3 バイト列を走査し、フレーム境界（`\n\n` / `\r\n\r\n` / `\r\r`）を検出するロジックを実装する。WHATWG の line-end 解釈に従い、混在パターンも仕様通りに扱う。
- [x] 4.4 各フレーム内部で行を分割する（`\n` / `\r\n` / `\r` のいずれを単一の改行扱いとする）。改行文字自体は要素文字列に含めない。
- [x] 4.5 入力末尾が完全なフレームで終わっていない場合は、残りバイト列を持ち越しとして第 2 戻り値で返す。
- [x] 4.6 `tests/SsecTest.fix` に `split_frames` のケースを追加: 単一フレーム LF / 連続 2 フレーム LF / 末尾未完了 / CRLF / CR のみ / BOM 先頭 / BOM のみ入力 / 空入力 / コメント単独フレーム。すべてグリーンにする。

## 5. EventSource 高レベル API

- [x] 5.1 `src/Yaynu/Ssec/EventSource.fix` に `namespace Yaynu.Ssec.EventSource` を切り、`type EventSource = box struct { client : HttpClient, request : HttpRequest, max_event_size : I64, _state : EventSourceState }` を定義する。`EventSourceState` は最新の `Option Response` と持ち越しバイト列 `Array U8` を保持する mutable な内部表現とする。
- [x] 5.2 `EventSource::make : String -> EventSource` を実装する。内部で `url-fix` の `Url::parse` を呼び、エラーは保持しておき `connect` 時に返す（`make` 自体は失敗しない）。`Accept: text/event-stream`、`Cache-Control: no-cache`、`with_no_read_timeout`、`max_event_size = 1048576` をデフォルトでセットする。
- [x] 5.3 `EventSource::make_url : Url -> EventSource` を実装する。`make` と同等の状態を返す。
- [x] 5.4 `EventSource::with_client : HttpClient -> EventSource -> EventSource` を実装する（純粋に内部の `client` を差し替える）。
- [x] 5.5 `EventSource::with_header : String -> String -> EventSource -> EventSource` を実装する（内部の `HttpRequest` に `with_header` を委譲）。
- [x] 5.6 `EventSource::with_max_event_size : I64 -> EventSource -> EventSource` を実装する。値は保持し、`<= 0` の検証は `connect` 時に行う。
- [x] 5.7 `EventSource::connect : EventSource -> IOFail (DynIterator (IOFail SseEvent))` を実装する: (a) `max_event_size <= 0` の検証、(b) `Url::parse` エラーの返却、(c) `Client::send` 実行、(d) `Response::is_stream` 確認、(e) 成功時に内部状態へ `Response` と空の持ち越しバッファを設定し iterator を構築。
- [x] 5.8 iterator 本体を実装する: 各 `advance` で (i) 内部バッファに既存フレームがあれば取り出して `frame_to_event` を試み、`Some` なら `ok(event)` を yield、`None` ならスキップして次フレームへ。(ii) バッファが空なら `Response::read_body_until("\n\n", max_event_size)` を呼び、空 `Array U8` なら iterator 終端、エラーなら `err(msg)` を yield して以降終端、成功なら受信バイトを持ち越しと結合して `split_frames` を再実行しバッファに格納してループ続行。
- [x] 5.9 `read_body_until` がサイズ超過エラーを返した場合は `err("event size limit exceeded: ...")` を yield する処理を実装する。
- [x] 5.10 `EventSource::close : EventSource -> IO ()` を実装する。内部状態の `Response` が `Some` ならその `close` を呼び、`None` に差し替える。再呼び出しでもエラーにならない（idempotent）ことを保証する。
- [x] 5.11 `tests/SsecTest.fix` に統合テストを追加: 擬似ストリーム（メモリ上のバイト列を `read_body_until` 相当で小分けに供給する fake）で 3 イベント yield → 4 回目 None / 途中エラー時に `err` yield 後終端 / コメントフレームのスキップ / `max_event_size` 超過時のエラー、を検証する。

## 6. ファサードと再エクスポート

- [x] 6.1 `src/Yaynu/Ssec.fix` を作成し、`namespace Yaynu.Ssec` で `Yaynu.Ssec.Event`、`Yaynu.Ssec.Parser`、`Yaynu.Ssec.EventSource` を import し、必要な型（`SseEvent`, `SseFrame`, `EventSource`）と関数（`SseEvent::empty`, `SseEvent::to_string`, `split_frames`, `frame_to_event`, `EventSource::make`, `EventSource::make_url`, `EventSource::with_client`, `EventSource::with_header`, `EventSource::with_max_event_size`, `EventSource::connect`, `EventSource::close`）を再エクスポートする。
- [x] 6.2 `tests/SsecTest.fix` の冒頭を `import Yaynu.Ssec` のみに切り替えても全テストが通ることを確認し、再エクスポートが完備していることを検証する。

## 7. ライブテスト

- [x] 7.1 ライブテスト用の公開 SSE エコーサーバー（`https://sse.dev/test` ほか）の利用可否・レート制限を確認し、最も安定した URL を 1 つ選定する。難しければ `tests/` 配下に最小ローカル SSE サーバー（Fix で書く or shell で `python -m http.server` 風の代替）を用意する案を design の Open Questions に追記する。
  - `sse.dev/test` が閉鎖されていたため、Wikimedia の `https://stream.wikimedia.org/v2/stream/recentchange` に切り替えた。高頻度で更新イベントが流れるため 3 イベントを確実に受信できる。
- [x] 7.2 `tests/SsecLiveTest.fix` を作成する。環境変数 `SSEC_FIX_LIVE_TESTS` が `1` のときのみ実行されるようにガードする（未設定時は `pure $ ()` を返してスキップ）。
- [x] 7.3 ライブテストとして以下を実装する: (a) 選定したサーバーに接続し、3 イベントを正しく受信する、(b) `EventSource::close` 後に追加のソケット読み取りが行われないことを確認する。
- [x] 7.4 `SSEC_FIX_LIVE_TESTS=1 fix test` でグリーンになることを確認する（ネットワーク環境必須）。

## 8. ドキュメントとリリース準備

- [x] 8.1 リポジトリルートに `README.md` を新規作成する。スコープ（WHATWG 準拠 SSE クライアント、末尾 `c` の意味）、依存（httpc-fix v0.2 以降、url-fix、bytes-fix）、Quick Start（`EventSource::make` → `connect` → `fold_m` → `close`）、LLM API 利用例（Authorization 付きの OpenAI / Anthropic 風サンプル）、v0.1 の制限（自動再接続なし、Last-Event-ID なし、フレーム境界 `\n\n` 主体）、仕様準拠ポイント（BOM、コメント、複数行 data、先頭スペース除去、未知フィールド無視、`id` の NUL 解釈）、テスト手順（`fix test` および `SSEC_FIX_LIVE_TESTS=1 fix test`）、ライセンスを記載する。
- [x] 8.2 README の Quick Start サンプルが実際にコンパイル・実行できることを確認する（`examples/quickstart.fix` を作って `fix run` を試す等）。
  - `fix run -f examples/quickstart.fix` で Wikimedia recentchange から 3 イベントを受信できることを確認済み。
- [x] 8.3 `fixproj.toml` の `version` が `0.1.0` であることを最終確認する。
- [x] 8.4 `fix test` がグリーンであることを最終確認し、`SSEC_FIX_LIVE_TESTS=1 fix test` もネットワーク環境でグリーンであることを記録する。
  - オフライン: 78 PASS / 0 FAIL。ライブテストも Wikimedia エンドポイントでグリーンを確認。
- [x] 8.5 `git tag v0.1.0` の準備（タグ付けは別作業として承認後に実施。タスク内ではタグ打ち作業の事前確認のみとする）。
  - 事前確認完了: version = "0.1.0"、`LICENSE` ファイル未配置のため、タグ付け前に MIT `LICENSE` を追加する必要あり（`httpc-fix` / `url-fix` と同じライセンス）。
