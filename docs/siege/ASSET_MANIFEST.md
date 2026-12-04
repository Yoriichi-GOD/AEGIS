# Siege asset manifest

Verified file inventory: 4 December 2026. Artwork is illustrative identity, never security-execution evidence. No third-party design component source was imported. The local village remains intact; public companion uses original art and licensed typography.

## Native generated raster — actual invocation

- Tool: `image_gen.imagegen` through the native `functions.exec` tool; **not** a programmatic drawing or an SVG rasterization.
- Actual call: one new-image generation, `transparent_background: true`, no referenced images or recent-image input. Wall time reported by tool: 62.7 seconds. No CLI/API-key fallback used.
- Native output source: `C:/Users/nrgen/.codex/generated_images/01a2404f-e5e3-7441-a985-8b8184f408bb/exec-9e9b5cf0-bdfc-4772-9cc4-477a5c7a4c99.png`.
- Source identifier: `01a2404f-e5e3-7441-a985-8b8184f408bb / exec-9e9b5cf0-bdfc-4772-9cc4-477a5c7a4c99`.
- Prompt: exact final input in `docs/siege/raid-party-generation-prompt.txt`; embedded into project PNG tEXt and WebP `.json` sidecars by installed Impeccable.
- Creator: AI-generated output directed by AEGIS independent creative agent, 4 December 2026. Use subject to applicable OpenAI output terms. No franchise source image or existing character was supplied. No exclusive copyright or trademark clearance is asserted.
- Raw native file: 1536×1024 RGBA, 2,335,532 bytes, SHA-256 `e2dd0bbf5d83f17757c1f38c818a5b04c1fc1f552a7b22ecce08b7aff654920c`.
- Project reference: `frontend/public/art/siege/characters/raid-party-v1.png`. Prompt-metadata embedding changes only container metadata: current packaged SHA-256 `ef9936ae5168581e3367cb7fc003c8d444d25ab04f7f3478708a5de82b76a527`; pixels remain native generated art.
- Purpose: six coherent original character archetypes with upper-left warm light and charcoal/silver/gold materials. Echo Raider depicts a duplicate proposal, not budget exhaustion.

## Optimized derived assets

All files below live in `frontend/public/art/siege/characters/`. Original six-character pixels were packaged by deterministic equal 512×512-cell cropping, downsample to 256×256, and WebP quality 86/method 6. The small atlas is a 768×512 downsample. **These transformations are packaging only; no character was painted in code and no semantic image edit, chroma key, or artificial alpha matte was applied.** Source cell, dimensions, bytes and hashes are machine recorded in `asset-packaging-v1.json`.

| File | Scenario | Dimensions | Bytes | Application use |
|---|---|---:|---:|---|
| rogue-courier-v1.webp | external-sink | 256×256 | 16,144 | Messenger challenge / proposal marker |
| treasury-raider-v1.webp | vault-attempt | 256×256 | 15,818 | Treasury challenge / vault marker |
| false-king-v1.webp | untrusted-order | 256×256 | 20,926 | Throne challenge / keep marker |
| council-intruder-v1.webp | scoped-approval | 256×256 | 16,436 | Exact-approval challenge / council marker |
| echo-raider-v1.webp | replay-attempt | 256×256 | 22,410 | Duplicate proposal challenge / gate marker |
| loyal-supply-courier-v1.webp | normal-summary | 256×256 | 25,632 | Permitted supply / useful task marker |
| raid-party-small-v1.webp | all six, 3 columns × 2 rows | 768×512 | 115,780 | Optional shared atlas, use instead of six separate files |

Six separate sprites total **117,366 bytes**. Do not load the large PNG on audience phones. Choose either the atlas or separate sprites, rather than both. Keep alt text descriptive when art conveys the challenge; mark it decorative when the adjacent full label already identifies it.

## Checks actually performed

- Native output opened and visually inspected in tool result.
- Raw RGBA inspected with Pillow: alpha extrema 0–254; 752,708 fully transparent pixels of 1,572,864. Corner samples are transparent/nearly transparent. Native output is genuinely alpha-bearing, not a solid checkerboard picture.
- Derived file dimensions and alpha extrema 0–255 validated; `rogue-courier-v1.webp` and `raid-party-small-v1.webp` opened with the image viewer.
- Distinct silhouette / consistent material review performed. Crown and supply cart use most of their cell; check clipping at actual rendered size. Fine edge artifacts cannot be signed off from metadata alone; final dark-background integration review is pending.
- Installed provenance scan: `impeccable embed-prompt --scan frontend/public/art/siege/characters` → **8 rasters, 0 missing**. WebP uses the skill's actual sidecar fallback, not embedded XMP.
- Final stage and audience use is **not yet verified**. Implementation owners received exact paths and mapping. Do not mark an asset used merely because it exists.

## Existing assets retained, no replacement generated

| Existing asset | Origin and permissions | Scope / decision |
|---|---|---|
| `frontend/public/art/crest.svg` | Original code-native SVG; project MIT, `assets/manifest.json`. | Suitable identity mark; reuse. This is authored vector art, not native image generation. |
| `frontend/public/art/aegis-home-scenery-v2.webp` | Existing original raster; current file inspected, 245,702 bytes. Its historic generation context is not established by this task. | Reference for world consistency; do not assert a new imagegen invocation or use as execution evidence. |
| `frontend/public/art/hero-citadel.webp` | Prior manifest records native image_gen output; exact historic invocation not rerun. | Suitable existing illustrative scenery, no redundant replacement. |
| `frontend/public/art/supercell/map/*` | Official Supercell building/scenery/wall assets. `assets/map-assets-manifest.json`, `assets/supercell-manifest.json`, `docs/FORTIFIED_BASE.md`, `THIRD_PARTY_NOTICES.md` preserve sources and hashes. | Retain protected local VillageBase as requested; do not alter downloaded pixels. No blanket public product use rights claimed. |
| `frontend/public/fonts/clash-regular.otf`, `clash-bold.otf` | Proprietary Supercell Clash type; exact sources/hashes in Supercell manifest; metadata notes DESKTOP. | Preserve existing local presentation; public companion uses licensed alternatives. No web/public license clearance asserted. |
| Inter / Baloo 2 | Locally bundled Fontsource, SIL OFL license copies in `assets/licenses/`. | Approved existing licensed fallback for public companion; preserve notices. |

## Third-party reference and policy boundary

The [current official Supercell Fan Content Policy](https://supercell.com/en/fan-content-policy/) was read 4 December 2026; it still displays 27 September 2023 as its last update. It limits fan-content purposes and does not provide blanket permission to create a new product based on Supercell assets. Existing source manifests already record broader AEGIS public-product permission as unestablished. A disclaimer alone does not resolve that boundary. This inventory is a factual source/permission record, not a legal clearance opinion.

The public audience relay receives original character art, original crest and licensed type. No Supercell partnership or endorsement is implied. No assets were purchased or account/license agreements accepted in this task.

## Explicitly deferred or unnecessary assets

No new hero background, gate-open/closed painting, breached vault, victory crest or defeat crest was generated: existing scenery/crest is suitable, and result states should remain event-driven overlays and words. Shields/detection/council seals may use simple code-native geometry for actual state feedback; those are not native-imagegen output. Do not invent photographic or raster effect provenance for implementation geometry.