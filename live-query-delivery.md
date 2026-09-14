# Live-query delivery checkpoint

Updated 2026-09-14. Source implementation; browser and TypeScript acceptance deferred.

Discover and dashboard live streams now share parsing for the Atlas `record_id`, stream, timestamp and field contract. Identical-looking records with different IDs remain distinct. Recent IDs are evicted incrementally rather than clearing the whole deduplication set. Buffers retain event-time order when retained pages arrive newest-first.

Malformed records and server/network interruptions stop the connection, retain the existing error status, and show the server's bounded explanation through the established toast component. Automatic EventSource recapture is disabled because Atlas does not yet provide a durable reconnect receipt. Old connections cannot change the new connection's status or append queued records after closure.

The server and these consumers must be adopted together. The direct Indexer tail cursor is a different protocol and is not used as an Atlas receipt. Syntax parsing passed for the three changed TypeScript sources. Typechecking, executable/browser tests and full acceptance have not run.

Large-volume dashboard aggregation, complete seed retrieval, seed/live identity provenance, realm/principal scope invalidation and reconnect recovery remain active work. The 20,000-event dashboard buffer and 500-record Discover display cap do not prove complete-window metrics. No visual layout or shared component redesign is included here.
