## Context

Fix 言語のエコシステムには現状 SSE クライアントが存在せず、`yaynu` プロジェクトが必要とする LLM ベンダーの streaming レスポンス（OpenAI Chat Completions の `stream=true`、Anthropic Messages の streaming、Vertex AI など）を消費できない。`httpc-fix` v0.2 で `Response::read_body_until` / `is_stream` / `with_no_read_timeout` がそろい、長時間のチャンク受信を素直に書ける土台が完成した。

本ライブラリは独立リポジトリ `ssec-fix` 上で開発するが、初版では `yaynu` 内の名前衝突を避け、また `yaynu` 専用の薄い拡張余地を残すために、すべてのコードを `Yaynu.Ssec` 名前空間配下に置く。将来 `Ssec` トップレベルへリネームすることは見据えるが本変更のスコープ外。

参照すべき仕様は WHATWG HTML Living Standard の Server-sent events セクション（とくに 9.2.6 / 9.2.7）。古い IETF ドラフトは参考程度で、ノーマティブな解釈は WHATWG に従う。

## Goals / Non-Goals

**Goals:**
- WHATWG 9.2.7 "Interpreting an event stream" の解釈ルールに完全準拠した、I/O 非依存の純粋関数パーサーを提供する。
- `httpc-fix` v0.2 の `Response::read_body_until` の上に、URL 一発で接続できる `EventSource` 風の高レベル API を提供する。
- 大多数の実サーバー（LLM API 含む）で動く実用最小版を v0.1.0 として提供する（フレーム境界は `\n\n` ベース）。
- パーサーを高レベル API から完全に分離し、サーバー側 SSE 実装や独自トランスポートからも再利用可能にする。
- LLM API 利用者が想定する Authorization ヘッダ等のカスタマイズ（`with_header`、`with_client`）を素直に受けられる API 形状にする。

**Non-Goals:**
- 自動再接続（v0.2 以降。`readyState` と retry ディレイの状態管理が必要で、本変更ではスコープ外）。
- `Last-Event-ID` ヘッダの自動送信（再接続と連動するため v0.2 以降）。
- CORS / withCredentials（サーバー側関心事のためクライアントには不要）。
- ブラウザ EventSource API との型レベル完全互換（イベントの **意味論** のみ合わせる）。
- `Yaynu` 名前空間からのリネームによるスタンドアローン化（将来別変更で実施）。

## Decisions

### Decision 1: パーサーは I/O 非依存の純粋関数として切り出す
- **採用**: `Yaynu.Ssec.Parser` は `split_frames : Array U8 -> (Array SseFrame, Array U8)` と `frame_to_event : SseFrame -> Option SseEvent` の 2 つの純粋関数を公開し、トランスポートに依存しない。
- **理由**: テストが容易（擬似バイト列で全分岐を網羅できる）、サーバー実装や別トランスポート（`tcp-fix` 直接など）への流用が将来効く、`httpc-fix` のバージョン更新からパーサーを切り離せる。
- **代替**: パーサーを `EventSource` 内のクロージャで持つ案もあるが、テスタビリティと再利用性で純粋関数公開が勝る。

### Decision 2: フレーム境界は v0.1 では `\n\n` のみで読み出す（最小版）
- **採用**: `EventSource` の内部ループは `Response::read_body_until("\n\n".get_bytes.pop_back, max_event_size)` で 1 フレーム単位に読む。CRLF / CR 区切りはパーサー側のフレーム再分割（`split_frames` が `\r\n\r\n` / `\r\r` も検出する）でカバーする。
- **理由**: LLM API、MDN の例、現実の SSE サーバーの大多数が `\n\n` 区切り。完全版（小チャンクをバッファリングして自前で 3 種境界を検出）は実装が複雑で、ライブテストで問題が出てから移行する方が ROI が高い。
- **代替**: 最初から完全版（`Response::read_body(n)` で小チャンク受信＋自前バッファリング）。これは本変更のリスク欄に Future work として明記し、スイッチ可能な設計（パーサー側で 3 種境界を扱える）を採用しておく。

### Decision 3: `connect` の戻り値は `IOFail (DynIterator (IOFail SseEvent))` 型
- **採用**: 接続段階のエラー（HTTP 送信失敗、非ストリーム応答）は外側の `IOFail` で、ストリーム中のエラー（チャンク読みエラー、サイズ超過）は内側 iterator の各要素 `IOFail SseEvent` で表現する。
- **理由**: 接続段階のエラーは明らかに別レイヤーで、ユーザーが接続成立後の処理（リソース確保等）を行う前に判別できるべき。ストリーム中のエラーは個別のイベントごとに分岐できる必要がある。
- **代替**: 全エラーを iterator 内 `IOFail` に統合（接続失敗も最初の `advance` で返す）。シンプルだが、ユーザーが接続成立を確認した上で iterator のオーナーシップを別関数に渡す典型パターンが書きづらい。

### Decision 4: `EventSource` は box struct、close は明示
- **採用**: `EventSource = box struct { client, request, max_event_size, _state }`。`_state` は最新の `Response` と内部バッファを保持する mutable なハンドル。`close : EventSource -> IO ()` を提供。
- **理由**: 長時間の TCP/TLS コネクションを抱えるため box にして共有・移送可能にする。明示 close でリーク防止が可能だが、忘れた場合も `Response` の destructor（`openssl-fix` / `tcp-fix` の fd 管理）でフォールバックされる。
- **代替**: with-resource 風の高階関数（`with_event_source : ... -> (DynIterator -> IO a) -> IO a`）。型は安全だが、ユーザーが iterator を別関数に渡す or 部分消費したい場合に窮屈になる。両方提供するのは v0.2 で検討。

