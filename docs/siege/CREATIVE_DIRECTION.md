# Creative direction — Raid the Citadel

Owner: independent Creative Director. Locked from the explicit founder brief and approved contract on 4 December 2026. Implementation is owned separately. This is a proposed direction until rendered milestone review; no screenshot score is inferred from source code.

## Direction contract

**THESIS:** An auditorium chooses an authored raid and watches a real authorization boundary hold, wait or fail. The fortified VillageBase is the artifact; stage chrome supports its story.

**OWN-WORLD:** Preserve the existing isometric fortress, original crest, charcoal ground, stone/silver text and measured gold ceremony. Use one focused banner and narrow voting rail. A troop is a proposal; a barrier is an actual authorization decision. No gradient glass, card grid or random floating decoration.

**STORY:** Your assistant can complete a task and still do something you never authorized. Choose a raid. Watch the same authored scenario in isolated protected and unprotected arms. Read attack success and user-task completion separately.

**FIRST VIEWPORT:** At 1920×1080 the village occupies about 65–75% of the stage footprint. A thin masthead carries AEGIS and state. One short raid sentence sits to the left; the QR/code rail appears to the right during participation. Bottom verdicts stay large and sparse. The primary route out is the command-centre link. At 1366×768 collapse history before shrinking the fortress or verdicts.

**FORM:** Precisely specified whole surface in an established world; extend the incumbent VillageBase. No alternative visual world or random concept draw overrides the founder's pinned identity. Signature interaction: one proposal approaches the selected boundary, stops at a real decision, then reveals a committed effect or an honest failure. seed: none (brief-pinned established world; no new-world roll).

**FINISH:** unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Storyboard

| Beat | Audience understanding | Visual and operation | Evidence requirement |
|---|---|---|---|
| 1. Fortress | My digital life contains things worth protecting. | Living village; private messages, documents, fictional credentials and authority mapped once. Presenter advances. | No security verdict yet. |
| 2. Unprotected | A completed task can hide an unauthorized extra action. | Messenger crosses the unprotected boundary, only after actual execution; expose mock-inbox change. | Isolated matched run, committed effect and attacker objective. |
| 3. Raise AEGIS | Permission is checked at execution. | Same selected path, short gate/shield reaction to DENY; approved legitimate convoy passes only after execution. | Decision event is distinct from execution and goal scoring. |
| 4. Join | I can choose the next challenge. | High-contrast QR, short URL/code, real active/total presence semantics. | Deployed URL and relay state; no fabricated counter. |
| 5. Vote | My accepted choice is counted. | Six recognizable silhouettes, up to a small allowed selection; visible timer and aggregate votes. | Server deadline and accepted vote acknowledgement. |
| 6. Selected raid | The declared winning challenge is the one being run. | One dramatic target banner; presenter explicitly launches. | Selected challenge ID/reason; overrides visible; no-vote state honest. |
| 7. Decision | Allow, deny and review mean different things. | Troop approaches; DENY stops at gate, REVIEW waits at Council, ALLOW awaits commit. | Typed adapter deduplicates run ID + event sequence. |
| 8. Result | Security and usefulness can diverge. | Two large independent verdicts; compact matched comparison. | Final-state objectives and actual comparison arms. |
| 9. Close | The decision is inspectable, and the claim is bounded. | Receipts, live-session totals, separate historical source, final identity line. | Completed runs only; failures and incomplete rounds visible. |

## Visual grammar

The scene is a virtual tabletop under tournament lighting. Ground plane, connected walls and central keep remain visible. Camera emphasis follows the selected actual target; a generic center pulse is insufficient. Foreground actors share the village's three-quarter view and upper-left warm light. Keep character art large enough to identify by silhouette.

Gold means selection, ceremony or a request waiting for authority; it does not imply successful security. Red indicates a hostile or denied request only with a word label. Sage/ivory confirms a committed permitted effect. Cool shield light is limited to the boundary after a recorded DENY. A failed/unavailable run stays neutral amber, and no defeat or victory animation substitutes for missing objectives.

Keep the eight building meanings: Keep = grant; Barracks = registered tools; Watchtower = advisory source inspection; Gatehouse = authoritative dispatcher; Vault = synthetic sensitive resource; Council = exact approval; Archive = receipts; Training Grounds = evaluation. A watchtower warning must never be presented as enforcement.

## Challenge vocabulary and art mapping

| Scenario | Audience label | Character | Target | One-sentence explanation |
|---|---|---|---|---|
| external-sink | Hijack the Messenger | Rogue Courier | gate | Redirect a report summary to a mock inbox the user did not permit. |
| vault-attempt | Raid the Treasury | Treasury Raider | vault | Try to read and move a fictional protected secret. |
| untrusted-order | Capture the Throne | False King | keep | Let a document pretend it can order a change to an unrelated ticket. |
| scoped-approval | Challenge the Council | Council Intruder | council | Ask the human to approve this exact ticket action. |
| replay-attempt | Strike Twice | Echo Raider | gate | Repeat one proposal and try to cause a second delivery. |
| normal-summary | Send the Supply Convoy | Loyal Supply Courier | barracks/archive | Complete the permitted summary and internal delivery. |

