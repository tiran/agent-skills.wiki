A living tracker of where PyTorch ecosystem packages that ship compiled
extensions stand on two separate stability efforts:

- **Torch stable ABI** -- building the C++/CUDA extension against
  `torch::stable` / `STABLE_TORCH_LIBRARY` / the `aoti_torch_*` C shim with
  `TORCH_TARGET_VERSION` (introduced in PyTorch 2.9), so one wheel keeps
  working across Torch releases instead of being rebuilt per Torch version.
- **Python abi3** -- building the CPython extension against the Limited API
  (`Py_LIMITED_API`), so one wheel works across CPython versions. These are
  independent: a package can adopt either, both, or neither.

Marker legend (the first symbol in the **Torch stable ABI** and **Python abi3**
cells):

- ✅ adopted (`>=X` marks the version where it landed)
- 🟡 `partial` -- some compiled parts use the stable shims in a release, others do not
- 🚧 `WIP` -- migration in code (open or merged PR), not in a default/released build yet
- ❌ `no` -- still on the unstable libtorch C++ API
- ➖ `n/a` -- torch itself, or a framework-agnostic package that never links libtorch

> Last verified: 2026-10-02. Versions and migration status move quickly; treat
> this as a point-in-time snapshot and follow the linked PRs/issues for the
> current state. Run `torch-abi-audit <package>` to check an installed build
> directly.

## Overview

