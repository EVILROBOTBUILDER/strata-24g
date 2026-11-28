# Benchmarks — Qwen3.8-Flash-Next on 24 GB VRAM + 30 GiB RAM

Measured 2026-11-27 on dam, read-only to the production llama.cpp factory. This is a companion
bring-up, not a production switch. All numbers are from real runs; no vendor numbers are copied.

## Host / build

- GPU: NVIDIA RTX 4090 24,564 MiB, driver 620.73.04, compute 8.9.
- CPU: Intel i7-12700K (12C/20T, AVX2; **no AVX-512** → AVX2 expert kernels).
- RAM: **30 GiB** (2×16 GiB DDR5-5200; 2 slots free). NVMe: 3.7 TB, 2.1 TB free.
- OS: CachyOS Linux x86-64.
- Engine: this fork, branch `dam-companion`, base `robertkarl/UnbiasedStrata` @
  `9f75192287c2abf88c77da3b4b6f54ccee01db83` (MIT).
- Build: Docker `nvidia/cuda:12.8.1-devel-ubuntu24.04`, **g++-13 13.3.0**, **CUDA 12.8.1**,
  **CMake 3.28.3**, `CUDA_ARCHS=89`, `make configure` + `cmake --build ... --target strata
  unbiased-strata`; binaries:
  - `build-docker/bin/strata` `ca80152c3c625c06021805cb40eb8f75f83992b6f11b223e8bd66994b94b213d`
  - `build-docker/bin/unbiased-strata` `03c9c4f6abbf9d6782b54f2854707dfa85e332ea4256a5f1111b5d8ea667e2ed`
- `make test` (fake engine + HTTP e2e): **all checks passed**, rc 0. Includes `/health`,
  `/v1/models`, chat, streaming, cancel, oversize prompt 400, image-without-mmproj 500,
  literals, tokenize/detokenize, SIGTERM clean.

## Model

- `ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF`, `Q2_0` (66.4 GB, 2 shards), SHA-256:
  - shard 1 `69820c02ec7d0b45ef2ebb19d6620299db749fe2aded7f39f93c6b88b199b720`
  - shard 2 `316b46f3a2dbd68c900f43136ab9449f9dcc3725dfd8c794847c204bc161e113`
- Pack made with `tools/iq_pack.py` (1.4 GiB dense arena, 1079 tensors, 303 native).
- MTP: `robertkarl/UnbiasedStrataPacks/mtp/qwen3.8-flash-next-q2_0` (dense 116 MB, experts 708 MB,
  draft vocab 425 KB).
- Expert profile: `data/expert-profile.bin` copied into the pack.
- **Not** the Unsloth UD-IQ1_S GGUF; that is not a documented Strata pack.

## Server command (all runs)

```
unbiased-strata --engine build-docker/bin/strata \
  -m .../Q2_0/Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf \
  --host 127.0.0.1 --port 11620 --alias qfn-strata --api-key <key> --sse-ping-interval 10 \
  -- --pack .../pack --native .../00001.gguf --ple-gguf .../00002.gguf \
     --expert-profile .../pack/expert-profile.bin --expert-cache auto --prefill 512 \
     --spec 4 --spec-min-p 0.5 --mtp .../mtp --max-context <ctx> --kv int8 \
     --ple-io direct --pool-workers 8 [--mmap-experts | --resident-experts]
```

`--ple-io direct` is required on 30 GiB: `--ple-io ram` would lock the 28.8 GB n-gram table in RAM.

## Results

