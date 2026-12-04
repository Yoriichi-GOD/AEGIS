# AEGIS composition brief

LOOK: 1920×1080, nominal30fps, black #0c0c0c and white #f8f8f6; Times New Roman regular90–112px for reading and narration headlines; existing Clash bold23–30px purpose labels and162px AEGIS title. Product screenshots retain original colours so evidence is faithful. No gradients, waveform decoration or invented metrics.

The opening shows a clear trust conflict. The middle shows a real Citadel authored replay and explains the boundary: Gemini proposes, AEGIS authorizes. The actual Gemini run scene says “Task completed. Receipts verified.” This is a completed fictional-tool workflow, not a causal claim that Gemini attacked or that the gateway prevented a model attack. The final AEGIS frame carries the exact supplied team names.

## Voice and timing
Use the supplied ElevenLabs narration, measured26.697125s. A100ms selected-poster hold is recorded first, followed by the27.5s visual timeline. Actual delivered MP4 duration27.540933s; no voice is cut. No music bed was added because no suitable cached track was available and narration clarity was primary.

Scenes: hook0–4; permission boundary4–9; Gemini proposal/gate9–16.5; actual Gemini task+receipt16.5–21.5; AEGIS/teamoutro21.5–27.5. Text enters0.4s and holds; three checks enter at0.38s intervals and remain together. Product captures have restrained camera drift. The first decoded frame is the selected AEGIS poster, not an empty entrance.

## Files and rendering
`composition/index.html` plus`composition/compositions/*.html` is the editable HyperFrames source. A full check was attempted: lint/runtime passed, layout caught two footer overlaps that were corrected, audio check could not run without ffprobe. No full HyperFrames check pass is claimed.

`record-native.mjs` is the working fallback renderer. It uses Edge’s native H.264+AAC MediaRecorder and a deterministic Canvas drawing timeline. `verify-video.mjs` independently loads the actual encoded MP4 over an isolated local HTTP origin, seeks decoded frames, and analyzes its decoded audio with WebAudio.

The delivered MP4 was decoded as1920×1080,27.540933s. Actual encoded speech audio maxRMS0.137329,332742 decoded audio bytes; AACaudio and H.264video tracks are present. See`verification.json`for measured results.

## Fonts and publication
Windows Times New Roman font files are local render prerequisites, not project-code license grants. Before rendering on Windows, copy the locally licensed`C:\Windows\Fonts\times.ttf`to`composition/assets/fonts/times.ttf`. The public artifact package may omit that binary. The existing project Clash font retains its separate attribution/terms. Do not publish tools/,caches,node_modules or credentials.
