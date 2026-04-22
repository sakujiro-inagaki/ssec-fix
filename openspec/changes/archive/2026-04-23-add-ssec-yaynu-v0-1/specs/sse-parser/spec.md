## ADDED Requirements

### Requirement: SseFrame 型

The system SHALL define `Yaynu.Ssec.Parser::SseFrame` as a type alias of `Array String`, where each element is one logical line within a single SSE event frame, with the trailing line terminator (`\n`, `\r\n`, or `\r`) removed.

#### Scenario: 空行を含まないことを表現する
- **WHEN** あるフレームを `SseFrame` として表現する
- **THEN** 配列の要素は **改行を含まない** 行の集まりであり、空の `SseFrame`（要素数 0）も合法な値である

### Requirement: split_frames によるバイト列のフレーム分割

The system SHALL provide `Yaynu.Ssec.Parser::split_frames : Array U8 -> (Array SseFrame, Array U8)` as a pure function that consumes a byte buffer and returns:

1. An ordered array of complete frames (each a `SseFrame`) found in the buffer.
2. The trailing bytes that did not form a complete frame yet, intended to be prepended to the next chunk of bytes received from the network.

The function MUST:

- Strip a leading UTF-8 BOM (`0xEF 0xBB 0xBF`) **only** when it appears at the very beginning of the input — never inside subsequent chunks. (Callers reuse the function on the carry buffer; therefore BOM stripping MUST be a no-op when the BOM bytes are absent.)
- Treat any of `\n\n`, `\r\n\r\n`, `\r\r`, and the mixed sequences `\n\r\n`, `\r\n\n`, `\r\n\r`, `\n\r` (within the bounds of the WHATWG line-end pairing rules) as a frame boundary.
- Within a frame, treat each of `\n`, `\r\n`, `\r` as a single line terminator.
- Preserve the **order** of frames as they appear in the input.
- Be a pure function (no I/O, no mutation visible to the caller).

#### Scenario: 単一フレームを LF 区切りで分割する
- **WHEN** 入力が `"data: foo\n\n"` のバイト列である
- **THEN** 戻り値は `([["data: foo"]], [])` である（フレーム数 1、持ち越し空）

#### Scenario: 連続する 2 フレームを LF 区切りで分割する
- **WHEN** 入力が `"data: foo\n\ndata: bar\n\n"` のバイト列である
- **THEN** 戻り値は `([["data: foo"], ["data: bar"]], [])` である

#### Scenario: 末尾が未完了のフレームは持ち越される
- **WHEN** 入力が `"data: foo\n\ndata: bar"` のバイト列である
- **THEN** 戻り値の第 1 要素は `[["data: foo"]]`、第 2 要素は `"data: bar"` のバイト列である

#### Scenario: CRLF 区切りに対応する
- **WHEN** 入力が `"data: foo\r\n\r\n"` のバイト列である
- **THEN** 戻り値は `([["data: foo"]], [])` である

#### Scenario: CR のみ区切りに対応する
- **WHEN** 入力が `"data: foo\r\r"` のバイト列である
- **THEN** 戻り値は `([["data: foo"]], [])` である

#### Scenario: UTF-8 BOM が先頭にあっても正しく分割する
- **WHEN** 入力が `[0xEF, 0xBB, 0xBF] ++ "data: foo\n\n".get_bytes` のバイト列である
- **THEN** 戻り値は `([["data: foo"]], [])` である（BOM は最初の `data` 行に紛れ込まない）

#### Scenario: 持ち越しバイト列に BOM 検出を再適用しない
- **WHEN** 入力が `[0xEF, 0xBB, 0xBF]` のみ（BOM だけで本文なし）である
- **THEN** 戻り値は `([], [])` である（BOM が剥がされた結果、持ち越しバイトも空となり、次回呼び出し時に BOM 除去が再実行されてはならない）

#### Scenario: 空入力は何も返さない
- **WHEN** 入力が空のバイト列である
- **THEN** 戻り値は `([], [])` である

#### Scenario: コメント行のみのフレームも 1 フレームとして返す
- **WHEN** 入力が `": heartbeat\n\n"` のバイト列である
- **THEN** 戻り値は `([[":  heartbeat".some_comment_form]], [])` 相当で、フレーム数は 1 である（行内容の `:` を含む生文字列をそのまま `SseFrame` の要素として保持する）

### Requirement: frame_to_event による 1 フレームのイベント化

The system SHALL provide `Yaynu.Ssec.Parser::frame_to_event : SseFrame -> Option SseEvent` as a pure function that interprets a single SSE frame according to WHATWG HTML Living Standard §9.2.7 "Interpreting an event stream".

The function MUST implement the following rules:

