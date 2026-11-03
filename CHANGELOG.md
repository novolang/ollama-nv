# Changelog

All notable changes to ollama-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-10-31

The **implementation**.  Every `todo()` body in the seven modules is
written.  The three suites the interface release shipped pass without an
edit to an assertion, three suites written here add 90 tests, and line
coverage over `src/` is 100% with no excused region.

### Changed

- The dependency ranges move to llm-client-nv `^0.1.0` and prompt-nv
  `^0.1.0`, the first releases of each that have bodies.  llm-client-nv
  0.1.0 changed `LlmcTransport`'s four methods to take `var self`; the
  calls here take the transport by value and copy it before using it,
  which is what that package's shared connection slot is for, so no
  signature in this package changed and a caller passes the same value as
  before.
- `stability = "draft"` becomes `"experimental"`, and the `novo` floor is
  the version this was verified against.
- The shipped `tests/ollapi_tests.nv` implements the transport trait with
  a plain `self`.  That still satisfies llm-client-nv 0.1.0's `var self`
  methods, so the file was not edited.

### Added

- `OllStream.objects_seen` and `OllPullState.events_seen`, the number of
  objects folded in so far.  `OllStreamTruncated` carries a count of
  objects, and neither accumulator had a place to keep one, so the
  count would have been a made-up number.  A caller that builds either
  struct as a literal must add the field; one that goes through
  `ollgen.stream`, `ollpull.state` and the `apply` and `advance`
  calls is not affected.
- `tests/ollama_text_edge_tests.nv`, `tests/ollama_gen_edge_tests.nv` and
  `tests/ollama_api_edge_tests.nv`.  The last drives every call over a
  transport that records each request as `METHOD path body`.

### Behaviour the interface left open

- **`keep_alive` is sent as a number of seconds** (`-1`, `0` or `n`) and
  left out for `OllKeepDefault`.  `keep_alive_value` still answers the
  text, as the interface says; the server reads a bare number as seconds
  and a numeral inside a string as a malformed duration.
- **An option is absent when unset.**  An integer option equal to `-1`
  and a float option below zero are left out; `0` and `0.0` are settings.
  `num_predict = -2` is kept, as the server's own value.
- **`ollmodel.name_of`** reads `[host/][namespace/]model[:tag]`, takes
  host, namespace, model and tag from letters, digits, `.`, `-` and `_`
  (and `:` in a host, for a port), and refuses an empty part, a fourth
  segment, a second colon in the last segment and anything else with
  `OllBadModelName`.
- **`ollfault.of_status`** turns a 404 that names a model between quotes
  into `OllModelNotPulled`, any other 4xx and a 404 naming none into
  `OllBadRequest`, a 5xx whose text is the memory failure of a load into
  `OllModelLoadFailed`, and any other status into `OllServerError`.  The
  message is the body's `error` member when the body is a JSON object.
- **`ollmodel.modelfile_of`** requires a `FROM` first, reads `"""` values
  over several lines, and reads a run of more than three quotes as
  closing at its last three, so a value may end in a quote.
  `render` writes a value bare only when reading it back gives the same
  text.
- **`ollpull.advance`** closes the layer in flight when a different digest
  arrives or when `success` does, ignores a progress object for a layer
  that has already finished, and records a failure in the status without
  setting `finished`.
- **`ollpull.encode_create`** sends the structured body
  (`from`, `parameters`, `messages`, `template`, `system`, `license`) and
  refuses a Modelfile with an `ADAPTER` line.
- **`ollapi.embed`** sends one `/api/embeddings` request per input when
  `batch` is false, and adds the timings of the replies.
- **`ollapi`'s calls map a transport fault**: a message saying the
  connection was refused is `OllServerNotRunning`, and every other
  transport fault is `OllTransportFailed`.

### Known

- A streamed `/api/chat` object's `tool_calls` are not surfaced:
  `OllChunk` and `OllStream` have no field for them.  The buffered
  `ollapi.chat` carries them in `OllReply.tool_calls`.
- `ollgen.check` takes a context limit and does not know whether a model
  accepts images, so it cannot refuse images sent to a model without
  vision.  `ollmodel.can(show, "vision")` is the question.
- `OllServerNotRunning` carries the words "the address the transport was
  built for", because a transport value does not expose its origin.
