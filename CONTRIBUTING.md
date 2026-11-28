# Contributing to shardline

Thanks for your interest! shardline is pre-alpha and maintained by one person, so a little coordination up front saves everyone time.

## Picking something to work on

- Issues labelled [`good first issue`](https://github.com/visheshrwl/shardline/labels/good%20first%20issue) are self-contained. [`help wanted`](https://github.com/visheshrwl/shardline/labels/help%20wanted) ones are bigger but well specified. Each issue has a **Done when** section: that's what the PR needs to meet.
- **Comment on the issue before you start**, and for anything beyond a small fix, outline your approach. Wait until it's assigned to you. That way two people don't build the same thing and the design is agreed before code review.
- If you've been assigned something and can't continue, say so in the issue. That's fine. An assignment with no activity for two weeks may be reopened for others.
- Typos, broken links and small doc fixes don't need an issue. Just open the PR.

## Layout

| Path | What | Language |
|---|---|---|
| `worker/` | the worker: gRPC service, devices, discovery and the ggml stage engine | C++20, CMake |
| `python/shardline/` | the coordinator: client, pipeline, discovery, CLI | Python 3.11+ |
| `proto/shardline/v1/` | the wire protocol between them | protobuf |
| `scripts/` | Hugging Face oracles, the random-model builder, the end-to-end test | Python, shell |
| `docs/architecture.md` | measurements and design decisions | |

## Setting up

Install the build dependencies listed in the [README](README.md#build) for macOS or Linux, then:

```bash
uv sync                                         # Python package and dev tools
cd worker && cmake --preset cpu && cmake --build --preset cpu && cd ..
```

Presets: `cpu` everywhere, `metal` on Apple Silicon, `cuda` with the CUDA toolkit. The first configure downloads ggml (38 MB, pinned by SHA-256).

## Running the checks

CI runs all of these, and a PR needs them green:

```bash
uv run ruff check && uv run ruff format --check          # Python lint and format
uv run pytest                                            # Python unit tests
ctest --preset cpu                                       # C++ tests (from worker/)
SHARDLINE_WORKER_BIN=worker/build/cpu/shardline-worker uv run pytest   # Python against the real worker
scripts/e2e_smoke.sh --backend cpu                       # a model split across 1-3 workers vs one worker and Hugging Face
buf lint && buf format --diff --exit-code                # if you changed proto/
```

CI has no Apple GPU or NVIDIA GPU. If your change touches Metal or CUDA, run `scripts/e2e_smoke.sh --backend metal` or `ctest --preset cuda` on your own hardware and say what you ran it on in the PR.

## What a PR needs

- **One focused change.** Separate refactors from behaviour changes; small PRs get reviewed sooner.
- **Tests.** New behaviour has a test. A bug fix has a test that fails without the fix. The engine has a high bar: a split must stay bit-exact with a single worker on the same backend, and close to Hugging Face across backends (tolerances in [docs/architecture.md](docs/architecture.md)).
- **Protocol changes are additive.** `buf breaking` runs against `main`. If something really has to break, explain why in the PR.
- **Docs that match.** Update the README status table or `docs/architecture.md` when behaviour or measurements change. Don't claim more than has been measured.
- **Commit messages** follow the existing style: `type(scope): what changed`, for example `fix(worker): resolve the default context length against the model`. Types used here are `feat`, `fix`, `docs`, `test`, `build`, `ci`, `chore`. The body says why.

The PR template has a checklist for all of this.

## Style

- **Python:** ruff, line length 100. `uv run ruff format` fixes formatting.
- **C++:** C++20, built with `-Wall -Wextra -Wpedantic -Werror`. Match the surrounding code: 2-space indent, 100 columns, `snake_case` functions, trailing `_` on members. A `.clang-format` is coming in [#36](https://github.com/visheshrwl/shardline/issues/36).
- **Errors** tell the user what's wrong and what to do: "the model uses RoPE scaling … see issue #8", not "invalid model".

## Troubleshooting

- **`google/protobuf/runtime_version.h: No such file or directory`** when building the worker: the `protoc` on your `PATH` is newer than the protobuf library CMake found, for example a `protoc` in `~/.local/bin` alongside the distro's `libprotobuf`. Point CMake at the matching compiler: `cmake --preset cpu -DProtobuf_PROTOC_EXECUTABLE=/usr/bin/protoc`.
- **A Python test says the stubs are stale** after a proto change: `uv sync --reinstall-package shardline`.
- **The first configure fails downloading ggml** (offline or behind a proxy): pass `-DFETCHCONTENT_SOURCE_DIR_LLAMA_CPP=<a llama.cpp checkout at b11960>`.

## Questions

Ask in the issue you're working on, or open one. Security problems go through [SECURITY.md](SECURITY.md), not public issues. Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

By contributing you agree that your work is licensed under the project's [Apache-2.0 license](LICENSE).
