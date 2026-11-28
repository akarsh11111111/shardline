# Security policy

## Supported versions

shardline is pre-alpha. Fixes go to `main` and into the next release; older releases are not patched.

| Version | Supported |
|---|---|
| `main` | Yes |
| Latest release | Yes |
| Older releases | No |

## What's known today

These are known gaps, documented in the README, not vulnerabilities to report:

- The worker's gRPC port has **no authentication and no encryption**. Anyone who can reach it can load models from its model directory and run them. It binds `127.0.0.1` by default. `--listen 0.0.0.0:...` exposes it to the network, which is only safe on a network you trust. mTLS cluster join is on the [roadmap](README.md#roadmap).
- `--advertise` announces the worker over mDNS to everything on the local network.

Do report anything that breaks the guarantees the project does make, for example:

- a request that makes the worker read or write a file outside `--model-dir` (models are named by SHA-256 and a request cannot name a path)
- a model file or a `Forward` message that crashes the worker or corrupts its memory
- a release file whose SHA-256 or build provenance doesn't verify (`gh attestation verify <file> --repo visheshrwl/shardline`)

## Reporting a vulnerability

Please **don't open a public issue**. Report it privately through [GitHub's security advisories](https://github.com/visheshrwl/shardline/security/advisories/new). Include the version (`shardline-worker --version`), the platform, and the steps or a file that reproduces it.

This is maintained by one person. I'll acknowledge the report, agree on a fix and a disclosure date with you, and credit you in the advisory unless you'd rather not be named.
