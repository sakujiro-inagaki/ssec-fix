# sse-event-source Specification

## Purpose

Defines the high-level client-side API (`EventSource`) for consuming Server-Sent Event streams over HTTP: construction from URLs, customization via builder functions, stream connection semantics returning a lazy iterator of parsed events, and explicit resource cleanup.

## Requirements

### Requirement: EventSource type and constructors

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

#### Scenario: Build an EventSource from a URL string
- **WHEN** calling `EventSource::make("https://example.com/events")`
- **THEN** the returned `EventSource` does not signal an error at construction time and internally holds an `HttpRequest` with the `Accept` / `Cache-Control` headers and no-read-timeout configured

#### Scenario: Build from an already-parsed Url
- **WHEN** passing a `Url` obtained from `Url::parse("https://example.com/events")` to `EventSource::make_url`
- **THEN** the returned `EventSource` is in an equivalent state to `make` (same automatic headers and timeout configuration)

#### Scenario: Invalid URLs fail at connect time
- **WHEN** constructing `EventSource::make("not-a-valid-url")` and then calling `connect`
- **THEN** the return value of `connect` is the failure side (`err`) of `IOFail`, and the error message indicates URL parse failure

### Requirement: Customization builder functions

The system SHALL provide the following builder functions on `EventSource`:

- `with_client : HttpClient -> EventSource -> EventSource` — replaces the underlying `HttpClient`. Useful when the caller wants a pre-configured client (TLS settings, default Authorization, connection reuse policy).
- `with_header : String -> String -> EventSource -> EventSource` — appends a header `(name, value)` to the request. Calling it multiple times with the same name MUST follow `httpc-fix` semantics for `with_header` (additive — does not overwrite previous values unless that is the underlying behavior).
- `with_max_event_size : I64 -> EventSource -> EventSource` — overrides `max_event_size`. Negative or zero values SHALL be rejected at `connect` time as an error.

These functions MUST be pure with respect to network I/O (they do not open a connection).

#### Scenario: with_header attaches an Authorization header
- **WHEN** constructing `EventSource::make("https://api.example.com/events").with_header("Authorization", "Bearer sk-abc")`
- **THEN** the returned `EventSource`'s internal `HttpRequest` contains `Authorization: Bearer sk-abc`

#### Scenario: with_max_event_size changes the upper bound
- **WHEN** constructing `EventSource::make(url).with_max_event_size(4 * 1024 * 1024)`
- **THEN** the returned `EventSource` has `max_event_size` equal to `4194304`

#### Scenario: with_max_event_size <= 0 produces an error at connect time
- **WHEN** calling `EventSource::make(url).with_max_event_size(0).connect`
- **THEN** the return value is the `err` side of `IOFail`, and the error message indicates that `max_event_size` is invalid

### Requirement: connect return type and connection semantics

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

#### Scenario: A normal stream yields multiple events
- **WHEN** the server sends three `data: ...\n\n` blocks and then closes the connection
- **THEN** `connect` returns `ok(iter)`, and `iter` yields `ok(event_1)`, `ok(event_2)`, `ok(event_3)` in order, terminating on the 4th `advance`

#### Scenario: Connection failure surfaces through the outer IOFail
- **WHEN** calling `EventSource::make("https://nonexistent.invalid/events").connect`
- **THEN** the return value is the `err` side of `IOFail`, and the message indicates a send failure

#### Scenario: Non-stream responses are errors
- **WHEN** the server returns a normal response with `Content-Length` such that `Response::is_stream` is `false`
- **THEN** the return value of `connect` is `err`, with a message indicating the response is not a stream

#### Scenario: Comment-only frames are skipped
- **WHEN** the server sends `: heartbeat\n\n` followed by `data: ping\n\n`
- **THEN** the iterator skips the first frame and yields `ok(event)` (with `event="message", data="ping"`) exactly once before waiting for the next frame

#### Scenario: Chunk-read errors mid-stream are yielded as err
- **WHEN** a network disconnect occurs while receiving the stream
- **THEN** the iterator yields `err(msg)` on the next `advance` and terminates on the following `advance`

#### Scenario: Frames exceeding max_event_size are errors
- **WHEN** the server continues sending bytes beyond `max_event_size` without emitting a frame boundary
- **THEN** the iterator yields `err(msg)` with a message indicating the size limit was exceeded

### Requirement: Explicit close function

The system SHALL provide `EventSource::close : EventSource -> IO ()` that closes the underlying `Response` (and its TCP/TLS resources), making it safe to abandon the iterator partway through consumption.

The function MUST:

- Be idempotent: calling it after the iterator has already terminated, or calling it twice, MUST NOT raise an error.
- Not require that the iterator be drained first.
- Release the network connection so that no further bytes are read from the server.

#### Scenario: close mid-consumption releases resources
- **WHEN** consuming only one event from the iterator returned by `connect`, then calling `EventSource::close`
- **THEN** the returned `IO ()` does not fail, and no further bytes are read from the server

#### Scenario: Calling close twice is not an error
- **WHEN** calling `EventSource::close` twice in succession
- **THEN** both calls complete without raising an exception

#### Scenario: close after iterator exhaustion works
- **WHEN** fully consuming the iterator and then calling `EventSource::close`
- **THEN** the call completes without raising an exception

### Requirement: Re-export from the public facade

The system SHALL re-export the `EventSource` type and the functions `make`, `make_url`, `with_client`, `with_header`, `with_max_event_size`, `connect`, `close` from the `Yaynu.Ssec` facade, so that downstream code can `import Yaynu.Ssec` alone to use the high-level API.

#### Scenario: The full API is reachable through the facade
- **WHEN** a module that only writes `import Yaynu.Ssec` references the type `EventSource` and the seven functions listed above
- **THEN** all of them resolve without any undefined-symbol errors
