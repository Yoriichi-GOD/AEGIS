# Siege threat model

The protected gateway and optional model remain loopback-only. Audience phones contact a separate minimal relay; the presenter makes fixed-origin authenticated outbound requests through a same-origin private bridge. The relay cannot call tools, read the local database, approve a request, create an AEGIS grant or proxy an arbitrary URL. All challenge effects are fictional.

## Authority separation

The relay bootstrap secret only creates expiring rooms. Each room has its own hashed presenter credential; each participant has a distinct hashed anonymous room credential. Public bundles contain no bootstrap, presenter or gateway capability. The local private bridge persists room credentials and per-round execution session capabilities only in ignored runtime files; this is trusted local storage, not encryption or enterprise identity.

A stable controller session owns a room. When an allowed challenge wins a closed round, the bridge creates a normal scenario-scoped Engine session and calls the existing comparison or interactive Council path. This does not widen the controller grant. Round execution is idempotent: the same room/round returns its bound execution, and an interrupted acknowledgement does not silently retry dispatch. Safe public summaries are derived from server-read, bound actual runs; client-supplied objective booleans are rejected.

The public audience chooses challenges, never execution or approval. Council uses existing exact payload/digest approvals and one-time consumption. Final result publication accepts only the current selected challenge, terminal bounded comparisons and typed outcomes. No raw trace or security capability is sent to the relay.

## Enforced controls and their limits

- Strict challenge/schema allowlists, 8KiB bodies, invalid-UTF8/duplicate-JSON rejection, bounded fields and safe DOM text rendering.
- Server deadlines, expiring rooms, atomic per-session/round vote upsert, capacity500,20rounds, bounded active rooms, request rate buckets and cross-room authentication. A session is not a verified unique human; new sessions/Sybil activity remain possible. Shared-NAT users are not treated as one participant.
- Presence is a successful authenticated request within45seconds, not a WebSocket connection or proof of a physically present person.
- Same-origin public writes; no wildcard CORS. The loopback adapter accepts only loopback Host and reconstructs an explicitly configured HTTPS origin for a relay-only quick tunnel. Forwarded headers do not create trust. Main gateway Host/Origin rules are untouched.
- Bridge outbound client ignores environment proxies, refuses redirects, bounds responses and uses only its fixed configuration. Public responses are strictly parsed; credential fields cannot be forwarded as room state.
- Emergency End cancels local pending effects even when the relay is unavailable. It bypasses the UI busy guard; late request responses cancel pending runs instead of discarding them. Already committed effects are retained, never described as rolled back.
- Cancellation/reset only cancel local runs after the corresponding relay command is accepted; a stale rejected command does not cancel a newer pending review. Ack-loss cleanup enumerates actual execution-session runs, not only acknowledged run IDs.

## Evidence and open boundaries

The independent security reviewer reproduced stale cancellation, interrupted-acknowledgement cleanup and busy-stop issues; failures and corrected regressions remain in evidence/siege/security-review. Original engine/security/scenario/fixtures are unchanged from the checkpoint. This is a local educational threat model, not penetration-test certification, production DDoS defence, anonymous-human identity or external service exactly-once effects.

A temporary quick tunnel exposes only the isolated audience Node adapter and depends on the laptop/network/tunnel process. It has no uptime guarantee or stable hostname and must not be called a standalone hosted D1 deployment. Public access, phone flow and bounded load require separate receipts; the local250participant load does not establish hosted250capacity. Hardware Safari/physical phone and actual auditorium scan distance require human-device verification.
