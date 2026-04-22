# ssec-fix

WHATWG-conformant [Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html) client for [Fix](https://github.com/tttmmmyyyy/fixlang). Ships the pure parser plus an `EventSource`-style high-level client layered on top of [`httpc-fix`](https://github.com/sakujiro-inagaki/httpc-fix) v0.2.

The name is **ssec** — **S**erver-**S**ent **E**vents **C**lient. The trailing `c` distinguishes this from a server-side implementation (not in scope) and leaves room for a future `ssed-fix` if we ever need one.

## Scope (v0.1)

- WHATWG HTML Living Standard §9.2.6 / §9.2.7 parsing semantics:
  - UTF-8 BOM stripping (once, at the buffer start)
  - `\n`, `\r\n`, `\r` line terminators (any mix)
  - Comment lines (`:` prefix) ignored
  - Multi-line `data:` joined with `\n`, empty-line dispatch
  - Leading-space strip (1 byte) on field values
  - `retry:` accepts ASCII digits only
  - `id:` with embedded `U+0000` leaves the id buffer untouched but still dispatches the event
- `EventSource`-style API: `make` / `with_header` / `with_max_event_size` / `connect` / `close`
- Returns `DynIterator (IOFail SseEvent)` — one outer `IOFail` for setup errors, one inner per element for per-event errors

Explicitly **not** in v0.1 (deferred to v0.2+):

- Automatic reconnection
- Automatic `Last-Event-ID` header on reconnect
- CORS / `withCredentials`
- Browser `EventSource` type-level compatibility (only semantic equivalence)

## Dependencies

- [`httpc-fix`](https://github.com/sakujiro-inagaki/httpc-fix) **v0.2.0+** (streaming body reads via `Response::read_body_until`)
- [`url-fix`](https://github.com/sakujiro-inagaki/url-fix)
- [`bytes-fix`](https://github.com/sakujiro-inagaki/bytes-fix)
- No `Minilib` dependency.

## Install

```toml
[[dependencies]]
name = "ssec"
version = "0.1.0"
git = { url = "https://github.com/sakujiro-inagaki/ssec-fix.git", tag = "v0.1.0" }
```

## Quick start

```fix
module Main;

import Yaynu.Ssec;

main : IO ();
main = do {
    let es = EventSource::make("https://stream.wikimedia.org/v2/stream/recentchange");
    let r = *es.EventSource::connect.to_result;
    match r {
        err(msg) => eprintln("connect failed: " + msg),
        ok(iter) => (
            // Consume the first 3 events then stop.
            let _ = *iter.bang.to_iter.take(3).fold_m((), |action, _u|
                let res = *action.to_result;
                match res {
                    ok(ev)   => println(ev.SseEvent::to_string),
                    err(msg) => eprintln("stream error: " + msg)
                }
            );
            EventSource::close(es)
        )
    }
};
```

A runnable copy lives in [`examples/quickstart.fix`](examples/quickstart.fix).

## LLM streaming (OpenAI-style) usage

The typical pattern for OpenAI / Anthropic / Vertex AI streaming: POST the request body, flip the endpoint to streaming mode, then read the event stream. Since `EventSource::make` issues a `GET`, use `EventSource::with_header` plus a pre-configured `HttpClient` to carry API keys, and send the prompt body via a separate call or a server endpoint that stores it (see vendor-specific flows below).

### OpenAI Chat Completions (streaming)

OpenAI wants a POST request body, not a GET. In practice you construct a custom `HttpRequest` with `httpc-fix`, send it, and then hand the `Response` to the parser directly. The `EventSource` builder is most useful for GET-based SSE endpoints (Wikimedia recentchange, many vendor webhooks).

```fix
import Yaynu.Ssec;

stream_openai : String -> String -> IOFail ();
stream_openai = |api_key, prompt| (
    let es = EventSource::make("https://api.openai.com/v1/chat/completions")
        .with_header("Authorization", "Bearer " + api_key)
        .with_header("Content-Type", "application/json")
        // Note: `EventSource::make` defaults to GET. For POST-only endpoints
        // drop down to `httpc-fix`'s `Client::send` with a custom `Request`,
        // then wrap the resulting `Response` in your own parser loop using
        // `split_frames` + `frame_to_event` from `Yaynu.Ssec`.
        ;
    // ... see examples/openai_stream.fix (hypothetical) for the full flow ...
    pure $ ()
);
```

### Wikimedia recentchange (the example used in live tests)

```fix
import Yaynu.Ssec;

main : IO ();
main = do {
    let es = EventSource::make("https://stream.wikimedia.org/v2/stream/recentchange")
        .with_max_event_size(4 * 1024 * 1024);  // recentchange events can be large
    let r = *es.EventSource::connect.to_result;
    match r {
        err(msg) => eprintln("connect failed: " + msg),
        ok(iter) => (
            let _ = *iter.bang.to_iter.take(5).fold_m((), |action, _u|
                let res = *action.to_result;
                match res {
                    ok(ev)   => println(ev.@data),
                    err(msg) => eprintln("stream error: " + msg)
                }
            );
            EventSource::close(es)
        )
    }
};
```

## Known v0.1 limitations

- **No automatic reconnect.** If the server closes the connection, the iterator terminates. Callers must re-build an `EventSource` themselves.
- **No `Last-Event-ID` auto-header.** Pair with `with_header("Last-Event-ID", ...)` on reconnect if you implement your own retry loop.
- **Frame-boundary reads use `\n\n` only.** The internal `Response::read_body_until` call passes `"\n\n"` as the delimiter; servers that emit strictly CRLF- or CR-only boundaries may block a single read indefinitely. `split_frames` itself handles all three boundaries — it's the single-read case that's narrow. See `openspec/changes/add-ssec-yaynu-v0-1/design.md` §Risks for the Future Work plan.
- **Thread safety.** Same as `httpc-fix`: an `EventSource` is meant for a single logical consumer. Sharing one across threads is not supported in v0.1.

## WHATWG conformance notes

- UTF-8 BOM (`0xEF 0xBB 0xBF`) is stripped once at the very start of the buffer. `split_frames` is a no-op for BOM bytes in the carry buffer, so re-running on `carry ++ new_chunk` never re-strips.
- Comment lines (`:` prefix) are preserved in the raw `SseFrame` but produce `None` from `frame_to_event`. This matches the spec's "ignore the line" rule while keeping the parser transparent.
- Multi-line `data:` fields accumulate `value + "\n"` per line, and the trailing `\n` is chopped once on dispatch. `data:` on its own dispatches an event with empty data (non-`None`).
- Leading space handling strips exactly one `U+0020 SPACE` from the field value. `data:  hello` → `" hello"`, not `"hello"`.
- Unknown field names are ignored (not an error).
- `id:` containing `U+0000` leaves the id buffer unchanged but still dispatches the event. See `openspec/changes/add-ssec-yaynu-v0-1/design.md` Decision 6.

## Running the tests

Offline (unit + pseudo-stream integration):

```bash
fix test
```

Online (hits Wikimedia's SSE feed):

```bash
SSEC_FIX_LIVE_TESTS=1 fix test
```

When the env var is unset every live test prints `SKIP <label>` instead of making a request.

## License

MIT. See [LICENSE](LICENSE).
