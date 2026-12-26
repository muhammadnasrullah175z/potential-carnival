# FlatWorld Studio — Render Runner

Public GitHub Actions repository for remote video rendering of FlatWorld Studio.

## Architecture

- **Private source repository:** `muhammadnasrullah175z/flatworld-studio`
  - Three.js scene engine and shared scene factory
  - Remotion compositions and deterministic frame adapter
  - Episode manifests, assets, audio, and dependency lockfiles
- **This public repository:** orchestration only
  - Workflow dispatch, private-source checkout, bounded frame sharding
  - Artifact transfer, FFmpeg packaging, and post-render quality control

Three.js is the canonical 3D world. Remotion owns the video frame clock, composition, transitions, captions, and audio synchronization. GitHub Actions runs the remote render jobs.

## Current status

This repository is an initial scaffold. The private FlatWorld Studio project currently has a realtime Three.js preview foundation, but the Remotion composition, deterministic absolute-frame adapter, dependency lockfile, and render manifest contract have not yet been implemented and validated.

**Do not dispatch production renders yet.** Add the workflow only after a small Remotion proof composition can render reproducibly from a pinned source revision.

## Planned workflow modes

1. `preflight` — validate source ref, manifest, dependencies, assets, and browser/GL capability.
2. `still` — render selected frames/contact sheet for visual review.
3. `full` — render the complete composition in bounded shards.
4. `repair` — rerender selected failed/changed frame ranges and reuse successful artifacts.
5. `package` — merge frames/audio, encode MP4, run QC, and publish artifacts.

Start with low parallelism and increase only after measuring runner throughput and Actions quotas. Do not assume 20 parallel jobs are always faster or available.

## Required secret (when workflow is implemented)

Add repository secret:

- `FLATWORLD_SOURCE_READ_TOKEN`: fine-grained GitHub token with **Contents: Read-only** access to `muhammadnasrullah175z/flatworld-studio` only.

Never put the token in source files, workflow inputs, logs, commits, or artifacts. Public runner jobs must not receive write access to the private source repository.

## Security and reproducibility

- Checkout an exact commit or immutable tag for final renders, never a moving branch.
- Pin third-party Actions by full commit SHA.
- Use least-privilege `GITHUB_TOKEN` permissions and `persist-credentials: false`.
- Validate workflow inputs and allowed episode paths.
- Keep private source and assets out of public commits and public artifacts unless explicitly approved.
- Record source SHA, workflow SHA, lockfile hash, render profile, dimensions, FPS, total frames, seed, and QC results.
- Preserve successful frame shards so repair jobs do not repeat expensive work.

## Related repositories

- Private studio: https://github.com/muhammadnasrullah175z/flatworld-studio
- Rendering reference (Asal Rakit): https://github.com/muhammadnasrullah175z/animated-octo-umbrella

This runner must not copy Asal Rakit's project-specific paths, secrets, episode assumptions, or blindly reuse its 20-job matrix.
