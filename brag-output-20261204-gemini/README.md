# AEGIS — narration demo

## Finished artifact
`brag.mp4` is the 1920×1080 H.264 + AAC demo. `brag.jpg` is the selected decoded poster. User-supplied ElevenLabs narration is preserved, measured at 26.697125 seconds. The nominal film is27.5 seconds so no narration is cut.

## Story and direction
1. App: AEGIS authorizes AI tool proposals before they affect fictional state.
2. Strong claim: consequential actions must earn permission; no perfect-security claim.
3. Visual hook: white editorial opening, two serif lines contrasting an assistant with untrusted instructions.
4. Actual product: the fortified Siege stage and the completed Gemini UI receipt capture.
5. Shortest satisfying film:27.5 seconds because the supplied voice is26.697 seconds.
6. Tone: polished, black and white editorial. Times New Roman for reading; Clash for restrained purpose labels and AEGIS.
7. Audio: supplied voice, no music bed; voice clarity takes priority and no cached music was available.
8. Share copy: AEGIS makes every consequential AI tool action earn permission.
9. Flow: model proposes → authorization decides → inspect actual effects and receipts.

## Storyboard
0–4s: “Your assistant. Someone else’s instructions.”
4–9s: permission gate, actual Citadel stage capture, explicitly labeled authored replay.
9–16.5s: Gemini proposes; AEGIS authorizes. Destination, scope and exact approval enter sequentially and hold.
16.5–21.5s: actual completed Gemini task and receipt-chain capture. It shows useful work and an absent attacker goal; this is not independent proof of security efficacy.
21.5–27.5s: AEGIS and Desi Ghee outro, ending with actions earning permission.

## Reproduction and verification
The primary editable HyperFrames source is `composition/index.html` with five scene files. Its initial checker caught two footer overlaps; these were corrected. Full HyperFrames validation remains blocked on missing ffprobe; no check pass is claimed.

A working browser-native render fallback is `record-native.mjs`: it uses the installed Edge browser, a deterministic Canvas timeline, H.264/AAC MediaRecorder, and the supplied narration. Run from AEGIS with `node brag-output-20261204-gemini/record-native.mjs`.

`verify-video.mjs` loads the actual MP4, reads its decoded dimensions/duration, and seeks five representative frames. `verification.json` and `native-render-verification.json` retain the measurements. User can change text, timing and assets in the source; no media generation API is used.

Source screenshots: `evidence/siege/qa/rehearsal/stage-selected-result-1920-viewport.png` and `evidence/gemini/20261204-live-attempt-2/external-sink-gemini.png`. The former is an authored comparison; the latter is actual Gemini inference and dispatch. Font sources: local Windows Times New Roman and the existing project Clash font. Font ownership is separate from the project's code license.

The tool download folder is a local runtime, not a submission asset. No API key, token, private server configuration or credential is present in the composition.

Source rendering prerequisite: provide your locally licensed Times New Roman as composition/assets/fonts/times.ttf (on Windows, copy it from the Windows Fonts directory). The system font binary is excluded from Git; the rendered video remains self-contained.

