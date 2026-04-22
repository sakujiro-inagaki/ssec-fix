## ADDED Requirements

### Requirement: SseEvent 型の構造

The system SHALL provide a struct type `SseEvent` in `Yaynu.Ssec.Event` with exactly the four fields below, representing one dispatched Server-Sent Event:

| Field   | Type            | Meaning                                                                |
|---------|-----------------|------------------------------------------------------------------------|
| `event` | `String`        | Event name. Defaults to `"message"` when no `event:` field appeared.   |
| `data`  | `String`        | Event payload. Multiple `data:` lines are joined with `"\n"`.          |
| `id`    | `Option String` | Last event id provided by the server. `None` when no valid `id:` seen. |
| `retry` | `Option I64`    | Reconnection delay in milliseconds. `None` when no valid `retry:` seen.|

The struct MUST be exported as `Yaynu.Ssec.Event::SseEvent` and re-exported from the `Yaynu.Ssec` facade.

#### Scenario: 全フィールドにアクセスできる
- **WHEN** ある `SseEvent` 値 `e` が `event="update", data="hello", id=Some("42"), retry=Some(5000)` で構築される
- **THEN** `e.@event == "update"`、`e.@data == "hello"`、`e.@id == Some("42")`、`e.@retry == Some(5000)` が成り立つ

#### Scenario: フィールドの順序と数が固定されている
- **WHEN** `SseEvent` を struct リテラルで構築する
- **THEN** 4 フィールド（`event`, `data`, `id`, `retry`）以外を要求せず、これらすべてを要求する

### Requirement: SseEvent::empty コンストラクタ

The system SHALL provide `Yaynu.Ssec.Event::SseEvent::empty : SseEvent` as the default value used by parsers before any field has been read. Its values SHALL be:

- `event = "message"`
- `data = ""`
- `id = None`
- `retry = None`

#### Scenario: 既定値が WHATWG 仕様の初期状態と一致する
- **WHEN** `SseEvent::empty` の各フィールドを参照する
- **THEN** `event` は `"message"`、`data` は空文字列、`id` は `None`、`retry` は `None` である

### Requirement: SseEvent::to_string の出力

The system SHALL provide `Yaynu.Ssec.Event::SseEvent::to_string : SseEvent -> String`, intended for debugging / logging output.

The returned string MUST:

- Be a single human-readable line (no leading/trailing newlines).
- Always include the `event` and `data` fields.
- Include `id` and `retry` only when they are `Some`.
- Be unambiguous about empty-string `data` (e.g., not be confused with a missing field).

The exact textual format is implementation-defined but MUST be stable enough for assertion in tests.

#### Scenario: 必須フィールドのみのイベントを文字列化する
- **WHEN** `SseEvent { event="message", data="hello", id=None, retry=None }` を `to_string` する
- **THEN** 戻り値は単一行で、`message` と `hello` を含み、`id` や `retry` の名前は含まない

#### Scenario: 全フィールドを持つイベントを文字列化する
- **WHEN** `SseEvent { event="update", data="payload", id=Some("42"), retry=Some(5000) }` を `to_string` する
- **THEN** 戻り値は単一行で、`update`、`payload`、`42`、`5000` をすべて含む

#### Scenario: data が空文字列のイベントが識別可能である
- **WHEN** `SseEvent { event="message", data="", id=None, retry=None }` を `to_string` する
- **THEN** 戻り値は `data` フィールドが存在することを表現する（例: `data=""` のような形）であり、データ未指定と区別できる

### Requirement: 公開ファサードからの再エクスポート

The system SHALL re-export `SseEvent` (the type), `SseEvent::empty`, and `SseEvent::to_string` from the `Yaynu.Ssec` module so that downstream code can `import Yaynu.Ssec` alone and obtain the full event type API.

#### Scenario: ファサード経由で型と関数が参照できる
- **WHEN** `import Yaynu.Ssec` のみを書いたモジュールから `SseEvent`、`SseEvent::empty`、`SseEvent::to_string` を参照する
- **THEN** いずれも未定義エラーを起こさずに解決される
