## Why

The `yaynu` プロジェクトでは、OpenAI / Anthropic / Vertex AI など LLM ベンダーの streaming レスポンス（`text/event-stream`）を消費する必要があり、Fix 言語向けの SSE クライアントが存在しないため新規に実装する。`httpc-fix` v0.2 で `Response::read_body_until` などのストリーミング API が整ったことで、その上に WHATWG HTML Living Standard 準拠のパーサーと `EventSource` 風の高レベル API を構築できる土台が揃った。本ライブラリは将来的に `ssec-fix` としてスタンドアローン化する前提だが、初版は `yaynu` 内部での利用に専念するため `Yaynu` 名前空間配下に置く。

## What Changes

- 新規ライブラリ `ssec`（リポジトリ `ssec-fix`）の v0.1.0 を作成する。コードは初版では `Yaynu.Ssec` 名前空間配下に置く（公開ファサード `Yaynu.Ssec`、サブモジュール `Yaynu.Ssec.Event` / `Yaynu.Ssec.Parser` / `Yaynu.Ssec.EventSource`）。
- 4 フィールド（`event` / `data` / `id` / `retry`）を持つ `SseEvent` 型と、純粋関数のパーサー（`split_frames`, `frame_to_event`）を提供する。
- WHATWG 仕様の主要解釈ルールに準拠する:
  - UTF-8 BOM 除去、`\r\n` / `\n` / `\r` の 3 種類の改行サポート
  - `:` で始まるコメント行の無視
  - `data:` 複数行の `\n` 連結、空行での dispatch
  - フィールド値先頭スペース 1 つだけ除去、`retry:` の数値以外は無視、`id:` に NUL 文字を含むイベントの無視
- `httpc-fix` v0.2.0 以降の `Response::read_body_until` を用いた高レベル API `EventSource` を提供する。`make` / `with_client` / `with_header` / `with_max_event_size` / `connect` / `close` をサポートし、`connect` は `DynIterator (IOFail SseEvent)` を返す。
- `fixproj.toml` の依存に `httpc-fix` v0.2.0+、`url-fix`、`bytes-fix`（`Std` 以外、Minilib は使わない）を宣言する。
- 単体テスト（純粋関数）とライブテスト（環境変数 `SSEC_FIX_LIVE_TESTS=1` で有効化）を整備し、`README.md` に Quick Start と LLM API 利用例を載せる。
- v0.1 の **非対応**（明示的に含めない）: 自動再接続、`Last-Event-ID` ヘッダの自動送信、CORS / withCredentials、ブラウザ EventSource API との型レベル完全互換。

## Capabilities

### New Capabilities
- `sse-event-model`: SSE イベントを表現するデータ型 `SseEvent` と、デフォルト値・文字列化のユーティリティ。パーサー・高レベル API 双方の共通契約。
- `sse-parser`: WHATWG HTML Living Standard 9.2.6 / 9.2.7 に準拠した、I/O 非依存の純粋関数パーサー。`split_frames`（バイト列 → フレーム列＋持ち越しバイト）と `frame_to_event`（フレーム → イベント）を提供。
- `sse-event-source`: `httpc-fix` v0.2 の上に構築する高レベルストリーミングクライアント。URL から接続を開き、`DynIterator (IOFail SseEvent)` を返し、明示クローズでコネクションを解放する。

### Modified Capabilities
（該当なし。`openspec/specs/` 配下に既存 capability は存在しない。）

## Impact

- **新規コード**: `src/Yaynu/Ssec.fix`（ファサード）、`src/Yaynu/Ssec/Event.fix`、`src/Yaynu/Ssec/Parser.fix`、`src/Yaynu/Ssec/EventSource.fix`。
- **新規テスト**: `tests/SsecTest.fix`（純粋関数の単体テスト＋擬似ストリームの統合テスト）、`tests/SsecLiveTest.fix`（`SSEC_FIX_LIVE_TESTS=1` で実行されるネットワーク経由のテスト）。
- **設定**: `fixproj.toml` を v0.1.0 として作成。依存に `httpc-fix` v0.2.0+、`url-fix`、`bytes-fix` を宣言。`Minilib` には依存しない。
- **ドキュメント**: ルート直下の `README.md` を新規作成（スコープ、依存、Quick Start、LLM API 利用例、v0.1 の制限、仕様準拠ポイント、テスト手順、ライセンス）。
- **外部依存の前提**: `httpc-fix` v0.2.0 以降が公開済みであること（`Response::read_body_until` / `is_stream` / `with_no_read_timeout` がそのバージョンで利用可能）。リリース前であれば本変更の実装着手は v0.2.0 公開後にずれる。
- **将来のスタンドアローン化**: 初版は `Yaynu` 名前空間配下に置くため、後日 `Ssec` トップレベルへ移す際にすべての `import` / `namespace` 宣言の置換が発生する。本変更ではそのリネーム作業は行わない。