### Decision 5: 1 フレームあたり最大バイト数（`max_event_size`）の必須化
- **採用**: デフォルト 1 MB。`with_max_event_size` で変更可能。`Response::read_body_until` の上限引数として使う。
- **理由**: 悪意あるサーバー or バグった実装が無限長のフレーム（境界バイト無し）を送ってくる場合のメモリ枯渇防止。LLM API の典型的な 1 イベントは数 KB なので 1 MB は十分余裕。
- **代替**: 上限なし（`I64::maximum` 相当）。デフォルトでの安全性が下がるため不採用。

### Decision 6: `id:` に NUL 文字を含むイベントは丸ごと無視するのではなく `id` フィールドのみ無視
- **採用**: WHATWG 仕様の文言は「If the field value does not contain U+0000 NULL, then set the last event ID buffer to the field value」で、NUL を含む場合は **id を更新しない**（イベント自体は dispatch される）。
- **理由**: 仕様の文字通り。指示書の「id に NUL 文字が含まれるイベントを無視」は表現が曖昧だが、仕様準拠を優先し「`id` フィールドだけ無視（None のまま）」とする。テストでこの解釈を明示する。
- **代替**: イベント全体を破棄する解釈もあり得るが、仕様逸脱なので不採用。

### Decision 7: 自動付与ヘッダは `Accept` と `Cache-Control` のみ
- **採用**: `EventSource::make` 時点で `Accept: text/event-stream` と `Cache-Control: no-cache` を request にセット。`with_no_read_timeout` も呼ぶ。
- **理由**: WHATWG が推奨する最小ヘッダセット。`User-Agent` などは `httpc-fix` 側のデフォルトに任せる。`Last-Event-ID` は v0.2 で扱う。
- **代替**: 何も自動付与しない案もあるが、ユーザーが毎回書くのは冗長。

## Risks / Trade-offs

- **[Risk] フレーム境界 `\n\n` のみ対応のため、CRLF / CR 区切りで送ってくるサーバーで 1 フレーム読み取りが進まない / 巨大バッファに溜まる** → `split_frames` 自体は 3 種境界に対応するため、`max_event_size` までバイトが溜まれば 1 回の `read_body_until` 呼び出しから複数フレームを取り出せる。それでも `\n\n` が来ない限り 1 回の read 呼び出しが帰ってこないため、CRLF 系サーバーでは事実上フリーズする可能性がある。Mitigation: README に既知制約として明記、ライブテストで `\n\n` 系の代表的サーバーをカバー、v0.2 で完全版に切り替え可能なパーサー API を温存。
- **[Risk] `httpc-fix` v0.2.0 が未公開の場合、本変更は実装着手不能** → Mitigation: 本変更の前提条件として v0.2.0 のリリースを `tasks.md` の冒頭タスクで確認する。リリース前なら本変更を待機状態にする。
- **[Risk] `EventSource::close` 忘れによるコネクションリーク** → Mitigation: `Response` 側の destructor で fd 解放されることを README に明記し、`with_event_source` 高階 API の追加を v0.2 で検討。
- **[Risk] `id:` の NUL 解釈で WHATWG ノーマティブと逸脱した実装が存在する場合、相互運用性に差** → Mitigation: 仕様準拠を優先しテストで明示。実利用で問題が出れば再検討。
- **[Risk] `Yaynu.Ssec` 名前空間にロックインすると、後日のスタンドアローン化時に `import` / `namespace` 全置換が発生** → Mitigation: モジュール分割（Event / Parser / EventSource）と公開シグネチャは標準ライブラリ化を見据えた形にしておく。リネーム作業自体は別変更で扱う。
- **[Trade-off] パーサー公開 vs 内部に閉じ込め**: 公開すると将来の API 安定化責務が発生するが、テストとサーバー側流用のメリットが大きい。`Yaynu.Ssec.Parser` として公開する。

## Migration Plan

新規ライブラリのため移行は不要。配布は以下の手順:

1. `httpc-fix` v0.2.0 が GitHub に公開されていることを確認する。
2. ローカルで `fix test`（および `SSEC_FIX_LIVE_TESTS=1 fix test`）がグリーンになることを確認する。
3. `fixproj.toml` の version を `0.1.0` に固定し、`v0.1.0` の git tag を打って push する。
4. `yaynu` 側からは git URL + tag で依存させる（fixlang-registry 登録は v0.2 以降に検討）。

ロールバック: タグを削除し、`yaynu` 側の依存指定を直前のリビジョンに戻す。コードは独立リポジトリのため `yaynu` への直接的な影響はない。

## Open Questions

- ~~ライブテスト用の公開 SSE エコーサーバーとして何を採用するか~~ → 解決: `sse.dev/test` が閉鎖されていたため、Wikimedia の `https://stream.wikimedia.org/v2/stream/recentchange` を採用した。RecentChange は高頻度の MediaWiki 編集イベントが継続的に流れるため、3 イベント受信と close 後の終端確認のどちらも安定して再現できる。将来的にレート制限や可用性の問題が出たら、`tests/` 配下に Fix で書いた最小 SSE サーバー（`text/event-stream` と `\n\n` 区切りのみを吐くレスポンスを `tcp-fix` で返す）を立てる方針に切り替える。
- `fixproj.toml` の `httpc-fix` 依存指定で、v0.2.0 系の上限をどこで切るか（`>= 0.2.0, < 0.3.0` のような範囲指定）。`fix` の依存解決機能の調査が必要（タスク `02-project-setup` で確認）。
- 将来のスタンドアローン化時に、`Yaynu.Ssec.*` を `Ssec.*` にリネームするか、互換 re-export モジュールを残すか。本変更では決めず、別変更で扱う。
