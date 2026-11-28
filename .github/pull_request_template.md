<!--
Thanks for contributing to shardline! Fill in what applies and delete what doesn't.
Small, focused PRs are reviewed fastest. If this is a large change, it should have an issue where the approach was agreed first.
-->

## Summary

<!-- What this changes and why, in a few sentences. Link the design discussion if there was one. -->

Closes #

## Area

- [ ] Engine (`worker/src/ggml_backend.cc`, numerics, architectures)
- [ ] Worker (gRPC service, devices, discovery)
- [ ] Coordinator (`python/shardline`, pipeline, CLI)
- [ ] Protocol (`proto/shardline/v1`)
- [ ] CI / packaging / release
- [ ] Docs

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change (protocol, CLI flags or behaviour that existing users rely on)
- [ ] Refactor / tests only, no change in behaviour
- [ ] Docs only

## How it was tested

<!-- Tick what you ran locally. CI runs most of these too, but say what you checked by hand,
     especially anything CI can't run (Metal, CUDA, several machines). -->

- [ ] `uv run ruff check && uv run ruff format --check`
- [ ] `uv run pytest`
- [ ] `cmake --build --preset cpu && ctest --preset cpu` (in `worker/`)
- [ ] `SHARDLINE_WORKER_BIN=worker/build/cpu/shardline-worker uv run pytest` (Python against the real worker)
- [ ] `scripts/e2e_smoke.sh --backend cpu`
- [ ] On hardware CI doesn't have: <!-- e.g. --backend metal on M2 Pro, --preset cuda on RTX 4070, two machines over Ethernet -->

## Correctness and compatibility

<!-- Skip a line that doesn't apply. -->

- **Numerics:** <!-- Does a split still match a single worker bit for bit on the same backend? If you touched the engine, paste the `scripts/compare.py` or e2e_smoke result. -->
- **Protocol:** <!-- If proto/ changed, do `buf lint`, `buf format --diff` and `buf breaking` pass? If it's breaking, why can't it be additive? -->
- **Performance:** <!-- If this affects speed or memory, give before/after numbers, the hardware, and how you measured. -->

## Checklist

- [ ] The issue was discussed or assigned to me before I started (not needed for small fixes)
- [ ] I checked there's no other open PR for the same change
- [ ] New behaviour has tests; a bug fix has a test that fails without it
- [ ] Docs are updated where needed (the README status table, `docs/architecture.md`)
- [ ] Commits are focused, and each message says what changed and why

## Notes for the reviewer

<!-- Anything you're unsure about, follow-ups you left out on purpose, or where to start reading. -->
