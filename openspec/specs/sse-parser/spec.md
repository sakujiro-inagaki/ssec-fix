# sse-parser Specification

## Purpose

Defines the I/O-independent, pure-functional parsing layer that converts raw byte buffers received from an SSE stream into dispatched `SseEvent` values, following WHATWG HTML Living Standard §9.2.7 "Interpreting an event stream". This capability is consumed by the `sse-event-source` capability and MAY be reused by any other transport that produces SSE-formatted byte streams.

## Requirements

### Requirement: SseFrame type

The system SHALL define `Yaynu.Ssec.Parser::SseFrame` as a type alias of `Array String`, where each element is one logical line within a single SSE event frame, with the trailing line terminator (`\n`, `\r\n`, or `\r`) removed.

#### Scenario: The representation carries no line terminators
- **WHEN** representing a frame as an `SseFrame`
- **THEN** the array elements are a collection of lines with **no embedded newlines**, and an empty `SseFrame` (length 0) is also a legal value

### Requirement: split_frames splits a byte buffer into frames

The system SHALL provide `Yaynu.Ssec.Parser::split_frames : Array U8 -> (Array SseFrame, Array U8)` as a pure function that consumes a byte buffer and returns:

1. An ordered array of complete frames (each a `SseFrame`) found in the buffer.
2. The trailing bytes that did not form a complete frame yet, intended to be prepended to the next chunk of bytes received from the network.

The function MUST:

- Strip a leading UTF-8 BOM (`0xEF 0xBB 0xBF`) **only** when it appears at the very beginning of the input — never inside subsequent chunks. (Callers reuse the function on the carry buffer; therefore BOM stripping MUST be a no-op when the BOM bytes are absent.)
- Treat any of `\n\n`, `\r\n\r\n`, `\r\r`, and the mixed sequences `\n\r\n`, `\r\n\n`, `\r\n\r`, `\n\r` (within the bounds of the WHATWG line-end pairing rules) as a frame boundary.
- Within a frame, treat each of `\n`, `\r\n`, `\r` as a single line terminator.
- Preserve the **order** of frames as they appear in the input.
- Be a pure function (no I/O, no mutation visible to the caller).

#### Scenario: Split a single LF-delimited frame
- **WHEN** the input byte buffer is `"data: foo\n\n"`
- **THEN** the return value is `([["data: foo"]], [])` (one frame, empty carry)

#### Scenario: Split two consecutive LF-delimited frames
- **WHEN** the input byte buffer is `"data: foo\n\ndata: bar\n\n"`
- **THEN** the return value is `([["data: foo"], ["data: bar"]], [])`

#### Scenario: A trailing incomplete frame is carried over
- **WHEN** the input byte buffer is `"data: foo\n\ndata: bar"`
- **THEN** the first element of the return value is `[["data: foo"]]` and the second element is the byte buffer `"data: bar"`

#### Scenario: CRLF delimiters are supported
- **WHEN** the input byte buffer is `"data: foo\r\n\r\n"`
- **THEN** the return value is `([["data: foo"]], [])`

#### Scenario: CR-only delimiters are supported
- **WHEN** the input byte buffer is `"data: foo\r\r"`
- **THEN** the return value is `([["data: foo"]], [])`

#### Scenario: A leading UTF-8 BOM does not corrupt splitting
- **WHEN** the input byte buffer is `[0xEF, 0xBB, 0xBF] ++ "data: foo\n\n".get_bytes`
- **THEN** the return value is `([["data: foo"]], [])` (the BOM does not leak into the first `data` line)

#### Scenario: BOM detection is not re-applied to the carry buffer
- **WHEN** the input byte buffer consists only of `[0xEF, 0xBB, 0xBF]` (BOM with no body)
- **THEN** the return value is `([], [])` (after stripping the BOM the carry is also empty, and BOM removal MUST NOT be performed again on a subsequent call)

#### Scenario: Empty input returns nothing
- **WHEN** the input byte buffer is empty
- **THEN** the return value is `([], [])`

#### Scenario: A comment-only frame is still returned as one frame
- **WHEN** the input byte buffer is `": heartbeat\n\n"`
- **THEN** the return value contains exactly one frame whose element is the raw line `": heartbeat"` (the leading `:` is preserved verbatim in the `SseFrame` element)

### Requirement: frame_to_event converts one frame into an event

The system SHALL provide `Yaynu.Ssec.Parser::frame_to_event : SseFrame -> Option SseEvent` as a pure function that interprets a single SSE frame according to WHATWG HTML Living Standard §9.2.7 "Interpreting an event stream".

The function MUST implement the following rules:

