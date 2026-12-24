# Machine

- Where: this computer
- Connection: none, the commands run here

## Inventory

- OS: Linux Mint 22.3 (Zena), Ubuntu-based, kernel 7.0.0-44-generic, x86_64
- CPU: Intel Core Ultra 5 225U, 14 logical CPUs (12 cores, 2 threads per core)
- RAM: 15 GiB total, 7.1 GiB available (free column)
- GPU: Intel Arrow Lake-U integrated graphics (i915 driver), no dedicated VRAM — shares system memory
- Disk: 234 GB total (NVMe), 38 GB free (83% used)
- Docker: not installed; Docker Compose: not installed
- Inference engines: none installed (no Ollama, vLLM, llama.cpp, etc.), none running, no inference ports listening (only CUPS :631, opencode :49374, DNS :53)

## Proposal

**Engine:** llama.cpp v1.2.0 (latest release, 2026-12-16), run via the official Docker **CPU** image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0`. CPU-only even though an iGPU is present, per spec.

**Model:** LiquidAI/LFM3-1.7B-GGUF, file `LFM3-1.7B-Q4_K_M.gguf` (1,099,627,808 bytes ≈ 1.02 GiB).

**Quantization:** Q4_K_M.

**Context:** 32k (32,768 tokens) via `--ctx-size 32768`. The model supports up to 262,144; we cap at 32k.

**Users at once:** 1 (`--parallel 1`, the server default).

**Port:** 8000 on both host and container (`-p 8000:8000` and `--port 8000`). Port 8000 is currently free.

**Deployment:** Docker (CPU image). Note: Docker and Docker Compose are **not installed** on this machine — installing Docker is a prerequisite before this can run.

**Reasoning disabled (genuinely):** `--reasoning off`. This sets `enable_reasoning = 0` and injects `enable_thinking = "false"` into the chat template, so the model does not produce a thinking block at all (not merely hidden). The LFM3 chat template emits an empty `<think></think>` when thinking is off.

**Sampling params (manufacturer-recommended, all set explicitly since they differ from llama.cpp defaults):**
- `--temp 0.1` (default is 0.8)
- `--top-k 50` (default is 40)
- `--repeat-penalty 1.1` (default is 1.0 = disabled)

**Memory math (vs 7.1 GiB currently available):**

| Component | Estimate |
|---|---|
| Model weights (Q4_K_M) | ~1.1 GiB |
| KV cache @ 32k, F16 | ~0.38 GiB |
| Compute buffer (CPU, 1.7B) | ~0.5 GiB |
| Safety margin | ~1.0 GiB |
| **Total** | **~3.0 GiB** |

KV cache breakdown: 6 full-attention layers × 2 (K+V) × 4 KV heads × 128 head_dim × 2 bytes = 12 KiB/token → 384 MiB at 32,768 tokens. The 5 sliding-attention layers (window 256) and 13 conv layers add only a few MiB.

**Verdict: fits.** ~3.0 GiB needed vs 7.1 GiB available, leaving ~4 GiB of headroom.

**Example run command (for reference; not executed):**

```bash
docker run -d --name lfm3 \
  -p 8000:8000 \
  -v /path/to/models:/models \
  ghcr.io/ggml-org/llama.cpp:server-v1.2.0 \
  --model /models/LFM3-1.7B-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8000 \
  --ctx-size 32768 --parallel 1 \
  --temp 0.1 --top-k 50 --repeat-penalty 1.1 \
  --reasoning off
```

## Deployed

- **Date:** 2026-12-24
- **Engine:** llama.cpp v1.2.0 (Docker CPU image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0`)
- **Model:** `LiquidAI/LFM3-1.7B-GGUF:Q4_K_M` (exact name returned by `/v1/models`)
- **Port:** 8000 (bound to 127.0.0.1 only)
- **API key:** no
- **Test:** "Write three sentences about the sea." → 72 completion tokens, **19.40 tokens/s** (generation), 70.14 tokens/s (prompt processing). Reasoning confirmed disabled (no `reasoning_content` field, no `<think>` block).