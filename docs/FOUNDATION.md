# Mindful — Foundation
Adapt and overcome the old. Preserve the art. Enhance the experience.

## Scope
16-bit SNES-class 2D first. Chrono Trigger is a proposed benchmark using legally obtained local captures. 32-bit work is deferred until the 2D pipeline is proven; geometry, depth and materials require additional research.

## Architecture
Capture adapter -> native frame + timing -> optional masks -> renderer -> presentation. Original frame bypass always available. Keep emulator and inference interfaces separate. Start with offline PNG sequences; later evaluate RetroArch integration and Vulkan compute. No GPU readback in the eventual fast path where avoidable. No network requirement for inference.

## Candidate models
- Baselines: nearest neighbor, integer scaling, xBR-style shader.
- ESPCN and FSRCNN: lightweight supervised super-resolution candidates.
- Real-ESRGAN AnimeVideo v3 and Anime 6B: pretrained comparison candidates, not assumed pixel-art safe.
- Real-CUGAN: optional comparison.
- Qwen-VL: optional offline scene labeling research, never in the per-frame path.
- BasicVSR++: offline temporal research only until latency is measured.
Review upstream code and weight licenses independently; pin versions and hashes before use. Vulkan via ncnn is a candidate, not a verified backend for every model.

## Enhancement profiles
Preserve (default): retain pixel grid and palette. Restore: optional reconstruction. Illuminate: explicit lighting effects with authored masks or scene metadata. Reimagine: experimental HD-2D. A flat framebuffer cannot reliably reveal depth, light sources or sprite layers; do not promise faithful reconstruction from RGB alone. Protect text and HUD; bypass when masks are uncertain.

## Data
Use original or appropriately licensed paired pixel-art scenes. Generate controlled degradations and frame sequences; split by scene, not random frames. Sea of Stars, Chained Echoes, Eastward and Octopath Traveler II are visual references, not authorized training datasets. No commercial captures, ROMs, saves or unapproved weights in Git. Record provenance and license for every dataset.

## Gates
G0: reproducible screenshot comparisons against integer scaling. Record model/version, device, resolution, latency and artifact notes.
G1: video sequences with scrolling, animation, text, fades and palette changes. Check temporal flicker and motion trails; compare against baseline and human review.
G2: live 60 Hz target on RX 6600 8GB. Measure end-to-end p50/p95/p99 frame time, added latency, VRAM, dropped frames and baseline emulator performance. Total budget 16.67 ms; target enhancement p95 <= 4 ms initially, not a demonstrated result. Fall back to original on overload. No unbounded queues.
G3: one emulator integration, instant bypass, no ROM/save writes. Test save integrity and input responsiveness.
G4: train specialized models only after baselines identify measurable gaps.
G5: evaluate 32-bit architecture and optional Bato-Void integration separately.

## Governance
Offline-first, vendor-neutral, opt-in per game. Preserve original art over photorealism. Never modify ROMs or saves. No automatic downloads or telemetry. No claims of compatibility or performance without evidence. No license selected on owner's behalf. This is a design proposal, not a working renderer.