1. **Comment lines**: If a line starts with `:`, the line is ignored entirely.
2. **Field parsing**:
   - If the line contains no `:`, the entire line is the field name and the value is the empty string.
   - If the line contains `:`, the portion up to the first `:` is the field name and the remainder is the value.
   - If the value begins with a single `U+0020 SPACE`, that one space is removed (any additional leading spaces are kept).
3. **Field interpretation**:
   - `event`: stored in the event-name buffer (last value wins).
   - `data`: the value is appended to the data buffer, followed by `\n`.
   - `id`: if the value does not contain `U+0000 NULL`, it is stored in the id buffer. If it contains NUL the **id buffer is not updated** (the event is still dispatched).
   - `retry`: if the value is composed entirely of ASCII digits, it is parsed as a decimal integer and stored in the retry buffer. Otherwise it is ignored.
   - Any other field name is ignored.
4. **Dispatch**:
   - If the data buffer was never written, no event is dispatched (`None` is returned).
   - If the data buffer was written (even with an empty value), dispatch an event with:
     - `event` = the event-name buffer (or `"message"` when unset).
     - `data` = the data buffer with exactly one trailing `\n` stripped.
     - `id` = the id buffer (`Option String`).
     - `retry` = the retry buffer (`Option I64`).

#### Scenario: A frame with only data
- **WHEN** calling `frame_to_event(["data: hello"])`
- **THEN** the return value is `Some` wrapping an `SseEvent` with `event="message"`, `data="hello"`, `id=None`, `retry=None`

#### Scenario: Event name and data together
- **WHEN** calling `frame_to_event(["event: update", "data: hello"])`
- **THEN** the returned `SseEvent` has `event="update"` and `data="hello"`

#### Scenario: Multiple data lines are joined with \n
- **WHEN** calling `frame_to_event(["data: line1", "data: line2"])`
- **THEN** the returned `SseEvent`'s `data` is `"line1\nline2"`

#### Scenario: The id field is captured
- **WHEN** calling `frame_to_event(["id: 42", "data: x"])`
- **THEN** the returned `SseEvent` has `id == Some("42")`

#### Scenario: The retry field is captured
- **WHEN** calling `frame_to_event(["retry: 5000", "data: x"])`
- **THEN** the returned `SseEvent` has `retry == Some(5000)`

#### Scenario: Non-numeric retry values are ignored
- **WHEN** calling `frame_to_event(["retry: abc", "data: x"])`
- **THEN** the returned `SseEvent` has `retry == None`, and the event is dispatched with `data = "x"`

#### Scenario: A comment-only frame is not dispatched
- **WHEN** calling `frame_to_event([": comment"])`
- **THEN** the return value is `None`

#### Scenario: A frame with no data line is not dispatched
- **WHEN** calling `frame_to_event(["event: ping"])`
- **THEN** the return value is `None`

#### Scenario: A bare `data:` dispatches with an empty string
- **WHEN** calling `frame_to_event(["data:"])`
- **THEN** the return value is `Some` with the `SseEvent`'s `data == ""`

#### Scenario: Only one leading space is stripped from the value
- **WHEN** calling `frame_to_event(["data:  hello"])` (two spaces after the colon)
- **THEN** the returned `SseEvent`'s `data` is `" hello"` (one leading space remains)

#### Scenario: Unknown field names are ignored
- **WHEN** calling `frame_to_event(["unknown: field", "data: x"])`
- **THEN** the returned `SseEvent`'s `data` is `"x"`, and the presence of the `unknown` field has no effect on the output

#### Scenario: An id containing NUL is ignored (for id only)
- **WHEN** calling `frame_to_event(["id: with\u{0000}nul", "data: x"])`
- **THEN** the return value is `Some` with the `SseEvent`'s `id == None` (the id update was skipped) and `data == "x"`, and the event is still dispatched

#### Scenario: A field-name-only line (no `:`) is treated as having an empty value
- **WHEN** calling `frame_to_event(["data", "data: x"])`
- **THEN** the returned `SseEvent`'s `data` is `"\nx"` (the first `data` line contributed an empty value, then `\n` joins, then the second line's `x`)

### Requirement: Parser module exposure

The system SHALL expose `Yaynu.Ssec.Parser::split_frames`, `Yaynu.Ssec.Parser::frame_to_event`, and the `SseFrame` type as part of the library's public API, and re-export them from the `Yaynu.Ssec` facade.

#### Scenario: The parser API is reachable through the facade
- **WHEN** a module that only writes `import Yaynu.Ssec` references `Yaynu.Ssec::split_frames` and related parser symbols
- **THEN** all of them resolve without any undefined-symbol errors
