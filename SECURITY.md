# Security policy — strata-24g

- This fork is **source-only**; there is no auto-update, telemetry, or network access at build or
  start. Model files are fetched separately by the operator and are not part of this repo.
- Run it on **127.0.0.1** with `--api-key`; do not expose the port to the Internet. Use a reverse
  proxy with TLS/auth if remote access is required.
- One GPU, one slot: do not run it beside a second large model. The 24 GB card cannot host two
  near-limit models.
- Model packs are untrusted input: verify SHA-256 from the publisher and keep a local manifest.
  Do not load packs from unknown sources.
- Report vulnerabilities privately to the repository owner before public disclosure. Do not include
  model weights, API keys, customer data, or prompts in reports.
- Upstream attribution and MIT license are retained; model licenses (Qwen community license for
  Qwen3.8-Flash-Next) apply to the weights, not to this repository's code.
