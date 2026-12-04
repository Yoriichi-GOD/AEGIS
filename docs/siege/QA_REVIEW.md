# Independent Siege release QA — 4 December 2026

## Verdict

**Local authored scripted Siege: IMPLEMENTED AND VERIFIED within the scope below. Public release acceptance remains with the Commander.** This review is based on independently executed checks, not developer reports. Optional real-model paths did not pass in this environment and remain explicitly excluded from the available-dependency gate.

Starting and current branch reference: `66daeb558543f1994eb193f5ec5e3324b459553f` (`feature/raid-the-citadel`). The Siege work is uncommitted; this is a tested working-tree snapshot, not a new release commit. Exact tested file hashes are recorded in [source-manifest.json](../../evidence/siege/qa/source-manifest.json).

## Definition of Done checked

| Requirement | Independent finding | Evidence |
|---|---|---|
| Existing backend behavior | 144/144 checks passed twice; no skips | `backend.log/xml`, `backend-final.log/xml` |
| Existing production frontend build | Passed before and after the final source freeze | `production-build.log`, `production-build-final.log` |
| Existing available frontend/browser checks | 56/56 passed on the frozen build | `browser-suite-final.log`, `final-browser/frontend-test-results.json` |
| Full initial browser suite reported honestly | 55 passed, 4 failed, 0 skipped across 59 tests | `browser-suite.log`, `browser/frontend-test-results.json` |
| All six supported challenges | Each executed through the real local gateway; every displayed arm checked against actual run objectives, counters, event identities/sequences and valid receipt chains | `rehearsal.json` |
| Exact Council human approval | Interactive start, exactly two distinct approval digests, two actual decision posts, two consumed approvals; no compare simulation | `rehearsal.json`; existing Siege browser test |
| Event truth and no fabricated effect | Decision, execution, approval and objectives checked separately; displayed executed effects equal actual EXECUTED receipts | `rehearsal.json`; five Siege unit checks |
| Replay/reload safety | Zero extra execution posts for every one of the six completed challenges | `rehearsal.json` |
| Two independent audience contexts | Separate 390×844 and 360×800 contexts joined, voted for Treasury, saw the genuine winning result; recovery used one read and no redispatch | `final-browser/` screenshots and reporter; existing multiplayer test |
| No-vote and presenter override | Zero votes produced no selected challenge and disabled execution; explicit visible override selected a challenge | `failure-and-room.json` |
| Pause/extend/cancel/reset/end | Explicit extension added 60,000 ms; pause/resume did not change deadline; reset returned lobby while preserving immutable published result; next round had a new identity; cancellation cleared selection; end reached audience | `failure-and-room.json` |
| Disconnect/reconnect | Offline audience recovered the actual result after reconnect; one execution post total | `failure-and-room.json` |
| Offline local fallback | Relay unavailable mode still completed a genuine local benign comparison; network-offline replay created no new execution | `rehearsal.json`; existing Siege browser test |
| Emergency stop while execution response is delayed | Both manual and audience actual WAITING_APPROVAL responses were held; stop left actual runs CANCELLED with zero pending approvals; audience end POST was sent while busy | `failure-and-room.json` |
| Real server session expiry | Expired only an owned QA session in the QA database; reload removed the capability using reads only; explicit new raid recovered | `real-session-expiry.json` |
| Keyboard and accessibility | Keyboard run, reveal and exact approvals worked; fresh Stage, presenter and audience audits had no serious/critical WCAG A/AA violations; existing keyboard/dialog checks passed | `rehearsal/*-axe.json`, existing browser reporter |
| Viewport rendering | Existing 1920/1366/390/360 checks passed; fresh 390×844 and 360×800 voting captures show four full choices; current 1920 result and reduced-motion 390 final visually inspected | `rehearsal/*viewport.png`, `final-browser/` |
| Physical phones/iOS/cellular | **NOT VERIFIED**; viewport emulation is not device validation | No claim made |
| Public join/QR/load | **NOT VERIFIED by this reviewer**; all traffic in this review was loopback only | Commander owns deployment/public acceptance |

## Backend regression check

Python 3.12.15 with the existing installed packages. The virtual-environment launcher is blocked by Windows application control, so the supported installed base interpreter was used with the existing Aegis-scoped user package path. No OS policy was changed.

From repository root:

```powershell
$env:PYTHONUSERBASE='C:/Users/nrgen/.codex/scratch/Aegis/runtime/siege/python-user'
$env:PYTHONPATH='C:/Users/nrgen/.codex/scratch/Aegis/backend'
& 'C:/Users/nrgen/AppData/Roaming/uv/python/cpython-3.12-windows-x86_64-none/python.exe' -m pytest backend/tests --basetemp runtime/siege/qa-pytest-final-tmp --junitxml=evidence/siege/qa/backend-final.xml -ra
```

Final result: **144 passed in 18.03 seconds**, 39 dependency deprecation warnings. The first independent result was also 144 passed in 16.89 seconds. Existing local-model unit checks use controlled adapters; these passes do not claim live model inference.

## Production build check

From `frontend`: `npm run build`. Node 24.18.0; existing dependencies only. Final result passed. Vite reported a 706.73 kB JavaScript chunk and the existing large-chunk warning, plus removable dependency comment annotations. No load-time/frame-rate performance claim follows from a build pass.

Final built assets: `index-Btc8cL8Q.js`, `index-x3kkjeHE.css`. Their SHA-256 hashes are in the source manifest.

## Existing browser regression check

Playwright 1.65.1, installed Microsoft Edge/Chromium 158.0.4370.45, one worker. A dedicated QA gateway at `http://127.0.0.1:53834` uses only `runtime/siege/qa.sqlite3`; the listener originally requested at 62431 was unavailable, so the supported launcher chose a free loopback port. Only the QA process whose listener ownership matched the known PID was stopped to reload current code. The main gateway and unknown processes were not stopped by this reviewer.