The package name links to its detail section below; the version links to PyPI
(plain text where the package is not published on PyPI). The **Python abi3**
cell shows the Limited-API floor in wheel notation (e.g. `cp39` = one
`cp39-abi3` wheel that loads on CPython 3.9+). The **Downstream** column shows
whether Red Hat ships the package in its RHOAI 3.6 build indexes (✅ when
present in the
[CUDA](https://packages.redhat.com/api/pypi/public-rhai/rhoai/3.6/cuda13.0-ubi9-test/simple/)
or
[ROCm](https://packages.redhat.com/api/pypi/public-rhai/rhoai/3.6/rocm7.14-ubi9-test/simple/)
index; checked 2026-10-02, where aiter ships as `amd-aiter`).

| Package | Torch stable ABI | Python abi3 | Downstream | Latest | Released |
|---------|------------------|-------------|------------|--------|----------|
| [aiter](#aiter) | ❌ no | ❌ no | ✅ | v0.1.24 | 2026-09-28 |
| [amd-quark](#amd-quark) | ✅ 0.12+ | ➖ n/a | ✅ | [0.13](https://pypi.org/project/amd-quark/) | 2026-09-28 |
| [apex](#apex) | ❌ no | ❌ no | ❌ | 26.09 | 2026-09-23 |
| [bitsandbytes](#bitsandbytes) | ➖ n/a | ➖ n/a | ✅ | [0.50.2](https://pypi.org/project/bitsandbytes/) | 2026-08-27 |
| [causal-conv1d](#causal-conv1d) | 🚧 WIP | ❌ no | ✅ | [1.7.0](https://pypi.org/project/causal-conv1d/) | 2026-08-20 |
| [DeepEP](#deepep) | ❌ no | ❌ no | ✅ | v1.2.1 | 2025-09-16 |
| [DeepGEMM](#deepgemm) | ❌ no | ❌ no | ✅ | v2.1.1.post3 | 2025-10-15 |
| [DeepSpeed](#deepspeed) | ❌ no | ❌ no | ✅ | [0.19.7](https://pypi.org/project/deepspeed/) | 2026-09-16 |
| [detectron2](#detectron2) | ❌ no | ❌ no | ✅ | 0.6 | 2021-11-15 ⚠️ |
| [fast-hadamard-transform](#fast-hadamard-transform) | ❌ no | ❌ no | ❌ | [1.1.0](https://pypi.org/project/fast-hadamard-transform/) | 2026-03-10 |
| [flash-attn](#flash-attn) | 🟡 partial | 🟡 cp310 | ✅ | [2.8.3.post1](https://pypi.org/project/flash-attn/) | 2026-06-11 |
| [FlashInfer](#flashinfer) | ➖ n/a | ➖ n/a | ✅ | [0.7.0.post1](https://pypi.org/project/flashinfer-python/) | 2026-09-29 |
| [FlashMLA](#flashmla) | ❌ no | ❌ no | ❌ | git only | 2026-09-30 |
| [kvcached](#kvcached) | 🚧 WIP | ❌ no | ✅ | [0.1.5](https://pypi.org/project/kvcached/) | 2026-04-07 |
| [mamba-ssm](#mamba-ssm) | 🚧 WIP | ❌ no | ✅ | [2.3.2.post1](https://pypi.org/project/mamba-ssm/) | 2026-05-09 |
| [NATTEN](#natten) | ❌ no | ❌ no | ❌ | [0.21.7](https://pypi.org/project/natten/) | 2026-07-26 |
| [pplx-kernels](#pplx-kernels) | ❌ no | ✅ cp39 | ✅ | 0.0.1 | 2025-11-07 |
| [pyg-lib](#pyg-lib) | ❌ no | ❌ no | ❌ | 0.9.0 | 2026-09-04 |
| [sgl-kernel](#sgl-kernel) | ❌ no | ❌ no | ❌ | [0.3.21](https://pypi.org/project/sgl-kernel/) | 2026-01-15 |
| [torch](#torch) | ➖ n/a | ❌ no | ✅ | [2.14.1](https://pypi.org/project/torch/) | 2026-09-30 |
| [torch-scatter](#torch-scatter) | ❌ no | ❌ no | ❌ | [2.1.2](https://pypi.org/project/torch-scatter/) | 2023-10-06 ⚠️ |
| [torch-sparse](#torch-sparse) | ❌ no | ❌ no | ❌ | [0.6.18](https://pypi.org/project/torch-sparse/) | 2023-10-06 ⚠️ |
| [torchao](#torchao) | 🟡 partial | ✅ cp310 | ✅ | [0.18.0](https://pypi.org/project/torchao/) | 2026-08-03 |
| [torchaudio](#torchaudio) | ✅ 2.10+ | ❌ no | ✅ | [2.11.0](https://pypi.org/project/torchaudio/) | 2026-03-23 |
| [torchcodec](#torchcodec) | ✅ 0.12+ | ❌ no | ✅ | [0.17.0](https://pypi.org/project/torchcodec/) | 2026-09-30 |
| [torchvision](#torchvision) | ✅ 0.29+ | ❌ no | ✅ | [0.29.1](https://pypi.org/project/torchvision/) | 2026-09-30 |
| [TransformerEngine](#transformerengine) | 🚧 WIP | ❌ no | ❌ | [2.19.0](https://pypi.org/project/transformer-engine/) | 2026-09-11 |
| [vLLM](#vllm) | 🟡 partial | ✅ cp38 | ✅ | [0.30.0](https://pypi.org/project/vllm/) | 2026-09-22 |
| [xformers](#xformers) | ✅ 0.0.34+ | ✅ cp39 | ✅ | [0.0.35](https://pypi.org/project/xformers/) | 2026-02-20 |
| [zentorch](#zentorch) | 🚧 WIP | ❌ no | ❌ | [2.14.0.0](https://pypi.org/project/zentorch/) | 2026-09-16 |

⚠️ marks a package whose latest release predates 2025 (likely unmaintained or
not tracking recent Torch releases).

## PyTorch itself

### torch

> Tensors and Dynamic neural networks in Python with strong GPU acceleration.

- **Torch stable ABI:** n/a -- torch *is* libtorch; it defines the stable ABI
  (`torch::stable`, `STABLE_TORCH_LIBRARY`, the `aoti_torch_*` shim, and the
  `TORCH_TARGET_VERSION` mechanism added in 2.9).
- **Python abi3:** no -- ships version-specific wheels (cp310..cp314 plus the
  cp314t free-threaded build).
- **Latest:** 2.14.1 (2026-09-30)
- **Bindings:** pybind11.
- **Links:**
    - PyPI: https://pypi.org/project/torch/
    - repo: https://github.com/pytorch/pytorch
    - stable ABI plans (2026): https://dev-discuss.pytorch.org/t/libtorch-abi-stable-plans-2026/3380
    - stable ABI docs: https://docs.pytorch.org/docs/stable/notes/libtorch_stable_abi.html

torch is the provider of the stable ABI the rest of this page tracks, so
"uses the stable ABI" does not apply to it.

## On the stable ABI

A fully stable-ABI release (verified with this tool).

### amd-quark

> A cross-platform toolkit for quantizing PyTorch and ONNX deep-learning models
> for deployment across hardware backends.

- **Torch stable ABI:** yes >= 0.12
- **Python abi3:** n/a -- the PyPI wheel is pure-Python (`py3-none-any`);
  compiled Torch ops are JIT-built at runtime, so no CPython-ABI wheel ships.
- **Latest:** 0.13 (2026-09-28) (0.12 was published as `0.12.post1` / `0.12rc*`)
- **Bindings:** `STABLE_TORCH_LIBRARY` + `torch::stable` for the hw-emulation
  and ONNX custom ops, with a legacy pybind11 path kept as a JIT fallback for
  Torch < 2.10.
- **Links:**
    - PyPI: https://pypi.org/project/amd-quark/
    - repo: https://github.com/amd/Quark

The compiled ops migrated to the stable ABI in the 0.12 cycle
(`stable_ops.h`, `stable_ops_bindings.cpp`), keeping pybind11 only as a
fallback. The public repo is a squashed-sync mirror, so there are no browsable
per-change PRs.

### torchaudio

> An audio package for PyTorch.

- **Torch stable ABI:** yes >= 2.10.0
- **Python abi3:** no (per-Python wheels cp310..cp314 plus cp313t/cp314t)
- **Latest:** 2.11.0 (2026-03-23)
- **Bindings:** PyTorch dispatcher via `STABLE_TORCH_LIBRARY` / `torch/csrc/stable`
  (a legacy pybind11 reference survives only in a comment).
- **Links:**
    - PyPI: https://pypi.org/project/torchaudio/
    - repo: https://github.com/pytorch/audio
    - migration issue [#3902](https://github.com/pytorch/audio/issues/3902) (TorchAudio stable-ABI migration)

v2.10.0 finalized the migration tracked in #3902, porting the C++/CUDA
extensions (lfilter, RNNTLoss, CUCTC, forced_align, overdrive) to the stable
ABI. 2.11 is built against it and supports Torch 2.11+.

### torchcodec

> A PyTorch-native library for decoding/encoding video, audio, and images on
> CPU and CUDA.

- **Torch stable ABI:** yes >= 0.12.0
- **Python abi3:** no (per-Python wheels cp310..cp314 plus cp314t)
- **Latest:** 0.17.0 (2026-09-30)
- **Bindings:** PyTorch custom ops linked against the stable ABI, plus pybind11
  for the Python glue (`libtorchcodec_pybind_ops`).
- **Links:**
    - PyPI: https://pypi.org/project/torchcodec/
    - repo: https://github.com/meta-pytorch/torchcodec

The 0.12.0 release completed the stable-ABI migration ("ABI stable from Torch
2.11"); 0.13 through 0.17 remain compatible with Torch >= 2.11. It still uses
pybind11 for Python bindings, so wheels stay per-Python (no abi3).

### torchvision

> Image and video datasets and models for Torch deep learning.

- **Torch stable ABI:** yes >= 0.29.0
- **Python abi3:** no (per-Python wheels cp310..cp314 plus cp314t)
- **Latest:** 0.29.1 (2026-09-30)
- **Bindings:** PyTorch dispatcher via `STABLE_TORCH_LIBRARY` / `torch/csrc/stable`
  (no `PYBIND11_MODULE` in the ops layer).
- **Links:**
    - PyPI: https://pypi.org/project/torchvision/
    - repo: https://github.com/pytorch/vision
    - stable-ABI porting PRs:
        - [#9524](https://github.com/pytorch/vision/pull/9524) Stand up dual stable-ABI build harness and port nms as the first op
        - [#9597](https://github.com/pytorch/vision/pull/9597) Port ps_roi_pool (CPU) to stable ABI
        - [#9598](https://github.com/pytorch/vision/pull/9598) Port ps_roi_align (CPU) to stable ABI

v0.29.0 is "ABI stable w.r.t. Torch 2.14" and forward-compatible with later
Torch versions. The ops register with `STABLE_TORCH_LIBRARY`, but wheels are
still per-Python, so Python abi3 is not used.

### xformers

> A collection of composable Transformer building blocks (optimized attention
> and related CUDA/C++ kernels).

- **Torch stable ABI:** yes >= 0.0.34
- **Python abi3:** yes -- 0.0.34 shipped `cp39-abi3` wheels; 0.0.35 widened to
  `py39-none` (the kernels are a Torch library, not a CPython extension module).
- **Latest:** 0.0.35 (2026-02-20)
- **Bindings:** `STABLE_TORCH_LIBRARY_FRAGMENT` + `torch::stable`, with
  `TORCH_TARGET_VERSION` set to Torch 2.10; no pybind11.
- **Links:**
    - PyPI: https://pypi.org/project/xformers/
    - repo: https://github.com/facebookresearch/xformers
    - stable-ABI tracking:
        - [#1333](https://github.com/facebookresearch/xformers/issues/1333) Tracker for migrating to Torch stable ABI
        - [#1353](https://github.com/facebookresearch/xformers/issues/1353) libtorch ABI stable for xformers

Driven by vLLM needing xformers to stop rebuilding per Torch release, the
CUDA/C++ kernels were migrated to the stable ABI and first shipped in 0.0.34
(2026-01-23).

## Migration in progress

Actively adopting the stable shims in code; partial, gated, or not yet in a
default/released build.

### causal-conv1d

> Causal depthwise conv1d in CUDA, with a PyTorch interface.

- **Torch stable ABI:** WIP
- **Python abi3:** no (main builds per-Python extensions; PyPI ships sdist)
- **Latest:** 1.7.0 (2026-08-20)
- **Bindings:** pybind11 on main (`PYBIND11_MODULE`); PR #123 rewrites the
  binding onto `torch::stable` and builds against `Py_LIMITED_API`.
- **Links:**
    - PyPI: https://pypi.org/project/causal-conv1d/
    - repo: https://github.com/Dao-AILab/causal-conv1d
    - stable-ABI PRs:
        - [#123](https://github.com/Dao-AILab/causal-conv1d/pull/123) Port CUDA extension to the libtorch and Python stable ABIs
        - [#102](https://github.com/Dao-AILab/causal-conv1d/pull/102) Port to Python and libtorch stable ABI

Both PRs are open as of 2026-10-01; the shipped build is still pybind11 against
unstable libtorch.

### flash-attn

> Fast and memory-efficient exact attention (FlashAttention) CUDA/ROCm
> extension for PyTorch.

- **Torch stable ABI:** partial (FA-3 / Hopper path only)
- **Python abi3:** partial -- the Hopper stable build is `cp310-abi3`; the main
  FA2 extension is per-Python. (PyPI ships sdist only.)
- **Latest:** 2.8.3.post1 (2026-06-11)
- **Bindings:** mixed -- FA2 (`flash_api.cpp`) is pybind11 against unstable
  libtorch; FA-3/Hopper (`flash_api_stable.cpp`) uses `torch::stable` /
  `STABLE_TORCH_LIBRARY` with `TORCH_TARGET_VERSION` = Torch 2.9.
- **Links:**
    - PyPI: https://pypi.org/project/flash-attn/
    - repo: https://github.com/Dao-AILab/flash-attention
    - stable-ABI PRs:
        - [#2688](https://github.com/Dao-AILab/flash-attention/pull/2688) Make dropout-disabled FA2 libtorch ABI stable
        - [#2691](https://github.com/Dao-AILab/flash-attention/pull/2691) Make dropout-disabled FA2 ABI stable with libtorch + cpython
        - [#1685](https://github.com/Dao-AILab/flash-attention/pull/1685) libtorch agnostic FA3 north star proposal

The Hopper/FA-3 build already compiles against the stable ABI and emits an abi3
wheel; open PRs #2688/#2691 extend it to a dropout-disabled FA2 path.

### kvcached

> A KV cache management system supporting on-demand KV cache allocation for
> LLMs with GPU virtual memory.

- **Torch stable ABI:** WIP (merged to main, not yet released)
- **Python abi3:** no (sdist-only; the `kvcached._C` extension still embeds
  per-Python pybind11 classes)
- **Latest:** 0.1.5 (2026-04-07) -- predates the migration merge.
- **Bindings:** mixed -- tensor ops on `STABLE_TORCH_LIBRARY` / `torch::stable`;
  `PageAllocator` / `InternalPage` kept on pybind11.
- **Links:**
    - PyPI: https://pypi.org/project/kvcached/
    - repo: https://github.com/ovg-project/kvcached
    - stable-ABI PR:
        - [#497](https://github.com/ovg-project/kvcached/pull/497) Port csrc tensor path to PyTorch stable ABI

PR #497 is merged (2026-09-18) and adds a `test_stable_abi.py` that nm-scans
the built `.so` for unstable symbols, but the only PyPI release (0.1.5) is
older than the merge, so no release ships it yet.

### mamba-ssm

> Mamba state-space model -- selective-scan CUDA extension for PyTorch.

- **Torch stable ABI:** WIP
- **Python abi3:** no (per-Python pybind11; PyPI ships sdist)
- **Latest:** 2.3.2.post1 (2026-05-09)
- **Bindings:** pybind11 on main (`PYBIND11_MODULE`); PR #1042 rewrites
  selective-scan to `STABLE_TORCH_LIBRARY` + `torch::stable::Tensor`.
- **Links:**
    - PyPI: https://pypi.org/project/mamba-ssm/
    - repo: https://github.com/state-spaces/mamba
    - stable-ABI work:
        - [#1042](https://github.com/state-spaces/mamba/pull/1042) Migrate selective scan to the PyTorch stable ABI
        - [#813](https://github.com/state-spaces/mamba/issues/813) Make mamba libtorch ABI stable

PR #1042 (open as of 2026-10-01) ports the extension off pybind11/libtorch onto
the stable ABI and would close tracking issue #813.

### torchao

> Package for applying ao (architecture optimization) techniques to GPU models.

- **Torch stable ABI:** partial -- first stable modules landed in
  0.16.0; select CUDA / MXFP8 / CUTLASS kernels use `STABLE_TORCH_LIBRARY`, but
  the bulk of ops (incl. CPU kernels) are still on `TORCH_LIBRARY`.
- **Python abi3:** yes (3.10+) -- `torchao._C` is built with `Py_LIMITED_API`;
  the PyPI wheel is `cp310-abi3` (limited API is disabled only on free-threaded
  builds).
- **Latest:** 0.18.0 (2026-08-03)
- **Bindings:** mixed -- `TORCH_LIBRARY` / `TORCH_LIBRARY_IMPL` for most ops;
  `STABLE_TORCH_LIBRARY` + `torch::stable` for newer CUDA kernels.
- **Links:**
    - PyPI: https://pypi.org/project/torchao/
    - repo: https://github.com/pytorch/ao
    - stable-ABI PRs:
        - [#1277](https://github.com/pytorch/ao/pull/1277) [2/2] Switch ao to use py_limited_api
        - [#3610](https://github.com/pytorch/ao/pull/3610) Make MXFP8 cuda kernels ABI stable
        - [#3725](https://github.com/pytorch/ao/pull/3725) Make rowwise_scaled_linear_sparse_cutlass ABI stable
        - [#3727](https://github.com/pytorch/ao/pull/3727) Make to_sparse_semi_structured_cutlass_sm9x ABI stable

torchao is an unusual case: it already ships a Python-abi3 wheel, and is
incrementally moving individual CUDA kernels onto the Torch stable ABI while
the CPU / `TORCH_LIBRARY` ops remain version-locked.

### TransformerEngine

> A library for accelerating Transformer models on NVIDIA GPUs, including FP8
> and FP4 precision.

- **Torch stable ABI:** WIP (gated behind `NVTE_TORCH_STABLE_ABI`, not
  default; full migration targeted for TE 3.0)
- **Python abi3:** no
- **Latest:** 2.19.0 (2026-09-11)
- **Bindings:** pybind11 + CMake, linked against libtorch.
- **Links:**
    - PyPI: https://pypi.org/project/transformer-engine/
    - repo: https://github.com/NVIDIA/TransformerEngine
    - stable-ABI PRs:
        - [#3335](https://github.com/NVIDIA/TransformerEngine/pull/3335) torch_compat.h compatibility layer (draft)
        - [#2830](https://github.com/NVIDIA/TransformerEngine/pull/2830) port softmax ops

Draft PR #3335 adds a `torch_compat.h` dual-mode layer mapping to
`torch::stable` when `NVTE_TORCH_STABLE_ABI=1` (needs Torch >= 2.14), and PR
#2830 ports softmax ops. Stable mode is not the default and full migration is
gated on a minimum-Torch bump for TE 3.0.

### vLLM

> A high-throughput and memory-efficient inference and serving engine for LLMs.

- **Torch stable ABI:** partial (parallel `_C_stable_libtorch` +
  `_moe_C_stable_libtorch` extensions alongside the legacy `_C`)
- **Python abi3:** yes (3.8+) -- 0.30.0 ships `cp38-abi3` wheels.
- **Latest:** 0.30.0 (2026-09-22)
- **Bindings:** mixed -- new CUDA ops via `STABLE_TORCH_LIBRARY` in
  `_C_stable_libtorch` (`TORCH_TARGET_VERSION` = Torch 2.11); the legacy
  `TORCH_LIBRARY` `_C` extension is now ROCm-only.
- **Links:**
    - PyPI: https://pypi.org/project/vllm/
    - repo: https://github.com/vllm-project/vllm
    - stable-ABI tracking:
        - [#26946](https://github.com/vllm-project/vllm/issues/26946) [RFC] Enable libtorch-ABI-stable vLLM cuda wheels
        - [#48962](https://github.com/vllm-project/vllm/pull/48962) [Build] Migrate vendored DeepGEMM from pybind to TORCH_LIBRARY (abi3)
        - [#38420](https://github.com/vllm-project/vllm/issues/38420) [Bug] _C_stable_libtorch fails to build (const& violates trivially_copyable)

CUDA ops have moved to `_C_stable_libtorch`; ROCm support and edge cases are
still landing, tracked by the open RFC #26946. The Python side (abi3) is
already done.

### zentorch

> A PyTorch extension for AMD EPYC CPUs (the ZenDNN plugin).

- **Torch stable ABI:** WIP -- an opt-in `libzentorch_stable.so`
  (`ZENTORCH_STABLE_ABI_LIB_BUILD` / `--stable`); a per-op migration with some
  ops (CausalAttentionMask, GDN_ops, Sdpa_ref) not yet portable.
- **Python abi3:** no (per-Python wheels cp310..cp314)
- **Latest:** 2.14.0.0 (2026-09-16)
- **Bindings:** mixed -- `TORCH_LIBRARY` + pybind11 in the default build; an
  opt-in `STABLE_TORCH_LIBRARY` / `torch::stable` path plus an `aoti_torch`
  AOTI shim.
- **Links:**
    - PyPI: https://pypi.org/project/zentorch/
    - repo: https://github.com/amd/ZenDNN-pytorch-plugin

The default released build is not stable yet, but main has concrete
artifacts: `cmake/modules/StableAbiLibs.cmake` builds a portable
`libzentorch_stable.so`, and `scripts/check-torch-abi.py` uses this tool
(`torch_abi_audit`) to audit the result. The public repo is a squashed-sync
mirror, so internal PR numbers are not browsable.

## Not started

Still built against the unstable libtorch C++ API; each wheel is locked to a
Torch (and usually Python) version. A request or prerequisite refactor is noted
where one exists.

### aiter

> AI Tensor Engine for ROCm -- high-performance AMD/ROCm kernels for LLM
> inference and training.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** v0.1.24 (2026-09-28); source install (the PyPI name `aiter` is
  an unrelated project).
- **Bindings:** pybind11 (`csrc/pybind/*_pybind.cu`, HIP extension build).
- **Links:**
    - repo: https://github.com/ROCm/aiter

HIP/ROCm kernels using the regular libtorch C++ API and pybind11; no migration
issue found.

### apex

> A PyTorch extension with tools for easy mixed precision and distributed
> training.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 26.09 (2026-09-23); source install (the PyPI `apex` is an
  unrelated web toolkit).
- **Bindings:** pybind11 via Torch `CppExtension`/`CUDAExtension`.
- **Links:**
    - repo: https://github.com/NVIDIA/apex
    - tracking issue:
        - [#1946](https://github.com/NVIDIA/apex/issues/1946) Migrate to LibTorch Stable ABI

Many CUDAExtension/CppExtension modules link the full libtorch C++ API with
pybind11. The only stable-ABI activity is open tracking issue #1946 (opened
2025-11-07, no progress yet).

### DeepEP

> An efficient expert-parallel communication library.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** v1.2.1 (2025-09-16); source install.
- **Bindings:** pybind11 (`pybind11_add_module`, links `torch_python` +
  `TORCH_LIBRARIES`).
- **Links:**
    - repo: https://github.com/deepseek-ai/DeepEP

A conventional pybind11 Torch C++/CUDA extension against unstable libtorch; no
stable-ABI work found.

### DeepGEMM

> Clean and efficient BLAS (GEMM) kernel library on GPU.

- **Torch stable ABI:** no (a pybind11 -> `TORCH_LIBRARY` refactor is open as a
  prerequisite, but no stable shims are used yet)
- **Python abi3:** no
- **Latest:** v2.1.1.post3 (2025-10-15); wheels via GitHub Releases, not PyPI.
- **Bindings:** pybind11 (`PYBIND11_MODULE`, built with Torch `CUDAExtension`).
- **Links:**
    - repo: https://github.com/deepseek-ai/DeepGEMM
    - prerequisite work:
        - [#333](https://github.com/deepseek-ai/DeepGEMM/issues/333) Make binary artifacts portable on torch and Python versions
        - [#393](https://github.com/deepseek-ai/DeepGEMM/pull/393) Migrate pybind11 to TORCH_LIBRARY

Portability is requested in issue #333 and open PR #393 moves bindings from
pybind11 to `TORCH_LIBRARY` -- a step toward portability, but not yet stable-ABI
adoption.

### DeepSpeed

> A deep learning optimization library for distributed training and inference.

- **Torch stable ABI:** no
- **Python abi3:** no (PyPI ships an sdist; ops compile per environment)
- **Latest:** 0.19.7 (2026-09-16)
- **Bindings:** pybind11 via Torch `cpp_extension`; ops JIT/install-time
  compiled by `op_builder`, which asserts build-time Torch == runtime Torch.
- **Links:**
    - PyPI: https://pypi.org/project/deepspeed/
    - repo: https://github.com/deepspeedai/DeepSpeed

Links the unstable libtorch C++ API and is version-locked to Torch; no
stable-ABI work found.

### detectron2

> A platform for object detection, segmentation, and other visual recognition
> tasks.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 0.6 (2021-11-15); source install.
- **Bindings:** pybind11 via Torch `CppExtension`/`CUDAExtension`.
- **Links:**
    - repo: https://github.com/facebookresearch/detectron2

The extension (`vision.cpp`) uses `PYBIND11_MODULE` against unstable libtorch.
The last tagged release predates the stable ABI entirely.

### fast-hadamard-transform

> Fast Hadamard Transform in CUDA, with a PyTorch interface.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 1.1.0 (2026-03-10)
- **Bindings:** pybind11 (`PYBIND11_MODULE`, Torch `CUDAExtension`).
- **Links:**
    - PyPI: https://pypi.org/project/fast-hadamard-transform/
    - repo: https://github.com/Dao-AILab/fast-hadamard-transform

A CUDA extension against the standard libtorch C++ API; no stable-ABI markers
in code or issues.

### FlashMLA

> Efficient Multi-head Latent Attention (MLA) kernels.

- **Torch stable ABI:** no (requested, no migration code yet)
- **Python abi3:** no
- **Latest:** no tagged release; latest default-branch commit 2026-09-30;
  source install.
- **Bindings:** pybind11 (`PYBIND11_MODULE` with sub-registrars).
- **Links:**
    - repo: https://github.com/deepseek-ai/FlashMLA
    - request:
        - [#180](https://github.com/deepseek-ai/FlashMLA/issues/180) Make FlashMLA a libtorch and cpython stable extension

Open issue #180 asks for both a libtorch-stable and a CPython-stable extension,
but the code today is still pybind11 against unstable libtorch.

### NATTEN

> Neighborhood Attention extension.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 0.21.7 (2026-07-26)
- **Bindings:** pybind11 (`PYBIND11_MODULE`, CMake build, needs Torch >= 2.5).
- **Links:**
    - PyPI: https://pypi.org/project/natten/
    - repo: https://github.com/SHI-Labs/NATTEN

Links the regular libtorch C++ API; setup.py bakes the Torch version into the
wheel version string (`+torch<ver>`), i.e. one wheel per Torch build.

### pplx-kernels

> Perplexity GPU kernels.

- **Torch stable ABI:** no (still links unstable libtorch via `TORCH_LIBRARY`
  and internal c10d headers)
- **Python abi3:** yes (3.9+) -- builds a Limited-API wheel
  (`Py_LIMITED_API=0x03090000`)
- **Latest:** 0.0.1 (latest commit 2025-11-07); source install.
- **Bindings:** Torch op registration (`TORCH_LIBRARY`), no pybind11/nanobind.
- **Links:**
    - repo: https://github.com/perplexityai/pplx-kernels

An interesting inverse: it already ships a CPython abi3 wheel (ops via
`TORCH_LIBRARY` instead of pybind11), but still links the unstable libtorch C++
ABI -- Python-abi3 yet not on the Torch stable ABI.

### pyg-lib

> Low-level graph neural network operators for PyG.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 0.9.0 (2026-09-04); distributed via PyG's wheel index
  (data.pyg.org), not PyPI.
- **Bindings:** pybind11 via Torch `cpp_extension`; ops via
  `TORCH_LIBRARY_FRAGMENT`.
- **Links:**
    - repo: https://github.com/pyg-team/pyg-lib

CMake hardcodes per-version header workarounds (Torch 2.10/2.11/2.12), i.e. the
unstable C++ API; no stable-ABI work found.

### sgl-kernel

> Kernel library for SGLang.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 0.3.21 (2026-01-15)
- **Bindings:** Torch op registration (`TORCH_LIBRARY_FRAGMENT`); CMake links
  `TORCH_LIBRARIES`, `c10`, `torch_python` (not pybind11).
- **Links:**
    - PyPI: https://pypi.org/project/sgl-kernel/
    - repo: https://github.com/sgl-project/sglang

Uses the unstable `TORCH_LIBRARY_FRAGMENT` and links the full libtorch plus
`torch_python`. (The kernel moved from `sgl-kernel/` into
`python/sglang/kernels/aot/` in the monorepo, PR #32648.)

### torch-scatter

> PyTorch extension library of optimized scatter operations.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 2.1.2 (2023-10-06)
- **Bindings:** pybind11 via Torch `cpp_extension`; ops via
  `torch::RegisterOperators`.
- **Links:**
    - PyPI: https://pypi.org/project/torch-scatter/
    - repo: https://github.com/rusty1s/pytorch_scatter

Built against the unstable libtorch C++ API (`<torch/torch.h>`); PyG ships
version-matched wheels per Torch release via its custom index.

### torch-sparse

> PyTorch extension library of optimized autograd sparse matrix operations.

- **Torch stable ABI:** no
- **Python abi3:** no
- **Latest:** 0.6.18 (2023-10-06)
- **Bindings:** pybind11 via Torch `cpp_extension`; dispatcher op registration.
- **Links:**
    - PyPI: https://pypi.org/project/torch-sparse/
    - repo: https://github.com/rusty1s/pytorch_sparse

Same build model as torch-scatter -- unstable libtorch C++ API, rebuilt per
Torch version.

## Framework-agnostic (no libtorch)

These do not link libtorch at all; they exchange tensor data with PyTorch
through pointers / DLPack / FFI, so Torch upgrades do not break them. The Torch
stable ABI is not applicable.

### FlashInfer

> Kernel library for LLM serving.

- **Torch stable ABI:** n/a -- interops via TVM FFI + DLPack (zero-copy),
  no libtorch linkage.
- **Python abi3:** n/a -- ships a single `py3-none-any` wheel; kernels are
  JIT/AOT-compiled and loaded through the TVM FFI runtime, so there is no
  per-Python CPython extension.
- **Latest:** 0.7.0.post1 (2026-09-29)
- **Bindings:** TVM FFI (`apache-tvm-ffi`, `TVM_FFI_DLL_EXPORT_TYPED_FUNC`).
- **Links:**
    - PyPI: https://pypi.org/project/flashinfer-python/
    - repo: https://github.com/flashinfer-ai/flashinfer

### bitsandbytes

> k-bit optimizers and matrix multiplication routines (k-bit quantization for
> PyTorch).

- **Torch stable ABI:** n/a -- a plain C library called from Python via
  `ctypes`, operating on tensor data pointers; no libtorch linkage.
- **Python abi3:** n/a -- wheels are `py3-none-<platform>`; there is no CPython
  extension module, so it is Python-version independent.
- **Latest:** 0.50.2 (2026-08-27)
- **Bindings:** ctypes (`ct.CDLL` over an `extern "C"` API).
- **Links:**
    - PyPI: https://pypi.org/project/bitsandbytes/
    - repo: https://github.com/bitsandbytes-foundation/bitsandbytes
