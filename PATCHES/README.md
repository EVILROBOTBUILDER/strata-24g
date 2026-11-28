# Patches

No source patch was required for the 2026-11-27 30 GiB bring-up. The fork builds unmodified
from `robertkarl/UnbiasedStrata` @ `9f75192287c2abf88c77da3b4b6f54ccee01db83` with the pinned
container:

```
docker run --rm -v "$PWD":/work -w /work nvidia/cuda:12.8.1-devel-ubuntu24.04 bash -lc '
  apt-get update -qq &&
  DEBIAN_FRONTEND=noninteractive apt-get install -y -qq build-essential cmake git python3 curl &&
  make configure BUILD_DIR=build-docker CUDA_ARCHS=89 JOBS=16 HOSTCXX=/usr/bin/g++-13 &&
  cmake --build build-docker -j16 --target strata unbiased-strata'
```

Toolchain: g++-13 13.3.0, CUDA 12.8.1, CMake 3.28.3. Host CUDA 13.5/g++16 are not used.

Binary hashes:

- `build-docker/bin/strata` `ca80152c3c625c06021805cb40eb8f75f83992b6f11b223e8bd66994b94b213d`
- `build-docker/bin/unbiased-strata` `03c9c4f6abbf9d6782b54f2854707dfa85e332ea4256a5f1111b5d8ea667e2ed`

Known upstream behaviour carried unchanged (see `BENCHMARKS.md`): SIGTERM exits 1; one slot;
no constrained decoding; image encoder on CPU; `--api-key` supported; `/v1/models` present.

Future patches for this fork are expected in these areas (not implemented yet):

- auto RAM cap / low-RAM mode selection on <64 GiB hosts;
- Prometheus metrics exporter;
- `/v1/models` context parity and model-pack manifest;
- optional systemd unit with explicit stop semantics.
