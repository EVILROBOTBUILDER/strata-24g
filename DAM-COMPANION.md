# strata-24g — a companion fork of UnbiasedStrata

**Status: planning / 30 GiB bring-up pending.** This is a companion lane for a single 24 GB GPU,
not a replacement for llama.cpp and not a full factory switch.

## What this is

A fork of [`robertkarl/UnbiasedStrata`](https://github.com/robertkarl/UnbiasedStrata) pinned at
`9f75192287c2abf88c77da3b4b6f54ccee01db83` (2026-11-22, MIT), used to run
**Qwen3.8-Flash-Next** (125B MoE + 51B n-gram + 4B MTP) from NVMe on a **24 GB RTX 4090 and
30 GiB RAM**, with the model's routed experts streamed from disk.

The upstream attribution chain is explicit: Niko1221/Strata → PolyStrata → UnbiasedStrata →
this fork. The MIT license is retained. Model weights are **not** redistributed; Qwen3.8-Flash-Next
is under the Qwen community license, and the quantized packs come from their publishers.

## Why a companion, not a switch

llama.cpp remains the production engine: 35 profiles covering text, vision, video, audio,
embeddings, rerank, tools and routing. Strata is a single-slot chat/completion engine with no
demonstrated parity for that surface. This fork exists to test one thing honestly: **how fast can
Qwen3.8-Flash-Next run on 24 GB VRAM + 30 GiB RAM with a Strata-tiered expert cache**, compared with
llama.cpp's disk-MoE result (22.33 tok/s decode / 33.90 tok/s prefill on the same host).

## Planned changes in this fork

- **30 GiB low-RAM mode**: derive a RAM cap from `/proc/meminfo`, select low-RAM/mmap-expert mode
  below 64 GiB, refuse to start above the cap, and log the decision.
- **OpenAI-compatible surface**: `/v1/models`, chat, streaming, tool calls, Bearer auth, `/health`.
- **Operations**: metrics (TTFT, tok/s, VRAM, RSS, cache hits, disk read, OOM), model-pack manifest
  with hashes, explicit port, no auto-start.
- **Security/update policy**: pinned dependencies/submodule, loopback bind, no telemetry, no
  auto-update, SBOM, `SECURITY.md`, reproducible build.
- **Docs/CI**: clean-clone build, tests, benchmark method, measured results.

## Build requirements

Linux x86-64, one NVIDIA GPU (Pascal or newer; `CUDA_ARCHS=89` for the 4090), CUDA 12.x (12.4
tested upstream), g++-13, CMake ≥ 3.24. Follow the upstream `Makefile` / `docs/`; this fork has not
yet been built or validated on the target host.

## Limits

- One slot; no constrained decoding; image encoder on CPU; SIGTERM exits 1.
- Benchmark scores from the public BBW board are self-reported, n=1, private-task results; treat
  them as claims, not peer-reviewed numbers.
- No production config, router change, or auto-start is implied by this fork.

## License

MIT, retained from upstream. See `LICENSE`.