1. **コメント行**: 行が `:` で始まる場合、その行は完全に無視する。
2. **フィールドのパース**:
   - 行内に `:` が含まれない場合、行全体をフィールド名とし、値は空文字列とする。
   - 行内に `:` が含まれる場合、最初の `:` までをフィールド名、残りを値とする。
   - 値の先頭が `U+0020 SPACE` 1 文字なら、その 1 文字だけ除去する（2 文字目以降のスペースは保持）。
3. **フィールド名の解釈**:
   - `event`: イベント名バッファに格納（最後の値が勝ち）。
   - `data`: data バッファの末尾に値を追加し、その後 `\n` を追加する。
   - `id`: 値が `U+0000 NULL` を含まなければ id バッファに格納する。NUL を含む場合は **id バッファを更新しない**（イベント自体は dispatch される）。
   - `retry`: 値が ASCII 数字のみで構成されるなら 10 進数として解釈し retry バッファに格納する。それ以外は無視する。
   - 上記以外のフィールド名は無視する。
4. **dispatch**:
   - data バッファが一度も書き込まれなかった場合、イベントを発火しない（`None` を返す）。
   - data バッファが書き込まれた場合（空文字列も含む）、イベントを発火する:
     - `event` フィールドはイベント名バッファ（未指定時は `"message"`）。
     - `data` フィールドは data バッファの末尾の `\n` 1 文字を取り除いた値。
     - `id` フィールドは id バッファ（`Option String`）。
     - `retry` フィールドは retry バッファ（`Option I64`）。

#### Scenario: data 行のみのフレーム
- **WHEN** `frame_to_event(["data: hello"])` を呼ぶ
- **THEN** 戻り値は `Some` で、内部の `SseEvent` は `event="message"`, `data="hello"`, `id=None`, `retry=None` である

#### Scenario: event と data の組
- **WHEN** `frame_to_event(["event: update", "data: hello"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` は `event="update"`, `data="hello"` である

#### Scenario: data の複数行は \n で連結される
- **WHEN** `frame_to_event(["data: line1", "data: line2"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` の `data` は `"line1\nline2"` である

#### Scenario: id フィールドの取り込み
- **WHEN** `frame_to_event(["id: 42", "data: x"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` は `id == Some("42")` を持つ

#### Scenario: retry フィールドの取り込み
- **WHEN** `frame_to_event(["retry: 5000", "data: x"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` は `retry == Some(5000)` を持つ

#### Scenario: retry の数値以外は無視される
- **WHEN** `frame_to_event(["retry: abc", "data: x"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` は `retry == None` を持ち、データ部分は `"x"` で dispatch される

#### Scenario: コメント行のみのフレームは dispatch されない
- **WHEN** `frame_to_event([": comment"])` を呼ぶ
- **THEN** 戻り値は `None` である

#### Scenario: data 行が一度も無いフレームは dispatch されない
- **WHEN** `frame_to_event(["event: ping"])` を呼ぶ
- **THEN** 戻り値は `None` である

#### Scenario: data: のみは空文字列で dispatch される
- **WHEN** `frame_to_event(["data:"])` を呼ぶ
- **THEN** 戻り値は `Some` で、`SseEvent` の `data == ""` である

#### Scenario: 値の先頭スペースは 1 つだけ除去される
- **WHEN** `frame_to_event(["data:  hello"])` を呼ぶ（コロン直後にスペース 2 つ）
- **THEN** 戻り値の `SseEvent` の `data` は `" hello"`（先頭スペース 1 つ残る）である

#### Scenario: 未知のフィールド名は無視される
- **WHEN** `frame_to_event(["unknown: field", "data: x"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` の `data` は `"x"` であり、`unknown` フィールドの存在は出力に影響しない

#### Scenario: id の値に NUL を含む場合は id だけ無視される
- **WHEN** `frame_to_event(["id: with\u{0000}nul", "data: x"])` を呼ぶ
- **THEN** 戻り値は `Some` で、`SseEvent` の `id == None`（id 更新がスキップされた）かつ `data == "x"` で dispatch される

#### Scenario: フィールド名のみで `:` がない行は値が空文字列として扱われる
- **WHEN** `frame_to_event(["data", "data: x"])` を呼ぶ
- **THEN** 戻り値の `SseEvent` の `data` は `"\nx"` である（最初の `data` 行が空値、`\n` 連結を経て 2 行目の `x`）

### Requirement: パーサーモジュールの公開

The system SHALL expose `Yaynu.Ssec.Parser::split_frames`, `Yaynu.Ssec.Parser::frame_to_event`, and the `SseFrame` type as part of the library's public API, and re-export them from the `Yaynu.Ssec` facade.

#### Scenario: パーサー API がファサードから利用できる
- **WHEN** `import Yaynu.Ssec` のみを書いたモジュールから `Yaynu.Ssec::split_frames` 等を参照する
- **THEN** すべて未定義エラーを起こさずに解決される
