# Dual Intel Arc A770 16 GB on Linux: Gemma 4 26B tensor parallelism with Vulkan and SYCL

**Tested November 29, 2026 (KST) | HP Z440 | Ubuntu 26.04.1 LTS | 2 × A770 16 GB**

Search terms: **Intel Arc A770 llama.cpp tensor parallel**, **dual Arc Vulkan AllReduce**, **Gemma 4 26B A4B QAT Q4_0**, **SYCL graph multi GPU**, **i915 Alchemist**.

> **Confirmed:** the newer llama.cpp Vulkan build ran tensor parallel inference on both A770s at 28.01 / 27.99 tok/s; the best single synchronization setting measured 28.72 tok/s. A separate experimental SYCL patch improved the matched graph-off baseline from approximately 8.3 to 14 tok/s. Neither tensor-parallel implementation beat the newer single Vulkan GPU (36.90 tok/s) on this workload. These are local case-study measurements, not a universal performance guarantee.

[한국어 요약](#한국어-요약) · [Tested system](#tested-system) · [Results](#verified-results) · [Reproduction](#linux-reproduction) · [Limits](#failure-modes-and-limitations)

## Tested system

| Item | Observed configuration |
| --- | --- |
| Workstation | HP Z440 |
| CPU | Xeon E5-2673 v4, 20 cores / 40 threads |
| RAM | 107 GiB OS-visible |
| GPUs | 2 × Intel Arc A770 16 GB, PCI IDs 8086:56a0 |
| OS / kernel | Ubuntu 26.04.1 LTS / 6.18.56-061856-generic |
| Kernel driver | i915 for both GPUs (not xe in this run) |
| Vulkan | Mesa 26.0.8-1ubuntu0.3, Intel Mesa driver |
| SYCL | oneAPI DPC++ 2026.2.0, Intel Level Zero GPU package 1.3.29735.27 |
| Model | Gemma 4 26B A4B IT QAT Q4_0 GGUF, 14,439,363,584 bytes; 30 layers, 128 experts, 8 active |
| Older Vulkan source | ggml-org/llama.cpp commit 4ceb1719101f32637b841206c172f3f058ffc182 |
| Newer source (SYCL and Vulkan) | ggml-org/llama.cpp commit 149f5641b931aaf33697d70f9abc90c3e5300247 |

## Background and references

- [llama.cpp upstream](https://github.com/ggml-org/llama.cpp) — model inference, backend split logic and Vulkan AllReduce. Credit for upstream implementation belongs to its maintainers.
- [Older meta-backend multi-buffer issue](https://github.com/ggml-org/llama.cpp/issues/22197) — relevant to the original abort.
- [Exact newer source commit](https://github.com/ggml-org/llama.cpp/commit/149f5641b931aaf33697d70f9abc90c3e5300247).
- [Experimental SYCL patch](patches/llama-cpp-149f564-a770-sycl-tensor-graph.patch) — changes only ggml-sycl.cpp, retained as an experimental patch against the exact commit above.

## What failed initially?

The older Vulkan build aborted in ggml-backend-meta.cpp with **multi buffers are not supported by the meta backend**. Vulkan normally groups weight allocations into multiple buffers (default suballocation size 1 GiB). On this driver, Vulkan reports a 4 GiB maximum buffer size, so simply making one enormous allocation is not a robust workaround.

The newer source has a tensor-aware static meta allocator (alloc_buffer_n) and concrete sub-buffer inheritance for views. It also has a Vulkan-specific communication implementation in ggml-vulkan-comm.cpp. Reusing that newer Vulkan build solved the load-time problem; no BIOS, driver, or operating-system changes were made.

## Verified results

All speeds below are measured generation/decode rates, not total wall time including model loading. The newer Vulkan tests used the same model, context 4096, 24 input tokens, 65 generation runs, greedy sampling, F16 K/V, flash attention, and full layer offload. Earlier SYCL/Vulkan initial tests are historical context, not a matched comparison across every backend and source revision.

| Newer Vulkan mode | Prompt tok/s | Decode tok/s |
| --- | ---: | ---: |
| Single GPU (Vulkan0) | 53.83 | 36.90 |
| Dual layer split | — | 35.72 |
| Dual tensor split, default | 32.79 | 28.01 |
| Dual tensor split, repeat | — | 27.99 |
| Tensor, dedicated AllReduce disabled | — | 7.32 |
| Tensor, AllReduce spin 0 us | — | 28.13 |
| Tensor, spin 50 us | 31.07 | 28.72 |
| Tensor, spin 500 us | 35.45 | 27.58 |

The single model buffer was 13,755.36 MiB. Tensor split reported a 7,300.06 MiB meta model buffer (maximum device slice rather than a single unified allocation); K/V and compute buffers are additional. Layer split allocated 7,023.03 and 6,732.33 MiB model buffers. Output was coherent and the sampled short Vulkan responses matched. No full numerical equivalence or broad quality evaluation was performed.

The dedicated AllReduce uses host memory imported into both devices, with cross-device semaphore coordination. Disabling it reduced throughput to 7.32 tok/s. The separate communication-code experiment (inline SYNC_FD exchange and forced host bridge) **failed at the modified baseline** with a Vulkan Loader invalid-device error during sampler conversion destruction, exit 134. No timings from that patch are valid; do not deploy it.

### SYCL communication and graph experiments

Direct SYCL peer-access capability was false in both directions on the tested pair. Small F32 reductions dominated call count; about 5,672 small calls versus 88 larger calls in a 63-run workload. A microbenchmark with two pinned host buffers and CPU FP32 addition reduced small exchange latency from approximately 340–389 us to 130–153 us for sizes from 256 to 8192 elements (100 repetitions after 10 warmups). This is a microbenchmark, not model speed.

| SYCL test | Decode tok/s |
| --- | ---: |
| Initial tensor mode (historical) | 7.73 |
| Matched CPU-sum test, 4096 context, original | 7.79 / 7.95 |
| CPU-sum enabled | 8.24 / 8.29 |
| Later isolated build, graph off | 8.43 / 8.16 |
| Graph enabled with per-device guard | 13.80 / 14.12 |
| Subsequent baseline with MMVQ test library | 14.14 / 14.02 |
| MMVQ 2 rows per workgroup | 14.29 |

The patch adds a small-F32 CPU reduction path and allows the SYCL graph eligibility check to accept an individual GPU's subgraph if all compute tensors and their source buffers belong to that GPU. Other compatibility checks remain intact. The A770 reported limited graph support, not full graph support. The graph-on/off speed difference is reproducible for this configuration; it does not establish that every node was captured/replayed or that all speedup comes from graph capture rather than related asynchronous-memory behavior. The included host timing counters measure submission/wait-inclusive time, not isolated GPU kernel time.

MoE and MMVQ row-group experiments showed no substantial additional gain: MoE 2/4/8/16 rows 13.74/13.57/13.75/14.04 tok/s; MMVQ 2/4/8/16 rows 14.29/13.87/13.45/13.94. Disabling ESIMD, XMX-ESIMD, wide MMVQ, or fusion, or prioritizing DMMV, did not help.

## Linux reproduction

Use a separate source checkout/build and ensure no other GPU jobs are active. No root access or driver changes are required for these experiments once the Vulkan/oneAPI runtime and build prerequisites are present. Build dependencies include CMake, a C++ compiler, Vulkan development headers and glslc for Vulkan; use a compatible oneAPI compiler for SYCL.

```bash
git clone https://github.com/ggml-org/llama.cpp.git llama-a770-test
cd llama-a770-test
git checkout 149f5641b931aaf33697d70f9abc90c3e5300247
cmake -S . -B build-vk -DGGML_VULKAN=ON -DGGML_SYCL=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build-vk --target llama-completion -j 8
build-vk/bin/llama-completion --list-devices
```

Set MODEL to your local GGUF path. The exact original input was:

```text
Explain in three short sentences why the sky appears blue.
```

The model's formatted prompt consumed 24 tokens. The tested completion settings were:

```bash
MODEL=/path/to/gemma-4-26B_q4_0-it.gguf
printf '%s\n' 'Explain in three short sentences why the sky appears blue.' > prompt.txt
COMMON=(-m "$MODEL" -ts 1,1 -mg 0 -ngl 99 -c 4096 -n 96 -f prompt.txt -no-cnv --temp 0 -t 8 -fa on -ctk f16 -ctv f16 --no-warmup -lv 4)
build-vk/bin/llama-completion "${COMMON[@]}" -dev Vulkan0 -sm none </dev/null
build-vk/bin/llama-completion "${COMMON[@]}" -dev Vulkan0,Vulkan1 -sm layer </dev/null
build-vk/bin/llama-completion "${COMMON[@]}" -dev Vulkan0,Vulkan1 -sm tensor </dev/null
env GGML_VK_ALLREDUCE_SPIN_US=50 build-vk/bin/llama-completion "${COMMON[@]}" -dev Vulkan0,Vulkan1 -sm tensor </dev/null
env GGML_VK_DISABLE_ALLREDUCE=1 build-vk/bin/llama-completion "${COMMON[@]}" -dev Vulkan0,Vulkan1 -sm tensor </dev/null
```

Device names and CLI flags are specific to the tested source. Check --help and --list-devices first. Compare actual input and output lengths and repeat with identical settings. Automatic parameter fitting warns that tensor mode is unsupported; explicitly setting GPU layers and context allowed the tested run to proceed.

For the optional experimental SYCL patch, use another clean checkout at the same commit:

```bash
git apply --check /path/to/llama-cpp-149f564-a770-sycl-tensor-graph.patch
git apply /path/to/llama-cpp-149f564-a770-sycl-tensor-graph.patch
source /opt/intel/oneapi/setvars.sh
cmake -S . -B build-sycl-test -DGGML_SYCL=ON -DGGML_VULKAN=OFF -DGGML_SYCL_F16=ON -DGGML_SYCL_GRAPH=ON -DGGML_SYCL_SUPPORT_XMX=ON -DCMAKE_CXX_COMPILER=icpx -DCMAKE_C_COMPILER=icx -DCMAKE_BUILD_TYPE=Release
cmake --build build-sycl-test --target llama-completion -j 8
export ZES_ENABLE_SYSMAN=1 GGML_SYCL_ENABLE_DNN=0 GGML_SYCL_FA_ONEDNN=0 GEMMA_TP_CPU_SUM=32767
env GGML_SYCL_ENABLE_GRAPH=0 build-sycl-test/bin/llama-completion "${COMMON[@]}" -dev SYCL0,SYCL1 -sm tensor </dev/null
env GGML_SYCL_ENABLE_GRAPH=1 GEMMA_TP_PER_DEVICE_GRAPH=1 build-sycl-test/bin/llama-completion "${COMMON[@]}" -dev SYCL0,SYCL1 -sm tensor </dev/null
```

The original tests relinked only the modified object into an isolated library and checked ldd before executing. The full-build commands above are a portable reconstruction of that workflow, not a claim that a clean build was independently tested here. Enable GEMMA_TP_PROFILE_AR=1 for reduction counts and timing; GEMMA_TP_PROFILE_OP=1 serializes operations and is diagnostic only.

## Failure modes and limitations

- The initial OpenCode sweep did not actually export its purported SYCL environment variables; its reported tuning results are excluded.
- Direct peer access was not available in the SYCL capability probe. Endpoint PCIe reporting was inconsistent with the upstream root-port widths; do not infer real bandwidth from one sysfs field.
- The stronger result is the newer Vulkan backend, not our experimental communication rewrite. Tensor parallelism remains slower than one GPU for this 26B model; layer split is a useful capacity option.
- The patch is not upstreamed and has only short-prompt local tests. Long-context numerical parity, larger models, multiple simultaneous requests, and other GPU drivers are unverified. Revert the test checkout rather than replacing production binaries.
- No operating system, GPU driver, firmware or production service settings were changed in this experiment.

## 한국어 요약

듀얼 A770에서 Gemma 4 26B Q4_0 텐서 병렬을 검증했습니다. 구버전 Vulkan은 다중 메모리 버퍼 오류로 실행되지 않았으나, 최신에 보관된 llama.cpp 커밋의 meta allocator와 Vulkan AllReduce 구현을 이용해 28.01/27.99 t/s로 정상 생성했습니다. 대기 시간 50 us에서 최고 28.72 t/s, 단일 GPU는 36.90 t/s, 레이어 분할은 35.72 t/s였습니다. 전용 AllReduce를 끄면 7.32 t/s로 급락했습니다.

SYCL의 소형 FP32 AllReduce를 CPU 합산으로 변경하고 GPU별 Graph 허용 조건을 추가한 실험 패치에서는 8.16~8.43에서 13.80~14.12 t/s로 개선됐습니다. 추가 MMVQ/MoE 튜닝 효과는 작았으며, Vulkan 통신 구조 재수정 실험은 오류로 실패했습니다. 단일 GPU보다 빠른 텐서 병렬을 달성한 것은 아닙니다. 기존 운영 환경은 변경하지 않았습니다.