| Mode | Max ctx | Load | Decode (85 tok, thinking off) | Prefill (26 tok) | VRAM | RSS peak | Swap |
|---|---:|---:|---:|---:|---:|---:|---:|
| `--mmap-experts` | 1024 | 12.1 s | **67.4 tok/s** (85 tok/1.26 s) | 140.7 tok/s (38 tok/0.27 s) | 23.8 GB | 16.7 GB current / 21.5 GB peak | 1.65 GB |
| `--mmap-experts` | 8192 | 18.4 s | 18.5 tok/s (85/4.59 s) | 25.4 tok/s | 23.7 GB | — | — |
| `--mmap-experts` | 32768 | 23.2 s | 18.1 tok/s (85/4.69 s) | 22.8 tok/s (38/1.66 s) | 23.7 GB | 16.9 GB peak | 0.36 GB |
| `--resident-experts` | 8192 | 38.6 s | **127.7 tok/s** (85/0.67 s) | 160 tok/s | 23.7 GB | 21.4 GB peak | 0.75 GB |
| `--resident-experts` | 32768 | 38.9 s | **124.0 tok/s** (85/0.69 s) | 160 tok/s | 23.7 GB | 21.9 GB peak | 0.76 GB |
| `--resident-experts` | 131072 | 40.5 s | **108.4 tok/s** (85/0.78 s) | 6,018-token prompt: 1,244 tok/s (4.84 s) | 23.7 GB | 21.6 GB peak | 0.75–1.33 GB |

At 128K resident: 15.88 GiB of experts in RAM, 15.2% served by GPU-over-PCIe, **0 blob reads from
the file** after fill; 128K context loads and answers on 30 GiB. Peak host used 28 GiB, 2.4 GiB
available at rest; no OOM kill.

### Thinking on vs off

- Thinking off (`chat_template_kwargs {"enable_thinking": false}`): 85-token Python
  `ListNode`/`reverse_list` answer correct, 67.4 tok/s at 1K mmap / 108.4 at 128K resident.
- Thinking on (default): 256-token cap spent most tokens in `reasoning_content`; short 21-token
  `QFNOK` still returned. Use `max_tokens >= 512` for thinking-on probes.

### Tool call

OpenAI tool `get_weather({"city":"Austin, Texas"})` returned a real `tool_calls` payload,
`finish_reason=tool_calls`, 48 completion tokens, 5.5 s at 1K. Works.

### OpenAI surface

- `/health` 200: `{"status":"ok","busy":false,"service":"strata","loaded":true,"model":"qfn-strata","max_context":…}`.
- `/v1/models` 200 with Bearer; **401 without**.
- `/v1/chat/completions` streaming, usage, tools verified by `make test` and live calls.

## Compare — llama.cpp QFN on the same host

| Engine | Quant | Ctx | Decode | Prefill | VRAM | RSS |
|---|---|---:|---:|---:|---:|---:|
| llama.cpp `qfn-disk-moe-work` @17979a712 | UD-IQ1_S 66.4 GB | 1K | 22.33 tok/s | 33.90 tok/s | 16.6 GB | 1.62 GB |
| llama.cpp same | same | 8K | 15.58 tok/s | 27.22 tok/s | 12.8 GB | 1.47 GB |
| **this fork, Q2_0, resident** | 66.4 GB | 128K | **108.4 tok/s** | 1,244 tok/s @6K | 23.7 GB | 21.6 GB peak |

At equal 1K, Strata Q2_0 is **3.0×** llama.cpp decode; at 8K, **8.2×**; at 128K, llama.cpp was
not measured. Quality is **not** equal: Q2_0 is ISTA's 2.40 bpw, 89.07 task average; the llama.cpp
spike used UD-IQ1_S. Bob's Q2_0 32 GiB arm scores 0.8723/46.7 on BBW; Bob's 0.9339 arm uses
IQ3_XXS and 84 GiB.

## Caveats

- 30 GiB is at the edge: 128K resident leaves 2.4 GiB available; 192K was not attempted.
- Q2_0 is the low-quality end (89.07 task avg); IQ3_XXS (0.9339 class) needs more RAM.
- The BBW score is not measured here; no 86-task claim.
- Build is Docker CUDA 12.8 because the host has CUDA 13.5 and no g++-13; the container is the
  pinned toolchain.
