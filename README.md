# FlatWorld Studio — Render Runner

Public GitHub Actions runner for remote rendering. The source project, code, and assets remain in the private repository `muhammadnasrullah175z/flatworld-studio`.

## Repositories

- Private source: `muhammadnasrullah175z/flatworld-studio` — Three.js scenes, Remotion compositions, code, dependencies, assets, and episode content.
- This public runner: orchestration workflows only. It checks out the private source at a requested ref and runs the selected render task.

## Implemented workflow

Open **Actions → FlatWorld Render → Run workflow**.

Modes:
1. `preflight` — validate source files, install locked dependencies with `npm ci`, run typecheck, tests, build, and list Remotion compositions. Does not render video.
2. `still` — render selected zero-based frames as PNGs for visual inspection.
3. `test` — render a real MP4 for 5, 15, or 30 seconds at 1080×1920 and 30 FPS, then verify codec, dimensions, frame rate, frame count, and duration with ffprobe.

Default source ref is `fix/technical-stabilization`; final/reproducible runs should use an immutable commit SHA after validation.

## Required secret

Configure repository secret:

- `FLATWORLD_SOURCE_READ_TOKEN`: fine-grained GitHub token with **Contents: Read-only** access to `muhammadnasrullah175z/flatworld-studio` only.

Never put the token in workflow inputs, files, logs, commits, or artifacts. The checkout uses `persist-credentials: false`.

## Important current blockers

- The inspected `fix/technical-stabilization` source ref did **not** contain `package-lock.json`. The workflow deliberately fails closed until a verified lockfile is committed. It will not substitute `npm install` or invent a lockfile.
- The existing `FarmDemo` composition is currently configured for 24 FPS and 360 frames. The test workflow explicitly requests 30 FPS and a frame range calculated from the selected duration; confirm the rendered output and inspect the actual motion before treating the demo as production-ready.
- A successful workflow requires the secret above and a source ref with a committed lockfile.

## Security and artifact visibility

This runner repository is public. GitHub Actions artifacts and generated MP4/still outputs may be accessible to people who can view this public repository. Do not render private episodes, unpublished scripts, sensitive audio, or confidential material here. Only use synthetic/public-safe test scenes until artifact visibility is moved to an appropriately private storage/repository or explicitly approved.

Private source files are checked out only during the job and are not uploaded as artifacts. Current workflow artifacts contain only generated still images or test MP4/QC output and expire after 3 days.

## Reference

The previous Asal Rakit renderer in `muhammadnasrullah175z/animated-octo-umbrella` used one manual-dispatch workflow with a preparation stage, bounded render matrix, artifact transfer, repair support, and packaging/QC. This FlatWorld runner starts with preflight, still, and short-test modes first; full sharding, repair, and production packaging are intentionally not enabled until the FlatWorld render contract and deterministic frame pipeline are verified.

## Next stages

- Add a versioned render manifest and deterministic frame contract in the private source repository.
- Validate a 15-second test MP4 and inspect representative frames.
- Then add bounded full-render sharding, failed-shard repair, master-frame preservation, final audio mux, and expanded QC.
