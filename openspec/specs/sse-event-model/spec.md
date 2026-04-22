# sse-event-model Specification

## Purpose

Defines the in-memory representation of a single dispatched Server-Sent Event (`SseEvent`) used by the Yaynu.Ssec library, including its fields, default/empty value, and debug string rendering. This capability establishes the shared event data model consumed by the parser and event-source capabilities.

## Requirements

### Requirement: SseEvent type structure

The system SHALL provide a struct type `SseEvent` in `Yaynu.Ssec.Event` with exactly the four fields below, representing one dispatched Server-Sent Event:

| Field   | Type            | Meaning                                                                |
|---------|-----------------|------------------------------------------------------------------------|
| `event` | `String`        | Event name. Defaults to `"message"` when no `event:` field appeared.   |
| `data`  | `String`        | Event payload. Multiple `data:` lines are joined with `"\n"`.          |
| `id`    | `Option String` | Last event id provided by the server. `None` when no valid `id:` seen. |
| `retry` | `Option I64`    | Reconnection delay in milliseconds. `None` when no valid `retry:` seen.|

The struct MUST be exported as `Yaynu.Ssec.Event::SseEvent` and re-exported from the `Yaynu.Ssec` facade.

#### Scenario: All fields are accessible
- **WHEN** an `SseEvent` value `e` is constructed with `event="update", data="hello", id=Some("42"), retry=Some(5000)`
- **THEN** `e.@event == "update"`, `e.@data == "hello"`, `e.@id == Some("42")`, and `e.@retry == Some(5000)` all hold

#### Scenario: Field order and count are fixed
- **WHEN** constructing an `SseEvent` via struct literal
- **THEN** the literal MUST require exactly the four fields (`event`, `data`, `id`, `retry`) — no more, no fewer

### Requirement: SseEvent::empty constructor

The system SHALL provide `Yaynu.Ssec.Event::SseEvent::empty : SseEvent` as the default value used by parsers before any field has been read. Its values SHALL be:

- `event = "message"`
- `data = ""`
- `id = None`
- `retry = None`

#### Scenario: Default values match the WHATWG initial state
- **WHEN** reading each field of `SseEvent::empty`
- **THEN** `event` is `"message"`, `data` is the empty string, `id` is `None`, and `retry` is `None`

### Requirement: SseEvent::to_string output

The system SHALL provide `Yaynu.Ssec.Event::SseEvent::to_string : SseEvent -> String`, intended for debugging / logging output.

The returned string MUST:

- Be a single human-readable line (no leading/trailing newlines).
- Always include the `event` and `data` fields.
- Include `id` and `retry` only when they are `Some`.
- Be unambiguous about empty-string `data` (e.g., not be confused with a missing field).

The exact textual format is implementation-defined but MUST be stable enough for assertion in tests.

#### Scenario: Stringify an event with only required fields
- **WHEN** calling `to_string` on `SseEvent { event="message", data="hello", id=None, retry=None }`
- **THEN** the returned value is a single line containing `message` and `hello`, and does not include the names `id` or `retry`

#### Scenario: Stringify an event with all fields set
- **WHEN** calling `to_string` on `SseEvent { event="update", data="payload", id=Some("42"), retry=Some(5000) }`
- **THEN** the returned value is a single line containing all of `update`, `payload`, `42`, and `5000`

#### Scenario: Event with empty data remains distinguishable
- **WHEN** calling `to_string` on `SseEvent { event="message", data="", id=None, retry=None }`
- **THEN** the returned value shows that the `data` field is present (e.g., in a form such as `data=""`) so it is distinguishable from an event with no data specified

### Requirement: Re-export from the public facade

The system SHALL re-export `SseEvent` (the type), `SseEvent::empty`, and `SseEvent::to_string` from the `Yaynu.Ssec` module so that downstream code can `import Yaynu.Ssec` alone and obtain the full event type API.

#### Scenario: The type and functions are reachable through the facade
- **WHEN** a module that only writes `import Yaynu.Ssec` references `SseEvent`, `SseEvent::empty`, and `SseEvent::to_string`
- **THEN** all three resolve without any undefined-symbol errors
