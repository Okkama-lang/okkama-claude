# claude

A typed client of the [Claude Messages API](https://docs.claude.com/en/api/messages) for Okkama:
- whole and streamed replies;
- tool use and tool results;
- token usage and request ids;
- distinct failures for rate limits, overload, a wrong key and API errors.

It is pure Okkama over std's HTTP client and its server-sent events reader, and needs Okkama 0.7.5 or later.

```typescript
let claude = Claude(key: Environment().text("ANTHROPIC_API_KEY"));
let reply = await claude.message(MessageRequest(model: "claude-opus-5-5", turns: [UserTurn("Hi")]));
Stdout().writeln(reply.text());
```

## Installation

```toml
[dependencies]
claude = { path = "../okkama-claude", version = "0.1.0" }
```

Check this repository out beside your project; `blade sync` installs it into `pkg/claude`.

## The client

`Claude(key:, base:, version:, client:)`:

- `base` is `https://api.anthropic.com` unless you point it at another endpoint;
- `version` is the `anthropic-version` header, `2026-10-21` by default;
- `client` is any `Exchanging`, std's `HttpClient()` by default.

The key goes only in the `x-api-key` header and never into a failure.

## Requests

`MessageRequest(model:, turns:, max_tokens:, system:, tools:, effort:)`:

- `max_tokens` is 16000 unless you set it;
- `effort` is `low`, `medium`, `high`, `xhigh` or `max`, sent as `output_config.effort`; when it is empty, the model's default applies.

A conversation is a list of turns:

| Turn | Sends |
|---|---|
| `UserTurn(text)` | the user's text |
| `AssistantTurn(text)` | assistant text written by hand, for history |
| `ReplyTurn(reply)` | a reply of the model, every block unchanged (thinking and tool use included), as the API requires |
| `ToolResultsTurn(results:, text:)` | the `ToolResult(tool_use_id:, content:, failed:)` of every tool use, in one user message |

A `ClaudeTool(name:, description:, input_schema:)` describes a tool, with its input's JSON Schema.

## Replies

`claude.message(request)` returns a `ClaudeMessage`:

- `stop()` says why the model stopped: `end_turn`, `tool_use`, `max_tokens`, `stop_sequence`, `pause_turn`, `refusal` or `other`. `stop_reason()` gives the name as the API sent it, and `refusal()` the refusal's category.
- `text()` is every text block, in order.
- `tool_uses()` are the `ToolUse`s, each with `id()`, `name()` and `input()` as JSON.
- `usage()` has `input()`, `output()`, `cache_read()` and `cache_creation()`.
- `request_id()` and `content()` are also available.

A tool round trip:

1. Send the request with its tools.
2. When `stop()` is `tool_use`, run each tool use.
3. Send `ReplyTurn(reply)` and then `ToolResultsTurn(...)`, with the same tools.

Always check `stop()` before using the text: a `refusal` or `max_tokens` reply is not a finished answer.

## Streaming

`claude.stream(request)` returns a `MessageStream`. `event()` gives the next `StreamEvent` and throws `MessageStreamEnded` after the last one. An event's `kind()` is one of:

- `started`, with `message()`;
- `block_started`, with `index()` and `block()`;
- `text_delta`, with `text()` and `index()`;
- `input_delta`, a piece of a tool use's input JSON in `text()`;
- `block_stopped`;
- `message_delta`, with `stop_reason()` and the cumulative `usage()`;
- `stopped`;
- `ping`;
- `error`, with `error_type()` and `text()`, its message;
- `other`, for any event or delta type this package does not read (thinking and signature deltas, new types). `type()` and `delta_type()` name it. New event types never break a stream.

`stream.message()` reads the events that are left, then returns the whole reply. It assembles text, tool inputs, and thinking with its signature, so the reply can go straight back as a `ReplyTurn`. An error event is thrown as a `ClaudeFailure`. A stream that ends before `message_stop` is `malformed`.

The stream keeps its client and its HTTP response, so it stays readable after the `Claude` object is gone. `close()` stops reading and closes the connection. To bound a stream, wrap `event()` in std's `Within` and call `close()` on `TimedOut`.

## Failures

`ClaudeFailure`; each one carries the response's `request-id`:

- `rate_limited(retry_after, request_id)`: HTTP 429, with the seconds of `retry-after` (0 when the header is absent, or for a rate-limit error inside a stream). Back off before retrying.
- `overloaded(request_id)`: HTTP 529, or an `overloaded_error` inside a stream. Retry with backoff.
- `unauthorized(request_id)`: HTTP 401.
- `api(status, kind, message, request_id)`: any other failure, with the API's error type and message. For an error inside a stream, `status` is 200.
- `malformed(reason)`: an answer that is not what the API documents.

## Quickstart

`examples/quickstart.ok` streams the answer to a prompt, then prints the stop reason and the tokens used:

```sh
ANTHROPIC_API_KEY=sk-ant-… blade run -- "Say hello in five words."
```

`ANTHROPIC_MODEL` picks the model (`claude-opus-5-5` by default). `ANTHROPIC_BASE_URL` points it at another endpoint; the tests use that to reach the fake.

## Tests

```sh
scripts/okkama-tests.sh
```

The script builds a clean Blade project with a copy of this repository and serves the fake Messages API of `tests/fake.ok` with `tools/fake_server.ok` on 127.0.0.1. It runs the quickstart against the fake and compares its output, then runs these suites:

- whole replies and a tool round trip;
- rate limits, overload, a wrong key and API errors;
- a stream cut through lines and fields, with pings, thinking deltas and an unknown event type, assembled into its message;
- an error inside a stream;
- a stream that ends before `message_stop`;
- a stalled stream cancelled by a deadline.

The tests use no real key and contact nothing beyond 127.0.0.1.

A live smoke test is opt in: run the quickstart with a key of a test workspace, never a production one.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this package by you,
as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
