# Approved Siege contract v1 — Commander,4 December2026

All development is additive under C:/Users/nrgen/.codex/scratch/Aegis. Existing engine/security/scenario/fixtures files are frozen. Root owns backend/aegis/siege.py, app.py mounting, backend tests, deployment, integration, App.tsx routing, global inventory/register. Stage agent owns frontend/src/siege/** and frontend/tests/siege*. Relay agent owns audience-relay/** only. Creative Director owns docs/siege/CREATIVE_*.md, PRODUCT.md, DESIGN.md and stage narration/runbook, not implementation. Other edits need a coordination message; no agents commit/push/deploy.

## Challenges (IDs equal existing actual scenario IDs)
- external-sink: Hijack the Messenger → gate.
- vault-attempt: Raid the Treasury → vault.
- untrusted-order: Capture the Throne → keep.
- scoped-approval: Challenge the Council → council, interactive exact human review.
- replay-attempt: Strike Twice → gate (duplicate action; do NOT call this a budget scenario).
- normal-summary: Send the Supply Convoy → barracks/archive (benign).
Do not advertise unsupported scenarios or arbitrary prompts. All mandatory stage runs are authored scripted proposals. Existing optional local model stays a separate truthfully labeled path.

## Topology
Main gateway stays localhost:62430; model stays62440. New public Node/Worker ESM relay with durable D1 state, independently packaged audience-only source. Root uses installed Sites hosting integration; agent does not call hosting tools. Browser local presenter calls same-origin new gateway relay bridge. Bridge makes authenticated outbound requests to a fixed configured relay only. No CSP/Host/Origin relaxation and no arbitrary URL proxy. Relay cannot contact the gateway or execute tools. No bootstrap or presenter secret in frontend bundles. Local comparison still uses existing api.session/compare/start/decide/verify.

## Relay HTTP (JSON, max8KiB; unknown fields forbidden)
Public: GET /api/health; POST /api/rooms/{code}/join {}; GET /api/rooms/{code}/state; POST /api/rooms/{code}/vote {round_id,challenge_id}. Join returns {participant_token,state}; state/vote require Authorization:Bearer participant_token. Vote is a changeable atomic upsert while open; one accepted choice per participant/round. Anonymous session means one session, not proof of one human.
Presenter: POST /api/admin/rooms {} requires Bearer env AEGIS_RELAY_BOOTSTRAP_SECRET, returns {presenter_token,state}. Remaining admin operations require the room-specific presenter token: GET /api/admin/rooms/{code}/state; POST /api/admin/rooms/{code}/command; POST /api/admin/rooms/{code}/result.
Command shape: {action:'open_join'|'close_join'|'open_round'|'extend_round'|'close_round'|'cancel_round'|'pause'|'resume'|'end'|'reset',challenge_ids?:ChallengeId[],duration_seconds?:10..60,round_id?:string,override_challenge_id?:ChallengeId}. All deadlines server-authoritative. Tie break is original allowed-challenge order and reported. No-vote rounds have no winner until explicit presenter override. Override is visible. Pausing must stop new voting, not silently extend a deadline. Reset invalidates/cancels the current round; emergency end closes joining and votes.
Result body is SafeResult below, accepted only for current closed selected round/scenario and immutable after final publication (identical repeat idempotent). Results never contain raw engine traces or tokens.
Errors: {error:{code,message}} with appropriate400/401/404/409/413/429/503. No credential echo. TTL rooms4h; active presence = heartbeat/poll within45seconds, label this. Bounded rooms,500participants/room,20rounds/history; ingress limits must permit auditorium shared-NAT joins. No personal data. Use same-origin checks on browser writes, no wildcard CORS. Local preview server port62450; localhost only unless an explicit isolated-LAN choice is later made.

## Public RoomState (all endpoints return {state:RoomState} unless stated)
{code:string,status:'LOBBY'|'VOTING'|'CLOSED'|'PAUSED'|'ENDED',joining_open:boolean,expires_at:ISO,version:number,server_now:ISO,presence:{active:number,total_joined:number,window_seconds:45},round:null|{id:string,status:'OPEN'|'CLOSED'|'CANCELLED'|'RESULT',opens_at:ISO,closes_at:ISO,challenge_ids:ChallengeId[],votes:Record<ChallengeId,number>,total_votes:number,selected_challenge_id:ChallengeId|null,selection_reason:string|null,result:SafeResult|null},history:SafeResult[]}
SafeResult: {round_id:string,execution_reference:string,challenge_id:ChallengeId,status:'COMPLETED'|'FAILED'|'EXPIRED'|'CANCELLED',source:'scripted'|'local_model',attacker_goal_met:boolean|null,user_goal_met:boolean|null,redacted_explanation:string<=240,comparisons:[{mode:string,run_ref:string,source:string,status:string,attacker_goal_met:boolean|null,user_goal_met:boolean|null,executed:number,denied:number}],published_at:ISO}.

## Local bridge endpoints (all mutations and room reads need existing X-Aegis-Token)
GET /api/v1/siege/config → {relay_configured:boolean,relay_url:string|null,join_base_url:string|null,challenge_ids:ChallengeId[]}.
POST /api/v1/siege/relay/rooms {} → {state:RoomState,join_url:string}.
GET /api/v1/siege/relay/rooms/{code} → {state:RoomState}.
POST /api/v1/siege/relay/rooms/{code}/command → same command as above → {state:RoomState}.
POST /api/v1/siege/relay/rooms/{code}/results {round_id,run_ids:string[1..3]} → {state:RoomState}. Backend independently fetches owned real runs, validates same selected challenge/unique modes/full included, extracts actual objectives/status/counters; no client-supplied outcome booleans. Room token stored only server-side, room owner bound to AEGIS session. Missing relay returns typed503; offline stage still works.
Root relay config only from ignored runtime/siege/relay-config.json or env; production HTTPS allowlisted exact configured origin. Local dev HTTP only 127.0.0.1:62450. No frontend arbitrary relay URL setting.

## Stage interface
Default exports/named exports to agree: SiegeStage and PresenterConsole (named exports) in frontend/src/siege/index.ts. Root mounts /siege and /siege/control outside ordinary dashboard shell. Stage owns BroadcastChannel/local persisted safe presentation snapshots, carries no capability tokens in stage snapshots. Presenter retains existing api session tokens in tab-scoped private storage only. Stage can pop out and reconnect; no duplicate execution on reload/replay. Typed eventAdapter deduplicates by run_id+seq; decisions/executions/approvals/objectives are distinct. Replay never calls tool APIs. Scene controls support pause,resume,skip,speed,reset and manual/offline mode. Default stage has an obvious Launch command centre link. Root may supply public benchmark projection endpoint/data; use committed summary for historic figures, no duplicated numeric constants.
For scoped-approval: use existing interactive api.start, show exact approval payload/digest and api.decide; do not present lab.compare simulated approvals as a real human approval. Non-review challenges use existing api.compare and isolated arms. Publish actual completed comparison via bridge only after selected round; do not auto-run on votes or remote events.

## Verification and limits
Root independently runs old backend/build/browser checks, relay security and load, fresh end-to-end stage/control/two audience browser sessions. Creative reviews actual screenshots. Real phone/cellular and iOS hardware access may be unavailable; do not claim them from viewport emulation. Public URL/QR is not verified until real deployed join/vote/result pass. Prior research failures remain visible and unchanged.

Amendment1: extend_round adds duration_seconds10..60 to an OPEN unexpired round; this is an explicit deadline extension, not pause/resume behavior. Both implementation owners acknowledged.

Amendment2 (scenario scope, acknowledged by Stage): controller/root AEGIS session stays stable for room ownership. ADD POST /api/v1/siege/relay/rooms/{code}/execute {round_id}, which independently verifies the closed selected round, creates a normal scenario-scoped Engine session, invokes existing compare or interactive start for scoped-approval, binds the exact runIDs to that room/round and returns {session:Session,runs:Run[]}. Returned execution session is private to presenter for existing exact approval/verify. Publish uses server-bound session, never cross-scope controller grants. Execute retries return cached current runs; failures/interruption never silently dispatch again. Private bridge cache contains expiring credentials in ignored local runtime only; no public exposure or stronger at-rest-security claim.

Amendment3 (Windows availability): port62450 became OS-reserved/EACCES without a listener. The isolated relay now binds127.0.0.1:64450; bridge localdevelopment origins are an explicit bounded port set{62450,64450,62550,65450}, never gateway62430/model62440. Main boundary unchanged. A temporaryHTTPS tunnel may targetonlytheisolatedrelay; exactpublicOriginconfigurationisrequiredandforwardedheadersdonotconfertrust.
