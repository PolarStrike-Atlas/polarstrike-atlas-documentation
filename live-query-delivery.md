# Live-query delivery checkpoint

Current source checkpoint: 2026-10-28. Browser, TypeScript and executable acceptance deferred
under `Atlas/docs/ATLAS-CORE-ACCEPTANCE-GATE.md`. The September notes below are historical.

Discover keeps the native EventSource instance through transport interruptions so the browser
can return the latest delivered SSE ID. Named application failures and refused checkpoints
stop explicitly. The existing play/pause control now pauses live delivery without changing
the historical auto-refresh interval: it flushes the received display batch, closes transport
and retains the exact Atlas checkpoint, visible rows and bounded deduplication set. The table
does not expire rows while paused. Resume uses `resume_cursor` only to seed the new connection;
later native `Last-Event-ID` headers take precedence. Catch-up phase and per-source positions
use the same decoder and current authority checks as ordinary reconnect. A rejected receipt
does not start a fresh query automatically.

Turning Real Time off deliberately discards this activation. Changing the query, source,
relative window, semantics or user authority invalidates a paused activation. Resumed display
returns to the selected rolling window and 500-row cap; this cap is not a durable ingestion
or complete-window count. Exact backend replay coverage across retention and replica handoff
remains open; the UI change does not establish that guarantee. New regression sources are
authored but unrun, and generated API artifacts must be refreshed in the deferred build phase.

## Historical checkpoint: 2026-09-14

Discover and dashboard live streams now share parsing for the Atlas `record_id`, stream, timestamp and field contract. Identical-looking records with different IDs remain distinct. Recent IDs are evicted incrementally rather than clearing the whole deduplication set. Buffers retain event-time order when retained pages arrive newest-first.

Malformed records and server/network interruptions stop the connection, retain the existing error status, and show the server's bounded explanation through the established toast component. Automatic EventSource recapture is disabled because Atlas does not yet provide a durable reconnect receipt. Old connections cannot change the new connection's status or append queued records after closure.

The server and these consumers must be adopted together. The direct Indexer tail cursor is a different protocol and is not used as an Atlas receipt. Syntax parsing passed for the three changed TypeScript sources. Typechecking, executable/browser tests and full acceptance have not run.

Large-volume dashboard aggregation, complete seed retrieval, seed/live identity provenance, realm/principal scope invalidation and reconnect recovery remain active work. The 20,000-event dashboard buffer and 500-record Discover display cap do not prove complete-window metrics. No visual layout or shared component redesign is included here.