- `/api/create` cannot be sent an `ADAPTER` path (see above).
- `ollmodel.name_of` does not read a `@sha256:` digest suffix.
- The registry's llm-client-nv is 0.0.2, an interface release.  Until
  0.1.0 is published, `novo.toml` names it by path and `novo pkg publish`
  refuses the manifest; the line becomes `llm-client-nv = "^0.1.0"`.

This release requires novo 0.23.0 or later.

## 0.0.4 — 2026-10-28

The dependency requirement is raised: `llm-client-nv` from ^0.0.2 to ^0.0.4, `prompt-nv` from ^0.0.1 to ^0.0.3.  The newest version of each builds with no migration warning under the 0.22.0 compiler, and the older one drew E2050, E2052 or E2055 warnings into this package's build.  No signature and no behaviour changed.

## 0.0.3 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

The llm-client-nv range moves to `^0.0.2`.  This package does not name
schema-nv itself; it reaches it through llm-client-nv, and schema-nv's
`SchFault` only carries the `impl Error` that
`Result<_, scherror.SchFault>` has required since SPEC § 3.4 as of
schema-nv 0.0.2 — so a build through llm-client-nv 0.0.1 is refused
with E2018.  Nothing in this package's own interface changed.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `ollpull` — `/api/pull` as events a caller pumps: `OllPullEvent` with
  the in-band failure as a variant, `OllPullState` as the accumulator,
  and `overall`, the whole-download figure the stream never sends.
  `/api/push` and `/api/create` through the same pump.
- `ollnd` — the newline-delimited reader, feed and drain, framing on the
  raw newline between objects.
- `ollgen` — `/api/generate` and `/api/chat`: `OllKeepAlive`,
  `OllOptions` with the whole sampling set, `raw`, the `context` array,
  the split prefill and decode timings, and `check`.
- `ollmodel` — a model reference parsed rather than a string, the
  Modelfile as a value, `/api/tags`, `/api/show` with its capability
  list, and `/api/ps` with its VRAM figure.
- `ollembed` — both embedding endpoints behind one request value, with
  the dimension measured rather than read from metadata.
- `ollapi` — the client, every call effect-polymorphic over
  llm-client-nv's `LlmcTransport[e]`, plus `preload` and `unload`.
- `ollfault` — eleven variants, with `wants_pull` as the question no
  hosted API has.

### Known

- **`OllPullEvent` is the load-bearing interface.**  A pull is minutes
  long, and this endpoint reports its own failures inside a 200 — so a
  client that checked the status reports a completed download of
  nothing.  The failure is a variant of the event, which a drain loop
  cannot walk past.
- **The progress numbers are per-layer and reset**, so a bar drawn from
  them jumps back to zero once per blob.  `overall` is the whole
  download, and its expected total grows as blobs are discovered.
- **There is no blocking `pull`.**  `pull_open` and `pull_next` are the
  shape.
- **Newline-delimited JSON, not server-sent events.**  The same server
  streams `/v1` as SSE and `/api/*` as NDJSON, and the wrong reader on
  either buffers forever with no error.
- **This package declares no transport**: llm-client-nv's
  `LlmcTransport[e]`, so a program holding both clients configures one
  byte pipe.
- **Four things live only here** and each is a reason to run a model
  locally: `keep_alive`, the full `options` set, `raw`, and the split
  prefill/decode timings.  `num_ctx` is the one whose wrong value is
  silent — the server truncates from the front and says nothing.
- **Two management calls have no hosted counterpart**: `/api/ps`, whose
  VRAM figure is a tenfold speed difference invisible elsewhere, and
  `/api/show`, whose capability list answers "can this model be sent
  tools" before a 400 does.
- **A 404 here is repairable** and a hosted provider's is not, which is
  why `OllModelNotPulled` is its own variant and `wants_pull` is a
  published question.
- **Nothing normalises an embedding.**  The server does not say whether
  a model's vectors are unit vectors, and normalising on the way in
  would collapse `embsim.dot` and `embsim.cosine` for a caller who
  needed them apart.
- **Two dependencies**: llm-client-nv (`host`, a path dependency while
  the two are staged together) and prompt-nv (`core`).
- **No device claim.**  The package is `host`.
- **One toolchain defect filed** against what it took to write this:
  a wrong-arity call to a generic function aborts the compiler with an
  OCaml exception instead of reporting `E2002`.
