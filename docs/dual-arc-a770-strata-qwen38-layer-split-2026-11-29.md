# Dual Intel Arc A770 16 GB: Strata Qwen3.8 Flash Next layer splitting (28:20)

**Tested November 29, 2026 (KST) | HP Z440 | Ubuntu 26.04.1 LTS | i915**

Search terms: **Xe Strata dual A770**, **Qwen3.8 Flash Next IQ2_XS**, **Strata layer split 28 20**, **Intel Alchemist i915 Level Zero expert cache**.

> **Confirmed result:** two A770s running Strata 0.1.59 with an asymmetric 28:20 split achieved 17.5–18.1 tok/s prose, 24.5–24.7 tok/s code and 30.8–31.6 tok/s numeric generation in repeated 8K trials. A 65,536-token configured context also loaded and passed repeated 742- and 1,953-token prompts. This does **not** establish successful processing of a full 64K prompt.

[한국어 요약](#한국어-요약) · [Tested system](#tested-system) · [Results](#verified-results) · [Reproduction](#linux-reproduction) · [Failure modes](#failure-modes-and-limitations)

## Tested system

| Item | Observed configuration |
| --- | --- |
| Workstation / CPU | HP Z440 / Xeon E5-2673 v4, 20C/40T |
| RAM | 107 GiB OS-visible |
| GPU | Intel Arc A770 16 GB ×2 (PCI IDs 8086:56a0) |
| OS | Ubuntu 26.04.1 LTS, kernel 6.18.56-061856-generic |
| Kernel driver | i915 |
| Runtime | Intel oneAPI 2026.1 library paths, Level Zero |
| Engine | Strata SYCL 0.1.59; exact source commit 712fec6b4297c9cfd32ab43daaa2979a9aa01edf |
| Model | Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS, two GGUF shards (approximately 64 GiB total), 48 layers |
| Drafting | Existing calibrated MTP pack, speculative window 4 |
| KV | int8, 8,192 or 65,536 configured context |

Upstream: [Niko1221/Strata](https://github.com/Niko1221/Strata). The layer split, expert caching and MTP are upstream features; the results here are an independent configuration study, not an engine implementation claim.

## What changed?

On November 24, a 24:24 split ran at 3.2–5.1 tok/s initially and 7.8 tok/s after tuning on a previous workload; single GPU + resident RAM experts measured 11.8–12.3 tok/s in that earlier numeric test. A long batched prefill had Level Zero error 45. Today's controlled sweep used identical prompts within each comparison, separate model processes, a warm-up arithmetic prompt, greedy decoding with thinking disabled, and engine-reported decode times.

The key result is an asymmetric **28:20** split: device 0 runs layers 0–27, device 1 runs layers 28–47. It avoids some device 1 memory pressure while retaining its larger expert cache. It is not tensor parallelism: the stages hand off once per verification window.

## Verified results

| Configuration (8K) | Prose tok/s | Code tok/s | Numeric tok/s |
| --- | ---: | ---: | ---: |
| Single GPU1, resident experts, auto cache | 12.2 | 16.3 | 20.4 |
| Dual 24:24, spec4 | 14.2 | 21.8 | 23.5 |
| Dual 28:20, first run | 16.0 | 24.2 | 31.6 |
| Dual 28:20, refinement baseline | 18.1 | 24.7 | 31.6 |
| 30:18 | 17.6 | 23.3 | 28.6 |
| 32:16 | 15.5 | 20.3 | 22.6 |
| 28:20, cache 2000, later reserve 6144 MiB | 15.2 | 22.7 | 22.0 |
| 28:20, cache 3200, later reserve 8192 MiB | 17.8 | 23.0 | 22.4 |
| 28:20, PCIe fraction 0.27 | 16.6 | 21.6 | 23.2 |
| 28:20, spec6 | 16.3 | 22.2 | 32.5 |
| 28:20, experimental A770-specific rebuilt engine | 16.8 | 24.0 | 30.7 |
| 28:20, baseline repeat | 17.5 | 24.5 | 30.8 |
| 28:20, final repeat | 18.1 | 24.6 | 31.6 |

Prose/code each generated 192 tokens. Numeric tests requested 300 tokens; some alternatives ended early at 256 or 259 tokens. Numeric sequences have high MTP acceptance and are not representative of prose or coding. The initial 28:20 vs single GPU test showed roughly 31%, 48%, and 55% gains respectively; later tests benefit from warmed OS file cache and should not be interpreted as a fully controlled cold-start comparison. Outputs and speculative acceptance can differ; no exhaustive correctness or benchmark corpus was evaluated.

The first stage held 849 slots / 1.13 GiB and the second stage 6,906 slots / 9.46 GiB in the 28:20 baseline. About 17.84 GiB of first-stage missing experts were mirrored in pinned host memory. The i915 runtime sometimes reports the whole device as free; the stage cache subsequently retries allocations at 90% size. Raising the first-stage cache required reserving more on the later card and did not improve the observed combined throughput. These logs indicate a memory-accounting/allocation issue; they do not prove a specific kernel-driver defect beyond the observed reporting mismatch.

### 64K configured context and long-prompt checks

Same 28:20 split with reserve increased to 4096 MiB:

| Run | Prose | Code | Numeric | 742-token prefill | 1,953-token prefill |
| --- | ---: | ---: | ---: | ---: | ---: |
| 8K final repeat | 18.1 | 24.6 | 31.6 | 29.8 | 34.8 |
| 64K first | 17.3 | 24.1 | 30.1 | 32.7 | 32.3 |
| 64K repeat | 18.0 | 24.2 | 30.3 | 32.9 | 32.6 |

All units tok/s. The 742-token prompt returned 5; 1,953-token prompt returned 15, with both results repeated correctly at 64K configured capacity. The engine started, responded to HTTP requests, and stopped cleanly. The full 65,536-token prompt, real Hermes tool schema, sustained multi-turn workload and concurrent requests remain untested.

## Linux reproduction

Use the official installed SYCL 0.1.59 engine and its matching model pack, expert profile, tokenizer and MTP directory. The model files are not distributed here. Use upstream setup instructions for the exact version; do not substitute arbitrary GGUF shards or a mismatched MTP pack. Stop other GPU workloads first. Verify device visibility; on the tested setup PCI ordering was explicitly enabled.

The working **8K** engine arguments (replace placeholders with your setup-generated paths) are:

```bash
export ONEAPI_DEVICE_SELECTOR='level_zero:*'
export ZE_ENABLE_PCI_ID_DEVICE_ORDER=1
export SYCL_CACHE_PERSISTENT=0
export UR_L0_ENABLE_RELAXED_ALLOCATION_LIMITS=1
export STRATA_MIRROR_MIB=49152
export STRATA_VERIFY_STEPPED=0
export STRATA_WINDOW_SYNC=1
export STRATA_VERIFY_NO_HOST=0
export STRATA_PF_XMX=2
export STRATA_SYCL_GEMM_STAGE=1
export STRATA_PREFILL_SYNC=1
export STRATA_PF_STEP_SYNC=1
export STRATA_DOORBELL_CHECK=1

# These arguments are for the engine behind the Strata terminal's serve profile.
# Keep the installed terminal/API wrapper; the raw engine --serve uses its own protocol.
ENGINE_ARGS=(
  --pack "$PACK" --native "$SHARD1" --ple-gguf "$SHARD2"
  --expert-profile "$EXPERT_PROFILE"
  --max-context 8192 --kv int8 --vram-reserve-mib 3072
  --prompt-cache 0 --expert-cache 800 --prefill 256
  --ple-io mmap --short-read 8192 --stream-experts --pcie-frac 0.16
  --layer-split 28 --split-device 1 --trim-stage-weights
  --spec 4 --mtp "$MTP_PACK" --pipeline-windows 0 --spec-min-p 0.5 --no-spec-split
)
```

In the setup-generated JSON profile, preserve exe, cwd, tokenizer, model_name, env and backend. Replace the engine args with the array above (JSON string values; no literal shell variables). Set gpu and gpus to [0,1], parallel to 1, backend to sycl and drafting to mtp. Keep your installation's engine library path (oneAPI compiler and MKL libraries). Then launch on a free localhost port:

```bash
strata serve --profile /path/to/dual28.json --host 127.0.0.1 --port 18490 --offline
curl -s http://127.0.0.1:18490/v1/models
```

For 64K configured context, change only --max-context to 65536 and --vram-reserve-mib to 4096. Do not assume this validates a complete 64K prompt. The --short-read 8192 setting avoids the previously failing batched prefill path for the tested shorter prompts.

### Benchmark prompts and method

Use POST /v1/chat/completions, temperature 0, reasoning_effort "none", chat_template_kwargs {"enable_thinking":false}. Use an independent request with each user prompt, no reused prefix and max_tokens as specified. Warm-up: "What is 2+3? Answer with the number only." (32). Prose: "Explain in clear English how a CPU and a GPU differ. Write at least 250 words without headings." (192). Code: "Write a complete Python function that reads a CSV file, validates numeric rows, calculates mean and median for each numeric column, and returns a dictionary. Include comments and a short example." (192). Numeric: "Write consecutive integers starting at 1 separated by spaces. Continue until you reach 500. No other text." (300).

Read engine lines of the form "N generated in M ms (X tok/s)" rather than dividing generated tokens by entire HTTP latency. Also record prefill rate, actual completion length, cache hits and MTP acceptance. The 64K tests used repeated harmless fact sentences followed by arithmetic; measure the tokenizer's actual length. Stop the isolated test server after each arm and repeat the selected configuration.

## Failure modes and limitations

- 20:28 split: later-stage native dense upload failed with Level Zero 39 (out of device memory).
- 24:24 with pipeline-windows 2: HTTP 503, GPU verify timed out at layer 24. Leave pipeline windows at 0 on this tested A-series setup.
- 24:24 with cache 1600 and unchanged reserve: stage allocation retries exhausted, Level Zero 37. Separate later-stage reserve can make higher first-stage cache start, but the measured alternatives were slower.
- A770-specific custom engine did not beat the stock engine in the matched sweep. Do not replace the working binary based on a theoretical kernel benefit.
- Numeric speed is inflated by predictable MTP acceptance. Do not market 31–32 tok/s as normal prose throughput.
- Full-context and real Hermes agent workloads require additional testing. No production Strata/Hermes configuration, OS, firmware, or driver was modified. All benchmark services terminated after testing.

## 한국어 요약

Qwen3.8 Flash Next IQ2_XS를 두 A770에 **28:20 레이어 분할**로 실행한 결과, 반복 검증에서 일반 문장 17.5~18.1 t/s, 코드 24.5~24.7 t/s, 숫자 30.8~31.6 t/s를 확인했습니다. 이전 단일 GPU 측정은 각각 12.2/16.3/20.4 t/s였습니다.

64K 할당(65536, VRAM 예약 4096MiB)도 두 번 성공했고 742·1953토큰 입력에서 정확한 응답을 받았습니다. 실제 64K 입력과 Hermes 장문 도구 호출은 미검증입니다. 가장 유망한 설정은 공식 0.1.59 엔진, 28:20, spec4, pipeline-windows0, expert-cache800, PCIe 0.16입니다. 캐시 확대, 30:18/32:16 분할 및 전용 커널은 성능을 더 높이지 못했습니다. 운영 환경은 변경하지 않았습니다.