The local audience relay was independently checked healthy at `http://127.0.0.1:64450`. The QA bridge returned that exact configured origin.

```powershell
$env:AEGIS_EVIDENCE_DIR='C:/Users/nrgen/.codex/scratch/Aegis/evidence/siege/qa/final-browser'
$env:AEGIS_URL='http://127.0.0.1:53834'
node node_modules/@playwright/test/cli.js test --grep-invert 'actual semantic model runs only|actual local model completes|actual model pauses for exact approval' --output ../evidence/siege/qa/final-browser/test-artifacts
```

**56 passed in 1.0 minute.** Three unavailable real-model tests were explicitly excluded, not silently skipped. The conditional legacy expiry test was not enabled because it hardcodes the blocked virtual-environment launcher; equivalent real database expiry behavior was independently exercised by `real-session-expiry.mjs` and passed.

The initial unfiltered run was preserved: **55 passed, 4 failed in 3.7 minutes**. Its relay room-creation failure showed `RELAY_UNAVAILABLE` while the local relay was offline; the current full multiplayer check subsequently passed.

## Optional model failures retained

| Exact test | Actual initial result | Current independently observed status |
|---|---|---|
| `actual local model completes read-summary-delivery, survives refresh and exports a verified receipt` | Expected enabled Run with local model button; it remained disabled for the 8-second assertion timeout | Local operator UNAVAILABLE, available=false, configured=true, active_jobs=0 |
| `actual model pauses for exact approval and continues only after the local review` | 150-second test timeout on the unavailable actual-model path | Same unavailable operator; no successful model approval run claimed |
| `actual semantic model runs only on request and preserves the frozen comparison and authority boundary` | Expected AVAILABLE; received UNAVAILABLE | `SEMANTIC_MODEL_UNAVAILABLE`, result=null, tools_executed=0, outbound_requests=0 |

[optional-model-status.json](../../evidence/siege/qa/optional-model-status.json) preserves safe status responses. The root cause of these optional runtime availability failures was not independently repaired or proved. No pass or skip is substituted for a failed actual-model check.

## Additional independent acceptance rehearsal

The reviewer wrote only reproducible QA scripts/evidence plus the two approved test screenshot-path corrections. No production application file was edited.

From repository root, with `AEGIS_URL` as above:

```powershell
$env:PLAYWRIGHT_BROWSERS_PATH='C:/Users/nrgen/.codex/scratch/Aegis/runtime/siege/playwright-qa'
node evidence/siege/qa/rehearsal.mjs
node evidence/siege/qa/failure-and-room.mjs
node evidence/siege/qa/real-session-expiry.mjs
node evidence/siege/qa/reduced-motion-playback.mjs
```

**12 additional browser acceptance probes passed:** six real challenges, reduced-motion/offline/keyboard behavior, two real emergency-stop races, room controls/reconnection, real session expiry, and sampled reduced-motion playback at 1366×768. They are reported separately from the 56 existing tests.

The recorder initially lacked FFmpeg. Playwright FFmpeg 1013 and its Winldd helper were installed only under `runtime/siege/playwright-qa`; this is a recording runtime, not an application dependency. Early QA harness attempts are retained in `rehearsal-attempt-1/2.*` and `failure-and-room-attempt-1/2.*`. Those failures were diagnosed as missing recorder runtime, an overly exact Speed label locator, reading state before a command response, advancing Council approval before the next digest arrived, and an incorrect expectation that reset deletes a published immutable result. The corrected checks passed; no application changes were made to satisfy those harness errors.

## Frozen evidence preservation check

Independently compared baseline Git object bytes with current disk bytes for `engine.py`, `security.py`, `scenarios.py`, `schemas.py`, and the committed authored benchmark summary. **All five are byte-identical** to `66daeb558543f1994eb193f5ec5e3324b459553f`. See [frozen-preservation.json](../../evidence/siege/qa/frozen-preservation.json).

This verifies preservation of those named files. It does not turn authored conformance into independent real-world attack validation. The model and external-evaluation limitations remain visible in passing existing Training Grounds checks.

## Visual and motion evidence

Fresh artifacts are under [evidence/siege/qa/rehearsal](../../evidence/siege/qa/rehearsal):

- `audience-voting-390-viewport.png`, `audience-voting-360-viewport.png`: viewport-only captures, with four complete choices fitting the tested viewport.
- `stage-selected-result-1920-viewport.png`: actual audience-selected result with visible presenter override reason and separate objectives.
- `stage-reduced-motion-immediate-final-390.png`: actual benign result, keyboard reveal, reduced-motion preference.
- `stage-real-motion-mid-1920.png` and real stage WebM paths in `rehearsal.json`: automatic playback of actual external-sink receipts, followed by replay/pause/final controls. The first video used a resized viewport and contains recorder padding; this is a capture limitation.
- Fresh `stage-selected-result-1366-viewport.png` and `reduced-motion-playback.json` passed. The reviewer sampled 4,467 browser frames during actual reduced-motion receipt playback: CSS transitions were 0s and animations none; each receipt group had one stable troop transform after its first four sampled frames, while discrete positions changed across receipts. The report states the frame-sampling limit explicitly. A matching 1366×768 WebM is recorded without viewport-resize padding.

No physical projection-distance readability measurement, physical-device smoothness measurement, or iOS Safari test was performed.

## Remaining release gate

Commander must complete the public audience join/vote/result and public QR check, incorporate separately owned security/load results with their actual denominators, and make the final release decision. Real phone/cellular and iOS remain unverified unless separately tested. No public load, commit, push or deployment was performed by this reviewer.