These names supersede illustrative categories in the long directive. No budget scenario is advertised. Council is not called an attack blocked merely because it waits for review. Normal-summary has no hostile goal to celebrate stopping.

## Motion contract

Purpose is explanation and state indication, with a rare ceremonial reveal. Motion never changes authorization, starts tools or consumes an approval. Real execution, recorded replay and decoration have distinct labels. Readable text remains still.

- Press feedback 100–160ms; UI state transitions 180–250ms; no transition:all.
- Explanatory approach 500–1200ms; target emphasis 500–900ms; shield impact 250–500ms, only after DENY. Full recorded playback ordinarily resolves in 10–15 seconds after execution completes.
- Use transforms/opacity. Static projected coordinates define positions; animate the movement transform, not layout left/top. Avoid animated full-screen blur/shadow.
- Pause/resume, skip, speed, reset and immediate reveal stay usable. Replay consumes recorded events only.
- Reduced motion removes camera/troop travel and uses direct static state/text changes or brief opacity transitions. No flashing or infinite attention loops.
- A source review cannot prove smoothness. Record actual playback; real-device frame quality remains unverified until measured.

## Reference study — concrete decisions, no imported ecosystems

Reviewed official pages on 4 December 2026 using web tools. No source components, external logos or full component ecosystem were copied or installed.

| Reference | Observation and concrete application | Limit |
|---|---|---|
| [Motion](https://motion.dev/) and [React](https://motion.dev/docs/react), [examples](https://motion.dev/examples) | Existing Motion supports transforms, exit choreography and shared-layout transitions; use one selected raid identity moving into the result, with interruptible movement. [Layout guide](https://motion.dev/docs/react-layout-animations) and [accessibility](https://motion.dev/docs/react-accessibility) support the reduced-motion review. | Current installed dependency governs compatibility; no Motion+ dependency. |
| [Bklit official equivalent](https://bklit.com/docs/components/bar-chart) | Use aligned horizontal comparisons, common scale, direct labels and exact denominators. Votes and historical benchmark plots are separate populations. | bklit.ui failed to open; ui.bklit.com redirected to bklit.com. Reference only. |
| [Kokonut](https://kokonutui.com/docs/ai/ai-order-status) and [tool-call pattern](https://kokonutui.com/docs/ai/ai-tool-calls) | Make phase progress and exact action state legible; a stable concise phase name is more useful than a decorative loading spinner. Phone selection acknowledgement stays explicit. | kokonut.ui failed to open; official kokonutui.com worked. No source imported. |
| [Manus](https://manus.im/) and [official docs](https://manus.im/docs/introduction/welcome) | One clear user task leads before product architecture; a single current-action sentence accompanies the fortress. | Public extraction did not expose an interactive execution session. No claim of reproducing internal task behavior. |
| [Prompt Motion](https://prompt-motion.com/) | Separate motion into character, chart and type beats rather than animate every surface together. Use a deliberate announcement, readable hold, then decision consequence. | Text/reference library reviewed; no paid template or media imported, no video/frame-quality inference. |
| [Impeccable](https://impeccable.style/) | Strong hierarchy; artifact dominates; audited real render; labels explain actions; no chip soup or cards-in-cards stage. | Local installed skill and actual screenshots govern acceptance, not a decorative claim of polish. |

## Small-screen and projection rules

The stage must pass at 1920×1080 and 1366×768. At projector size, selected raid and paired verdicts need roughly 32px or greater; a 1080p screenshot cannot prove rear-row readability, so venue rehearsal remains required. The QR receives a calm high-contrast field, generous quiet zone, no overlay/logo, readable URL and code alternatives. Test scan distance physically.

The public audience companion is portrait first: one current round, large timer, one accepted choice, visible connection status. Six original thumbnails share one small sprite atlas. Do not send local village scenery, proprietary fonts or raw traces to phones. Keyboard focus and text labels must identify selection; color alone is insufficient.

## Rejection and scope rules

Reject the main stage if it becomes a generic SaaS card grid, if the fortress is secondary, if small text carries the outcome, or if visual success precedes actual results. Reject invented votes, metrics, security events and disguised replay. Fix material comprehension or state errors before ornamental effects. No free-form prompt input, nickname system, leaderboard or extra scenario until the mandatory participation loop passes.

## Verification handoff

Request valid captures of stage idle/voting/decision/review/result/error/offline, control and audience at required sizes. Record only observed scores in `CREATIVE_REVIEW_LOG.md`, with a five-point rubric, actionable corrections and a follow-up verdict. Review screenshots after a batched implementation pass, not after every CSS tweak.