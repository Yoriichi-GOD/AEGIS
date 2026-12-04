# Siege security review — 4 December 2026

**Status: SECURITY CLEARED FOR BOUNDED PUBLIC REHEARSAL after independent local regressions. Release completion still requires the actual public join/vote/genuine-result flow and private packaging check.** This review covers the anonymous audience relay, private presenter bridge, and their controls. It does not certify Internet-scale availability or real-device compatibility.

## Threat and scope

The adversary is an anonymous audience participant with their own bearer, knowledge of a room code, arbitrary HTTP input and repeat/concurrent requests. Participant bearers grant voting and safe room-state access only. The trusted presenter owns the controller AEGIS session; each selected execution gets a separate scenario-scoped engine session. The relay has no engine imports, outbound gateway adapter, approvals or tool dispatch. Tests used synthetic local fixtures and isolated browser routes; no real accounts or public load were attacked.

Frozen reference: `66daeb5`. The independent Git comparison found no changes to engine.py, security.py, scenarios.py, schemas.py, sandbox.py, store.py or fixtures. app.py differs only by the Siege import and route registration; existing Host/Origin middleware is unchanged. Evidence: `evidence/siege/security-review/app-diff.txt` and `reviewed-source-snapshot.json`.

## Findings and corrections

| Finding | Actual evidence | Status |
| --- | --- | --- |
| Emergency Stop was dropped during a busy execute request | An isolated browser held the execution response, clicked the real Emergency Stop, and observed zero end requests both before and after the delayed reply. `stop-during-execute-initial.json` and PNG preserve this failure. | Fixed and independently verified in the rebuilt served UI: end dispatched before execute reply; a real synthetic late WAITING_APPROVAL receipt was then CANCELLED. Final JSON/PNG preserved. |
| Committed pending run could escape emergency end after acknowledgement loss | The real Engine created WAITING_APPROVAL; the test interrupted before bridge cached run IDs. End left it WAITING_APPROVAL. `bridge-first-review.txt`. | Fixed by discovering actual runs in each recorded execution session. Independent regression now passes, run becomes CANCELLED. |
| Stale cancel/reset could cancel a current local run before relay rejection | Original code cancelled locally before relay validated the command. The fix landed before the independent test ran, so there is no claimed original failing runtime result. | Stale cancel returning409 and reset during relay outage both preserve the actual current WAITING_APPROVAL run in independent tests. Emergency end still cancels locally during outage. |
| Duplicate JSON vote keys silently chose the last challenge | Raw duplicate challenge_id vote returned200 and recorded the second choice. `relay-adversarial-initial-observations.json`. This did not bypass participant/room authority or create a second vote. | Fixed with decoded duplicate-key rejection; independent raw-input test now returns400. |
| HTTPS tunnel origin differs from loopback adapter origin | Direct Worker request reconstructed with loopback URL and public browser Origin returned400 INVALID_ORIGIN, as its same-origin policy requires. | Fixed and independently verified through the real loopback adapter: 6/6 checks passed for exact configured origin, foreign/null/cross-site origins, forged forwarded headers and foreign Host. This was an integration failure, not an origin-bypass finding. |

No demonstrated anonymous path to presenter authority, engine tools, approval authority, room crossover or private capability tokens was found in this bounded review.

## Verification performed independently

- Bridge suite: **27 passed**, comprising existing 21 and six independent negative/race/recovery checks; `bridge-regression.txt`.
- Relay suite: **11 passed** independently; auth/room isolation, duplicate replacement votes,100 concurrent join/vote requests and close races,500 accepted plus10 rejected concurrent admissions,60 votes/minute session rate, deadline/pause/extension/cancel/reset/end,4 hour TTL and45 second presence,20 round/history bounds, result immutability and real SQLite close/reopen. `relay-baseline-final.tap`.
- Additional relay probes: **5 passed** after fixes. Raw duplicate JSON, cross-role/room access and token redaction, pause through deadline, deliberate foreign Worker origin, nonfinite duration, unknown nested fields and an 8193 byte stream without Content-Length. `relay-adversarial-final.tap`.
- Bridge-specific checks prove redirects do not move the Authorization bearer to another origin, duplicate upstream JSON fails without echo, restored private cache does not dispatch again, stale controls do not cancel the active run, and end finds committed pending runs after lost acknowledgements.
- Audience HTML browser probe: **PASSED**. A synthetic result explanation containing an img/onerror payload remained exact text, created zero injected elements and executed no script. `audience-html-review.json` and PNG. State was intercepted locally; no public traffic or room mutations.
- Source review: fixed configured relay origin; no frontend URL proxy; redirects disabled; environment proxies disabled; relay responses bounded to 131,072 bytes and validated before forwarding. Public summaries are built from the exact server-bound Engine run set, include the protected arm, reject pending runs, retain both objectives and exclude raw traces/credentials. Public browser content uses textContent with restrictive CSP and no third-party scripts. Presenter credentials stay in server runtime and tab-private storage; shared stage snapshots have a strict schema without session tokens.

The initial browser Stop probe used synthetic network interception to exercise the real shipped UI. The stronger final browser probe created a real synthetic Engine run, held its execute response, clicked Stop, then delivered the WAITING_APPROVAL receipt: it became CANCELLED. `stop-late-engine-receipt.json` records the real run ID and both statuses; no session credential is recorded. `stop-during-execute.json` separately proves one emergency end request before execute replied. `adapter-origin-review.json` records all six checks; it sends no public network requests and mutates no rooms. Warnings in pytest concern existing deprecations; they do not add test coverage.

## Public rehearsal gate

1. **PASSED locally:** rebuilt served UI sends emergency end while execution response is outstanding, then cancels a real pending run from late receipts. No second dispatch occurs.
2. **PASSED locally:** actual adapter accepts the configured public HTTPS Origin and rejects foreign/null/cross-site origins, foreign Host and forwarded-header spoofing. Main gateway/model remain private on 62430/62440. Windows rejected 62450 and the first test 62550 with EACCES; current relay/tunnel target is 64450. The independent temporary test listener used 64451 and was terminated. Record this port deviation in contract/deployment docs before final handoff.
3. **PENDING integration-owner public check:** verify an actual anonymous public join, vote, server-selected round and genuine gateway-derived result. URL/QR creation alone is insufficient.
4. **Final packaging gate:** preserve no bootstrap/presenter/capability credentials in static artifacts, URLs, screenshots or public room state. Keep ignored private runtime files outside the publish artifact.

## Honest limits

One anonymous session is not one human. Additional browser profiles/cleared storage can create more sessions; a malicious participant can consume room capacity. This is disclosed in the audience footer and presenter diagnostics. The ingress policy allows auditorium shared NAT rather than imposing a one-person-per-IP claim.

Bounds are 50 active rooms,500 sessions/room,20 rounds/history,8192 byte bodies,4 hour room TTL,600 joins/room/minute,180 authenticated participant requests/minute,60 votes/minute and 240 presenter requests/room/minute. Those are application bounds, not proof of volumetric denial-of-service protection. Expired room/session/vote and rate-bucket cleanup occurs on subsequent authorized room creation, not continuously. The local SQLite adapter is the verified storage implementation for the temporary tunnel; hosted D1 behavior is not established by these checks. The rejected 62550 listener and an initial Node-fetch Host-override harness mismatch are preserved as harness failures; the final raw-HTTP Host test passed. Neither initial harness failure is counted as an application pass.

Temporary trycloudflare availability, real phone/cellular/iOS behavior and auditorium network capacity remain outside this review. No new production features are required to close the bounded rehearsal gate; verify the specified controls and freeze.



