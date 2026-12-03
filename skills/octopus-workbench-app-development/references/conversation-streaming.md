# Digital Employee Streaming

Read when implementing real streamed conversations. Inspect installed SDK types/implementation and observed events; method names, acceptance fields, and event shapes can change.

## Official transport

Prefer the official facade's supported stream API. Confirm it yields a readable body instead of assuming a JSON wrapper can represent SSE. In the tested `@syngy/octopus-client` 0.1.5, the generic wrapper returned null for SSE while the same package's exported `Api` preserved a Response. Treat this as version-specific evidence, not a reason to install or pin that version.

Only after reproducing that limitation, expose a small stream adapter through the app's existing facade using the official exported API, `createWorkbenchFetch`, and `getWorkbenchHostApiBaseUrl` from the same Workbench runtime. Keep ordinary requests on the normal client. Add no separate token store, login, hardcoded host, or hand-built HTTP route. Verify cancellation and error cleanup. If the installed API clones the Response, release the unused tee branch; awaiting its cancellation before consuming the returned branch can stall the stream.

## Turn and event semantics

- Use the server's accepted turn ID as authoritative; do not assume it preserves a client-generated ID. A 200 lookup with empty events/messages or an echoed ID alone does not prove submission succeeded.
- Decode UTF-8 incrementally, buffer complete SSE frames, scope content to the accepted turn, and deduplicate replayed sequence IDs. Reconcile final snapshots without appending the whole response twice.
- Render intended user-facing text. Do not expose hidden reasoning or internal tool payloads by default. Measure first-text time from the first actual body increment; do not simulate streaming with timers over a completed response.
- Use the observed turn-level terminal contract. An intermediate model-iteration completion may precede final text increments.
- Bound network/idle waits and recovery attempts. Recover reception using the supported cursor/ticket contract; an uncertain submission must not be automatically resent. Do not claim a new conversation or closed stream stops the backend task unless an actual stop API was confirmed and invoked.

## Validation

Test chunk boundaries, replay deduplication, canonical turn IDs, final snapshots, cancellation, and uncertain submission using meaningful fixtures. Under authorized test scope, observe partial visible output before completion and one follow-up in the same conversation. Record local versus hosted verification separately. If the backend returns a single text chunk, report what was observed; do not claim multiple increments or fabricate them.
