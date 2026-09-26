Contents
0 How to use this guide
1 Operating rules
2 Decision framework
3 Hardware model
4 Engine capability matrix
5 WP1 35B-A3B on MTPLX
6 WP2 35B-A3B on mlx-dspark
7 WP3 Qwen3.8-27B on mlx-serve
7b WP3b Both models on Splash
8 WP4 DFlash2 4-bit anomaly
9 WP5 Comparative bench
10 WP6 Router integration
11 Reference: large models
12 Failure modes
13 Corrections log
14 Unresolved questions
15 Sources
# Local inference deployment guide for the M3 Ultra stack
A build brief for Claude Code. It condenses one long working session into rules, three concrete deployments, a diagnosis task, a benchmark protocol, and every open question that must be answered before the router is changed.
|  |  |
| --- | --- |
| Subject | Qwen3.6-35B-A3B and Qwen3.8-27B serving on Apple Silicon, four candidate engines |
| Revision | 2026-09-25b (Splash, WP2 drafter) |
| Handoff | Claude Code |
| Primary host | Mac Studio M3 Ultra, 256 GB |
| Secondary host | Mac Pro M2 Ultra, 96 GB |
| Owner of decisions | Simbiclaw |

Evidence tags used throughout:
Sourced
published by the project or a linked report;
Estimate
back-of-envelope arithmetic from this session;
Unverified
plausible but not confirmed;
Known bug
reported failure. No number in this guide was measured on an M3 Ultra unless it says so.
<a id="s0"></a>
## 0 How to use this guide
Work packages WP1–WP6 (including WP3b) are the build. Each has a goal, preconditions, commands, a verification receipt that proves the feature actually ran, and exit criteria. Section 11 is reference material for larger models that are not part of this build. Section 14 lists questions that the owner must answer; the owner's standing rule is that design disagreements are resolved
before
build work starts, so stop and ask rather than guess when a work package depends on one of them.
> Scope boundary.
> Do not change the production router until WP5 has produced a comparison and the owner has chosen. WP1–WP3b stand up candidate backends on new ports; they do not replace anything.

<a id="s1"></a>
## 1 Operating rules for Claude Code
1. **Configured is not running.** Every speculative or batching feature must be proven with the receipt listed in its work package (health payload widths, per-request acceptance, telemetry). A flag in a launch command proves nothing.
2. **Clean bench environment.** Before any timing run: unload every other model server on the host, do one warm-up generation, interleave A/B runs with about 90 s cooldowns, record macOS version, engine version or commit, MLX version, checkpoint repo and revision.
3. **Correctness before speed.** For each speculative configuration, compare greedy output against the same engine's non-speculative path. Differences beyond floating-point near-ties disqualify the configuration.
4. **Let engines calibrate on this Mac.** Do not copy caps, depths or thresholds measured on M4 or M5 machines. Use `mtplx tune`, mlx-dspark's first-run calibration and `--max-draft auto`, and mlx-serve's learned round costs.
5. **Pin versions.** All three engines move weekly. Record exact versions in a lockfile or README next to each launch script, and re-run the correctness check after any upgrade.
6. **Bind to localhost.** mlx-serve binds `0.0.0.0` by default. Every backend in this guide must listen on `127.0.0.1` behind the router, or use an API key.
7. **Never enable** `--wired-limit` in mlx-dspark, `--mode dflash` for the 35B-A3B, or a DFlash2 drafter in mlx-serve (reasons in the relevant sections).
8. **Report, do not smooth over.** If a result contradicts this guide, record the measurement and flag it. Two of this guide's earlier claims were overturned by exactly that (section 13).

<a id="s2"></a>
## 2 Decision framework
Every deployment decision in this session reduced to five angles. They are ordered: each narrows the next. Later angles push back on earlier ones, so choose in order and then check backwards.
> Deployment decision chain
>
> Five boxes in order: Task, Hardware, Checkpoint, Engine, Evidence, joined by forward arrows. Above, an arc from Hardware to Engine notes that OS version and chip-specific kernels rule out engines. Below, an arc from Engine back to Checkpoint notes that engines reject unmatched MTP heads or need a sidecar, and an arc from Evidence back to Task notes that measurements can change routing.
>
> Task
>
> Hardware
>
> Checkpoint
>
> Engine
>
> Evidence
>
> streams, latency,
>
> context, vision
>
> fit, bandwidth,
>
> overhead, OS
>
> quant, MTP head,
>
> drafter, format
>
> spec, batching,
>
> cache, bugs
>
> measured here,
>
> receipts
>
> macOS 26.2+ for mlx-serve; M5-only kernels
>
> engine rejects unmatched MTP head / needs sidecar
>
> measurement overturns routing
>
> Forward arrows narrow the choice. Dashed arcs are the constraints that broke earlier conclusions in this session.

| Angle | Questions to answer | Where it mattered in this session |
| --- | --- | --- |
| Task | One stream or many? Latency or throughput? Context length? Vision? Structured output? Thinking depth? | Single stream favours speculation; a Hermes swarm favours batching or batched MTP. MTPLX's batch lane rejects vision and `response_format`. |
| Hardware | Does it fit under the GPU memory cap? Is decode bandwidth-bound or overhead-bound? Is prefill compute-bound? Co-tenants? OS version? | Dense 27B is bandwidth-bound; 35B-A3B is overhead-bound. mlx-serve needs macOS 26.2+. |
| Checkpoint | Quant level? MTP head present and trained against this exact trunk? Drafter pairing? Vision tower? Format? | mlx-serve speculates only with an MTP sidecar. MTPLX refuses sidecars not built for the trunk. ds4 needs its own GGUFs. |
| Engine | Which speculation method? Batching? Both at once on hybrid models? Prefix cache for hybrids? APIs? Known bugs? | Only MTPLX (35B-A3B) and mlx-serve (3.8-27B) combine batching with speculation. |
| Evidence | Measured on this Mac, with these prompts, at this concurrency? Is the feature active, not just configured? | No public M3 Ultra numbers exist for these engines. A measured accept length of 1.488 contradicted a published 5.14 on the same engine. |

<a id="s3"></a>
## 3 Hardware model: bandwidth versus per-token overhead
Each generated token costs (a) reading the active weights from memory and (b) fixed per-step work: hundreds of kernel launches, expert routing and scattered expert reads, CPU–GPU synchronisation and sampling. Which one dominates decides what helps.
> Per-token time composition, dense 27B versus 35B-A3B
>
> Two horizontal bars on a shared millisecond scale. Dense Qwen 27B at 8-bit: about 35 ms of weight reading at 800 GB/s, with comparatively small other overhead. Qwen3.6-35B-A3B at 8-bit: about 4 ms of weight reading and about 7.5 ms of other per-step work, total about 11.5 ms.
>
> 0
>
> 10
>
> 20
>
> 30
>
> 40 ms per token
>
> Dense 27B, 8-bit
>
> ~28 GB read per token
>
> weight reads ~35 ms
>
> other work (small)
>
> 35B-A3B, 8-bit
>
> ~3.5 GB read per token
>
> reads ~4 ms + other per-step work ~7.5 ms = ~11.5 ms measured step (M4 Pro)
>
> weight reads (scale with bandwidth and quant bits)
>
> fixed per-step work (does not)
>
> Estimate Read times assume ~800 GB/s. The 11.5 ms MoE step is mlx-dspark's measurement on an M4 Pro. The evidence for overhead-bound decode: an M4 Pro (~273 GB/s) gets 86.9 tok/s on the 35B-A3B, an M3 Ultra (60-core) gets 81.8 tok/s at 6-bit.

| Consequence | Dense 27B (bandwidth-bound) | 35B-A3B (overhead-bound) |
| --- | --- | --- |
| 4-bit vs 8-bit speed | Real trade: fewer bytes, faster decode | Barely matters; choose quant for quality (8-bit) |
| Speculation gain | Large: 2–4× published on mlx-dspark for Qwen3.8-27B | Small: 1.32× (mlx-dspark), ~1.34× (mlx-vlm MTP on M4 Max) |
| Batching gain | Rows share the whole weight read | Rows share only ~2.8B non-expert weights; 2.11× at B=8 (mlx-dspark baseline) |
| Bigger chip helps? | Yes, via bandwidth | Little at batch 1 |

### Memory facts that constrain co-hosting
- **GPU memory cap.** macOS lets the GPU wire only part of unified memory by default (roughly three quarters, Unverified exact figure for 256 GB). Raising it uses `sudo sysctl iogpu.wired_limit_mb=…`; leave headroom for macOS.
- **KV cost per token.** Qwen3.8-27B: 0.086 GB per 1k tokens measured by mlx-dspark (64 KB target KV + 20 KB drafter context), ~16 GB at 262k. Qwen3.6-35B-A3B: 10 full-attention layers × 2 KV heads × 256 dim in bf16 ≈ 20 KB/token, ~5.4 GB at 262k Estimate.
- **Co-residency.** Models that generate simultaneously share one bandwidth pool; a dense model at 8-bit reads per token about as much as a 13B-active MoE at 4-bit. The 35B-A3B is the cheapest co-tenant because it reads little per token, but its prefill still contends for GPU compute.

<a id="s4"></a>
## 4 Engine capability matrix
The central question of the session: can an engine batch concurrent requests
and
speculate at the same time on Qwen's hybrid (Gated DeltaNet + attention) models? It is hard because each request accepts a different number of drafts per round, and the recurrent GDN state cannot be trimmed like a KV list; it has to be rebuilt per row.
| Engine | Batching | Speculation | Both at once on Qwen hybrids | Notes |
| --- | --- | --- | --- | --- |
| **MTPLX** | Scheduler modes: serial, cooperative, ar_batch, mtp_batch | Native MTP, exact rejection sampling | **Yes** for Qwen3.6-35B-A3B: fixed B3/B8 lanes, MTP depth 1 Sourced | Requires an unreleased mlx-lm fix; 131,072-token cap; no vision or `response_format` in the lane |
| **mlx-serve** | `--max-concurrent N` | Native MTP (sidecar), PLD, Gemma drafter, DFlash | **Yes** for Qwen3.8-27B: grouped MTP verify, 72 → 119 tok/s aggregate at 4 streams (M4 Max) Sourced | MTP on MoE trunks is opt-in per request; batched MTP on 35B-A3B unmeasured |
| **Inco Splash** | Continuous batching, paged KV indexed by prefix | DFlash 2 draft is the only decode path (not optional) | **Yes** for Qwen3.8-27B and Qwen3.6-35B-A3B: per-request draft state inside the batch; GDN state snapshotted at prefix boundaries Sourced | Two models only, 4-bit only, Splash packages only; JSON Schema output and image input supported; macOS 26.4+; vendor benchmarks only |
| **mlx-dspark** | `--max-batch N`, hybrids in baseline mode | DSpark, DFlash, DFlash 2, n-gram lookup | **No**: batched speculation is dense-only Sourced | Best-documented single-stream numbers; per-machine calibration |
| vllm-metal 0.28/0.29 | Continuous, paged, packed prefill | Batched MTP on Metal: Gemma 4 only | No | Lowest TTFT under agent load in its own SiliconBench runs; hybrid prefix cache experimental and not combinable with speculation |
| vllm-mlx | Continuous | MTP | No on the multimodal path (MTP only when batch is 1 and greedy) | Text-only path untested here |
| Splash | Refuses to install or start | macOS below 26.4, or pre-M3 chip | Upgrade macOS; the M2 Ultra host cannot run it |  |
| Splash | Model refused | Plain MLX or Transformers checkpoint | Splash packages only |  |
| Splash | Port in use at startup | Default 8000 shared with MTPLX | Move one server's port |  |
| Splash | Fewer concurrent requests fit than expected | Startup memory budget shrunk by co-resident backends | Set `--max-memory`; bench alone first |  |
| mlx-vlm | — | MTP drafter | — | Known bug 0.6.2: MTP drafter crashes on the 35B-A3B (#1317). Use for vision without `--draft-model` |

> Why the combination is worth less than it sounds.
> Batching and speculation both fill idle compute. vllm-metal measured batched MTP on Gemma 4 E4B at +20% output tok/s at concurrency 1 and +0% at 8. mlx-dspark measured batched speculation at 0.97× of batched baseline at B=4 on a dense 4B. The mlx-serve, MTPLX and Splash numbers show real gains, so measure rather than assume (WP5).

> Splash was missing from the first revision of this matrix.
> It launched on 2026-09-17 and was not found because only engines named in the session were searched. Treat this matrix as a snapshot, not a census.

<a id="s5"></a>
## 5 WP1: Qwen3.6-35B-A3B on MTPLX
Goal.
Two candidate backends on the same checkpoint family: a single-stream MTP server and the batched-MTP (
mtp_batch
) server for concurrent agents.
### Preconditions
- Checkpoints from the official catalog only: `Youssofal/Qwen3.6-35B-A3B-MTPLX-Optimized-Speed` (4-bit body, calibrated INT4 MTP heads) or `…-Optimized-Balance` (6-bit body). The non-FP16 builds are correct for M3.
- Do **not** use third-party bundles with a sidecar attached (for example the lightning-mlx packs). MTPLX refuses sidecars that were not trained against the exact trunk.
- For `mtp_batch`: install the mlx-lm commit from PR #1642 into the same environment. Released mlx-lm 0.31.3 lacks it and leaks a Metal buffer per token during long batched decode. `uv sync` can silently revert it.

### Commands
```
# install
brew install youssofal/mtplx/mtplx          # or: python3 -m pip install mtplx

# mlx-lm fix for the batch lane (source checkout shown in MTPLX docs)
uv pip install --python .venv/bin/python --no-deps \
  "mlx-lm @ git+https://github.com/ml-explore/mlx-lm.git@985af30df768a6f4dd2d0c7969d1868ca5dc3e1a"
.venv/bin/python -c 'from mlx_lm.models.cache import ArraysCache; c=ArraysCache(1); assert hasattr(c, "_lp_advance") and hasattr(c, "_len_advance")'

# A. single-stream server: measure depth on this Mac first
mtplx tune --model Youssofal/Qwen3.6-35B-A3B-MTPLX-Optimized-Balance --retune
mtplx serve --model Youssofal/Qwen3.6-35B-A3B-MTPLX-Optimized-Balance \
  --profile sustained --max --port 8000 --no-stats-footer

# B. batched MTP server (full construction contract; every flag is required)
mtplx serve --model Youssofal/Qwen3.6-35B-A3B-MTPLX-Optimized-Speed --download \
  --scheduler-mode mtp_batch --batching-preset throughput --generation-mode mtp \
  --load-mtp --depth 1 --max-active-requests 8 --decode-batch-max 8 \
  --context-window 131072 --profile turbo --verify-strategy target_prefix \
  --verify-core stock --mtp-batch-numerics throughput --port 8010
```

> Port check.
> MTPLX's app and CLI share one server;
> mtplx start
> attaches to a running model instead of loading a second copy. Confirm that two
> mtplx serve
> processes on different ports really are independent before relying on A and B side by side.
> Unverified

### Batch lane behaviour
- 1 request uses the solo MTP route; 2–3 requests seal into a B3 lane; 4–8 into a B8 lane. Each row keeps its own KV, GDN state, sampler and seed.
- Numerics: `throughput` (default, fastest, bounded BF16 drift from solo), `balanced`, `b1-exact` (solo-exact, runs serially). Published: 349 aggregate tok/s for throughput and 260 for balanced on their workload; hardware not stated.
- Rejected in the lane with HTTP 400: `response_format`, vision input, background requests, depth other than 1. Every request must satisfy prompt + max_tokens ≤ 131,072.

### Verification receipt
```
# send at least 2 simultaneous requests, then:
curl -s http://127.0.0.1:8010/health | jq '.scheduler | {mode, active_lane,
  numerics: .mtp_batch_numerics, route: .mtp_batch_route_id,
  last_real_width: .telemetry.last_real_width,
  batch_histogram: .telemetry.batch_histogram,
  fixed_width_histogram: .telemetry.fixed_width_histogram}'
# pass: last_real_width between 2 and 8; histogram shows widths 3 and/or 8
```

### Settings
- Presence and frequency penalty stay at 0 for coding and agent work (0 is an exact no-op that preserves MTP exactness).
- Warm-prefix session bank and SSD session cache are on by default; keep them.
- Sampling: read the checkpoint's `generation_config.json` rather than copying Qwen3.8 values (temperature 1.0 contract) onto Qwen3.6.

### Exit criteria
1. Both servers answer `/v1/chat/completions` and `/v1/messages`.
2. Receipt passes for B.
3. Single-stream tok/s and depth recorded from `mtplx tune`.
4. Greedy correctness check passes on A.

<a id="s6"></a>
## 6 WP2: Qwen3.6-35B-A3B on mlx-dspark
Goal.
Two instances, because this engine cannot combine the two on hybrid models: one speculative (single stream), one batched baseline (swarm).
### Draft model
- **Instance A needs a standalone drafter.** DSpark on this target uses a separate 1.53B dense block-8 draft model, not an MTP head inside the checkpoint. mlx-dspark resolves it from the target's model name and downloads it on first run, so the launch command has no `--drafter` flag. The same drafter serves 4-bit and 8-bit targets.
- **Instance B needs none.** `--mode baseline` does not speculate.
- **Cost.** The drafter takes about 5.7 ms of each round against an 11.5 ms target step (M4 Pro), which is why the speedup on this MoE is modest. It adds a small amount of resident memory beside the target.
- **Pin it.** The drafter's repo id is not recorded in this guide Unverified. On first launch, read the resolved drafter repo and revision from the startup log or the benchmark JSON, write both into the version notes next to the launch script, and pass it explicitly with `--drafter` afterwards so a registry change cannot swap it silently.

### Published reference (M4 Pro, 4-bit target, mlx 0.32)
| Mode | Chat | Code | Math | Mean |
| --- | --- | --- | --- | --- |
| Baseline | 86.9 tok/s | 1.00× |  |  |
| DSpark, `--confidence-threshold 0.3` | 1.05× | 1.24× | 1.67× | **1.32×** (114.5 tok/s) |
| DSpark, default cap 3, no threshold |  | 1.27× |  |  |
| DFlash block 8 |  | 1.11× |  |  |
| DFlash full 16 | accepts up to 9.62 tokens on math | 0.94× (net loss) |  |  |
| Batched baseline, B=2 / 4 / 8 | aggregate vs serial | 1.30× / 1.73× / 2.11× |  |  |

Why DFlash loses despite better drafting: each extra verify row pulls in a fresh set of routed experts, so what matters is acceptance per unit of verify width. Lookup drafts are off by default for this pair for the same reason (1.27× → 1.21× with them on).
### Commands
```
pip install mlx-dspark      # mlx >= 0.32.0 installed automatically

# A. single stream: confidence threshold must be passed explicitly; do not pin --max-draft
mlx-dspark serve --model mlx-community/Qwen3.6-35B-A3B-8bit \
  --confidence-threshold 0.3 --prefix-cache-slots 4 --port 8080

# B. swarm: batched baseline (hybrids batch only without speculation)
mlx-dspark serve --model mlx-community/Qwen3.6-35B-A3B-8bit \
  --mode baseline --max-batch 8 --prefix-cache-slots 8 --port 8081

# reproducible sweep on this Mac
mlx-dspark benchmark --model mlx-community/Qwen3.6-35B-A3B-8bit --trials 3 --json
```

> 8-bit versus 4-bit is unmeasured for this MoE.
> The project's general rule (8-bit gives the best ratio) failed on its other MoE (LFM2.5-8B-A1B was a net loss at 8-bit). The drafter resolves for any quant. Run the benchmark on both and let the owner choose; default to 8-bit for quality.

### Settings
- Leave `--kv-bits` off: slightly slower at 32k, and this model's KV is small.
- Never pass `--wired-limit`: can hang macOS hard enough to need a power cycle; no measured speed gain.
- Prefix caching: v0.10.1+ stable-boundary snapshots fix the Qwen3.6 turn-2 miss caused by the pre-filled `<think>` opener. Keep it on.
- Agents: `--no-thinking` for tool loops unless reasoning is needed; the model otherwise thinks before every tool call.
- Binds `127.0.0.1` by default; add `--api-key` only if exposed.

### Verification receipt
Each response carries an
x_mlx_dspark
block: accept length, decode and end-to-end tok/s, TTFT, prefix-cache tokens. Pass for A: mean accept length and speedup in the same range as the reference table (chat near 1.0×, math clearly above).
GET /machine
reports this Mac's measured bandwidth and roofline.
### Exit criteria
1. Both instances healthy on 8080 and 8081.
2. Resolved drafter repo and revision recorded in the version notes, and instance A relaunched with it pinned via `--drafter`.
3. Benchmark JSON for 4-bit and 8-bit saved with device stamp.
4. Correctness check on A passes.

<a id="s7"></a>
## 7 WP3: Qwen3.8-27B 4-bit on mlx-serve
Goal.
A concurrent MTP backend for the dense 27B, where batched MTP has published gains.
### Preconditions
- **macOS 26.2 or later**; the bundled MLX targets that version.
- **A checkpoint with an MTP sidecar.** Without one, mlx-serve only does prompt-lookup speculation. Grounded choice: `Youssofal/Qwen3.8-27B-MTPLX-Optimized-Speed` (4-bit dynamic, 20.4 GB, 23.6 GB peak; 96.0% top-1 agreement with bf16, KL 0.012); mlx-serve states it loads MTPLX-published artifacts unmodified. `ddalcu/Qwen3.8-27B-MLX-Serve-4bit` exists but its contents are Unverified. The owner's existing affine g64 4-bit pack probably has no MTP head.
- A release after 26.9.3, or the workaround below.

### Commands
```
brew tap ddalcu/mlx-serve https://github.com/ddalcu/mlx-serve
brew install mlx-serve

mlx-serve --model ~/.mlx-serve/models/Youssofal/Qwen3.8-27B-MTPLX-Optimized-Speed \
  --serve --host 127.0.0.1 --port 11234 \
  --max-concurrent 4 --metrics --prefix-cache-disk 20GB

# only if pinned to 26.9.3 (grouped-verify crash on concurrent sampled requests, #446)
MLX_SERVE_MTP_BATCH_CORR=0 mlx-serve ...
```

### Published reference (M4 Max)
- 4 MTP streams sharing one verify: 72 → 119 tok/s aggregate.
- 4 streams at 28k context: 26 → 64 tok/s after the batched-KV copy fix.
- Grouped verify per stream: 39 vs 20 tok/s (issue #446 reporter).
- Group planner over legacy per-request MTP, 4 streams: +30% at 4k, +27% at 16k, +19% at 64k (PR #412, M5 Max, Flash-Next).

### Settings
- MTP depth: adaptive up to `--mtp-depth` 3 (default). PLD stays on; it gates itself off on novel content.
- **No DFlash2 drafter.** On 26.9.4 a DFlash2 drafter on a Qwen3.8-27B target fails at the first draft step (#454); older builds silently fell back (#224). With a drafter loaded, concurrent requests switch to the MTP head anyway.
- KV quantization: evidence conflicts (README: about −10% decode at 2–4k; latest release: 8-bit KV as fast as bf16 at long context). Leave off unless running long-context agents, then measure.
- `--max-concurrent 1` did not serialise MTP groups on 26.9.3; do not use it as an off switch.
- Host defaults to `0.0.0.0`; always pass `--host 127.0.0.1`.

### Verification receipt
mlx-serve logs per-request acceptance rate, per-round average and runtime-gate state for every speculative request;
--metrics
exposes Prometheus metrics. Pass: at concurrency 4, logs show MTP active on all four streams and no
GenerationFailed
with temperature > 0.
### Exit criteria
1. MTP sidecar detected (log line or `/v1/models` capabilities).
2. Concurrency-4 sampled run completes with zero HTTP 500s.
3. Correctness check at temperature 0 passes.

<a id="s7b"></a>
## 7b WP3b: Qwen3.8-27B and Qwen3.6-35B-A3B on Inco Splash
Goal.
Stand up Splash for both models so WP5 can test the vendor's claim that it is the fastest engine for them. It is the strongest candidate on paper: it combines batching, speculation and hybrid-aware prefix caching, and also supports structured output and images.
### Published reference (Inco, 48 GB M5 Pro, SPEED-Bench coding prompts to 32k, 1,024-token output, reasoning on, 27B at medium)
| Metric | Qwen3.8-27B on Splash | Next fastest | 35B-A3B on Splash | Next fastest |
| --- | --- | --- | --- | --- |
| Decode, short prompt | 74 tok/s | oMLX 38 | 210 tok/s | oMLX 126 |
| Decode, 32k prompt | 54 tok/s | oMLX 28 | 143 tok/s | Lily 85 |
| Prefill, 32k | 363 tok/s | uzu 313 | 2,011 tok/s | Lily 1,572 |
| TTFT, cached 32k replay | 282 ms | oMLX 2,049 ms | 123 ms | oMLX 816 ms |
| 4 concurrent, aggregate | 170 tok/s | oMLX 43 | 357 tok/s | oMLX 177 |

> What these numbers do not show.
> The comparison set was oMLX, Lily, Ollama and uzu; MTPLX, mlx-serve and mlx-dspark were not tested. The numbers are Inco's own, on M5 hardware, with no independent replication at the time of writing. Decode figures include reasoning tokens. Inco also posted 144 tok/s for the 27B on an M5 Max without stated conditions.

### Preconditions
- **macOS 26.4 or later** and an M3-or-newer chip. Check `sw_vers` first; this is stricter than mlx-serve's 26.2. The M2 Ultra host cannot run Splash.
- Splash packages only: `incoai/Qwen3.8-27B-Splash` (17.4 GB: 4-bit target, DFlash 2 draft, vision encoder, tokenizer) and `incoai/Qwen3.6-35B-A3B-Splash`. Plain MLX or Transformers checkpoints are refused.
- **4-bit only.** There is no 8-bit option, so Splash cannot fill the Optimized-Quality 8-bit role. Its quality relative to bf16 is not published; run the owner's eval set before routing agent traffic.
- The default port is 8000, which collides with MTPLX in WP1. Move one of them.

### Commands
```
brew install incoai/tap/splash
splash --help                       # confirm the port flag and ceilings before launching

# first run downloads, verifies, checks memory and tunes to this Mac
splash serve --model incoai/Qwen3.8-27B-Splash --port 8020        # port flag unverified
splash serve --model incoai/Qwen3.6-35B-A3B-Splash --port 8021    # port flag unverified

# the only settings are ceilings, for sharing the Mac with other backends:
#   --max-memory   --max-context
```

### Settings
- Reasoning follows the model default. Per request, `"reasoning_effort": "none"` turns it off, and the 27B also accepts `low`, `medium` and `xhigh`. Benchmark at medium to match the published numbers.
- Splash sets its memory budget at startup: Metal's recommended working-set limit minus weights (15 GiB for the 27B), draft (1.2 GiB) and per-token state. Other backends on the same host shrink that budget; set `--max-memory` explicitly when co-hosting.
- APIs: OpenAI Chat Completions and Responses, Anthropic Messages, streaming, tool calls, JSON Schema output, image input.

### Verification receipt
- Speculation cannot be switched off, so there is no in-engine non-speculative baseline. For correctness, compare Splash's temperature-0 output with MTPLX or mlx-serve output and report the divergence rate, not token identity (different kernels and 4-bit packs will differ).
- Concurrency: send 4 simultaneous requests and confirm aggregate tok/s clearly exceeds single-request tok/s. Engine telemetry fields are Unverified; check `--help` and the README for a health or metrics endpoint.
- Cache: replay a 32k prompt twice; the second TTFT should drop to hundreds of milliseconds.

### Exit criteria
1. Both packages serve on non-conflicting ports.
2. Cached-replay TTFT and 4-concurrent aggregate recorded on this Mac.
3. Quality spot-check against an 8-bit reference on the owner's eval set.

<a id="s8"></a>
## 8 WP4: diagnose the DFlash2 4-bit acceptance anomaly
Observation (owner's box, mlx-dspark v0.19.0,
--mode dflash
, temperature 0, ~125 tokens).
4-bit affine g64 target: accept_len 1.488, 17.0–17.3 tok/s with speculation vs 17.6–18.0 without. 8-bit target: accept ~4.0 from a single short probe on a different basis; 22–31 tok/s.
Why it is anomalous.
mlx-dspark's own published result for the same target and drafter: 4-bit accept 5.14 and 2.30× (M4 Pro); 8-bit accept 5.53 and 3.63×. An independent M5 Max run of the stock bf16 DFlash2 drafter on affine 4-bit g64 targets measured 1.84–1.87× with 88–89% per-draft acceptance. The owner's 4-bit
dense
baseline (17.6–18 tok/s) is also far below the M5 Max's 33.3 tok/s on the same pack format, so something is slowing the whole 4-bit path, not only the drafter. A quantization-aligned drafter would help little: the only published study found about +2% acceptance.
### Steps, in order
1. Clean environment per rule 2 (nothing else resident; the M5 Max author's first run was invalidated by 37 GB of co-resident models).
2. Re-measure the 8-bit pack with the identical protocol as the 4-bit.
3. Measure dense baselines for both packs directly with `mlx_lm`. If 4-bit dense stays below 8-bit dense, the fault is upstream of speculation.
4. Check context depth: at 32k, fixed cap-7 configs on this 4-bit target dropped to 0.53–0.97×, cap 3 gave 1.48×. Use short prompts and `--max-draft auto` (v0.14.0+ prices depth).
5. Diff the two packs: `config.json`, tokenizer hash, chat template, wrapper layout (`language_model.model.layers` vs `model.layers`).
6. Dump hidden states at `target_layer_ids [5, 19, 33, 47, 61]` from both packs for one prompt; cosine similarity should exceed ~0.99. Never change those layer ids; the drafter was trained on them.
7. Check greedy spec output is token-exact against dense on both packs (a GDN rollback bug would break this).
8. Cross-check with the `cfontes/qwen3.8-27b-mlx-dflash2` MLX implementation on the 4-bit pack. Splash (WP3b) is a second reference: it runs a DFlash 2 draft on a 4-bit Qwen3.8-27B target at the fastest published speeds, which further suggests the problem is specific to the mlx-dspark path on this box.
9. Only then sweep caps.

Exit.
A root cause, or a clean result that contradicts the published numbers; if the latter, write it up for upstream.
<a id="s9"></a>
## 9 WP5: comparative benchmark
Goal.
Decide, with evidence from this Mac, which backend serves the single-stream route and which serves the swarm route. Extend the existing bench repo (
~/bench-qwen36-spec
) rather than starting a new harness.
### Matrix
| Config id | Model | Engine and mode | Concurrency |
| --- | --- | --- | --- |
| A1 | 35B-A3B Balance/Speed | MTPLX solo MTP | 1 |
| A2 | 35B-A3B Speed | MTPLX `mtp_batch` throughput | 1, 2, 4, 8 |
| B1 | 35B-A3B 4-bit and 8-bit | mlx-dspark DSpark conf 0.3 | 1 |
| B2 | 35B-A3B 8-bit | mlx-dspark baseline `--max-batch 8` | 1, 2, 4, 8 |
| C1 | Qwen3.8-27B 4-bit MTP pack | mlx-serve `--max-concurrent 4` | 1, 2, 4 |
| S1 | Qwen3.8-27B Splash package (4-bit) | Splash | 1, 2, 4, 8 |
| S2 | 35B-A3B Splash package (4-bit) | Splash | 1, 2, 4, 8 |
| C0 | Same models | Each engine's non-speculative path (none exists for Splash) | 1 |

### Workloads and metrics
- Prompts: short (~1k tokens), agent-realistic (~32k), and replayed Hermes traces. Same prompt set for every config. Sampling at the agents' real settings, plus a temperature-0 run for correctness.
- Include cached-replay TTFT at 32k (Splash's strongest published claim). Record per request: TTFT, decode tok/s, end-to-end seconds, tokens generated, HTTP status, engine telemetry (accept length, batch width).
- Report per config and concurrency: p50/p95 TTFT, per-stream and aggregate tok/s, **seconds to a correct answer** (the decision metric; tok/s only explains it), error count.

### Pre-committed decision rules
1. Any config with a correctness failure or any HTTP 5xx under sampled concurrency is disqualified until fixed.
2. Any batching or speculative config without its receipt (section 5, 6, 7) is reported as unproven, not as a result.
3. Single-stream route: lowest median seconds-to-correct-answer at concurrency 1.
4. Swarm route: highest aggregate tok/s at the owner's expected concurrency, subject to a p95 TTFT ceiling the owner sets **before** the run (section 14, question 2).
5. Ties within 5% go to the engine already in the stack (lower change cost).
6. A 4-bit-only engine (Splash) can win a route only if it passes the owner's quality check against the 8-bit reference; speed alone does not qualify it for eval or agent traffic.

<a id="s10"></a>
## 10 WP6: router integration
The existing FastAPI router dispatches by model alias and by image presence, because no MLX speculative drafter runs through a vision tower. That constraint still holds for every engine here.
> Target serving topology after WP6
>
> Clients (Hermes agents, Claude Code) call a FastAPI router. The router sends image requests to mlx-vlm without a drafter, requests with response_format to a non-batch backend, single-stream text to the WP5 single-stream winner, and concurrent agent traffic to the WP5 swarm winner. Candidate backends on the M3 Ultra: MTPLX on ports 8000 and 8010, mlx-dspark on 8080 and 8081, mlx-serve on 11234, Splash on 8020 and 8021. The M2 Ultra is shown as an optional host, pending an owner decision.
>
> Clients
>
> Hermes agents, Claude Code
>
> FastAPI router
>
> alias, image presence,
>
> response_format, load
>
> Mac Studio M3 Ultra, 256 GB (all on 127.0.0.1)
>
> mlx-vlm server, no draft model
>
> image and video requests (existing)
>
> MTPLX :8000 solo MTP, :8010 mtp_batch
>
> WP1 candidate, 35B-A3B
>
> mlx-dspark :8080 DSpark, :8081 batched baseline
>
> WP2 candidate, 35B-A3B
>
> mlx-serve :11234 grouped MTP
>
> WP3 candidate, Qwen3.8-27B 4-bit
>
> mtplx serve, Qwen3.6-27B text (existing)
>
> stays until WP5 decides
>
> Splash :8020 Qwen3.8-27B, :8021 35B-A3B
>
> WP3b candidate; text, JSON Schema and images
>
> Mac Pro M2 Ultra, 96 GB: optional host, owner decision
>
> FP16 builds on M1/M2; separate bandwidth pool
>
> Solid green: existing backends. Dashed blue: candidates stood up by WP1–WP3b on new ports. Only WP5's winners get routed traffic.

### Routing rules to implement after WP5
1. Request contains an image or video part: mlx-vlm, no drafter.
2. Request sets `response_format`: any backend except MTPLX `mtp_batch` (it returns 400).
3. Prompt + max_tokens above 131,072 on the 35B-A3B: not MTPLX `mtp_batch`.
4. Otherwise route by alias to the WP5 winner for single-stream or swarm traffic. Keep one fallback alias to the existing backend.
5. If Splash wins both routes, rules 1–3 may collapse, because Splash accepts images and JSON Schema in the same batched speculative path. Do not remove the mlx-vlm route until image requests are verified on Splash on this Mac, and keep an 8-bit backend for eval traffic (Splash is 4-bit only).
Downstream consequences to flag in the PR:
health checks per backend (each exposes
/health
); separate process supervision per port; a failing grouped-verify round in mlx-serve takes down every request in that group, so the router should retry idempotent requests once on 5xx.
11
Reference: larger models discussed (not in this build)
Qwen3.8-27B checkpoints and settings (MTPLX catalog)
| Pack | Size | Fidelity vs bf16 | Use |
| --- | --- | --- | --- |
| Optimized-Quality (8-bit dynamic) | 29.4 GB, 32.7 GB peak | 99.3% top-1, KL 0.0005 | Agents, eval baselines |
| Optimized-Speed (4-bit dynamic) | 20.4 GB, 23.6 GB peak | 96.0% top-1, KL 0.012 | Coding default |
| Bare-Speed (flat 4-bit) | 16.0 GB, 17.0 GB peak | lower | Skip |

Sampling contract: temperature 1.0, top-p 0.95, top-k 20. Set reasoning effort per request (medium for routine agent turns). Avoid Ollama for this architecture (a same-box report measured ~14 tok/s at Q4_K_M). Do not quantize its KV cache; do not enable static 1M YaRN by default.
DeepSeek-V4-Flash via antirez/ds4
- Engine: ds4 only, with ds4-produced GGUFs (not Unsloth). Beta; pin a commit and run `ds4-eval --suite hard-smoke` after updates.
- Checkpoint on 256 GB: V4-Flash-0731 Q4 (~155 GB resident). Routed experts are natively FP4, so Q4 is near-lossless; Q2 (~81 GB) is the lossy tier. V4.1-Flash is Q2-only on 256 GB (Engram tables stay on disk). Vision-Exp is a separate checkpoint and does not fit beside 0731 Q4.
- Full 1M context adds ~26 GB. Think Max needs ≥384k context. Sampling temperature 1.0, top-p 1.0.
- DSpark in ds4 uses opportunistic sampling by default; pass `--mtp-exact-sampling` for any eval or A/B. A DSpark branch reports long-prompt stalls on macOS 27.
- Prefill is the agent bottleneck (58.5 tok/s at 32k on an M3 Max Q2); rely on KV snapshots and `--prefix-file`.

GLM-5.3-Flash and Qwen3.8-Flash-Next
- GLM-5.3-Flash: 320B total, 18B active. 4-bit ~178 GB (mixed 4/6-bit 179.7 GB preferred); 8-bit 346.7 GB does not fit. Stock mlx-lm lacks `glm5_next`; use Rapid-MLX 0.13.3+ (29.2 tok/s median on M3 Ultra, 4-bit) or ds4 (`--mtp`, requires `--power 100`).
- Qwen3.8-Flash-Next: 125B total, 6B active, plus a 51B n-gram embedding table. The owner's Vontra oQ4-MTP pack is 113 GB resident. ds4 keeps the n-gram table (95.37 GiB BF16) on disk beside 41.73 GiB of weights. mlx-serve's pack: ~70 GB resident, 60 tok/s serial and 78 with MTP on M4 Max, one request at a time.
- GLM 4-bit plus Flash-Next oQ4 (~293 GB) does not fit one 256 GB host. Split hosts or use ds4 for Flash-Next.

12
Failure modes
| Engine | Symptom | Cause | Fix |
| --- | --- | --- | --- |
| MTPLX | Memory creeps during long batched decode | mlx-lm reverted to released 0.31.3 (no PR #1642 fix) | Reinstall the fix commit; server checks at startup |
| MTPLX | HTTP 400 on some requests | `response_format`, vision input, or depth ≠ 1 sent to the batch lane | Router rule 2; send elsewhere |
| MTPLX | "Batching" with no gain | No multi-row cohort formed | Check `last_real_width` and histograms |
| MTPLX | Server refuses a model | Sidecar not trained against this trunk | Use official Youssofal packs or `mtplx forge` |
| mlx-dspark | Speedup near 1.0× | Chat-heavy traffic on an MoE target | Expected (1.05× on chat); use the batch instance for swarms |
| mlx-dspark | Big slowdown at long context | Wide verify re-reads KV per row | Do not pin `--max-draft`; v0.14.0+ adapts to depth |
| mlx-dspark | Speedup changes after an upgrade with no config change | Registry resolved a different drafter | Pin the drafter with `--drafter`; compare against version notes |
| mlx-dspark | macOS hard hang | `--wired-limit` | Never use it |
| mlx-serve | HTTP 500 for every request in a group | #446 grouped verify with sampled requests (26.9.3) | Upgrade, or `MLX_SERVE_MTP_BATCH_CORR=0` |
| mlx-serve | No speedup | Checkpoint has no MTP sidecar | Use an MTP-bearing pack |
| mlx-serve | Every request fails at first draft | DFlash2 drafter path (#454) | Do not load a drafter |
| mlx-serve | Reachable from the LAN | Default host `0.0.0.0` | `--host 127.0.0.1` |
| mlx-vlm | Crash on first generation with MTP drafter | #1317 on 35B-A3B MoE (0.6.2) | Serve vision without `--draft-model` |
| Any | Speeds drift between runs | Co-resident models, thermals | Rule 2 bench hygiene |
| Any | OOM or swap when co-hosting | Weights + KV over the GPU memory cap | Budget per section 3; split hosts |

13
Corrections log
Claims made earlier in the session that turned out wrong. Recorded so they are not reintroduced.
| Earlier claim | Correction | Where the analysis went wrong |
| --- | --- | --- |
| "DSpark stays dead on Metal." | Only SGLang's DSpark path rejects Metal. ds4 runs DSpark on Metal for V4 Flash; mlx-dspark runs DSpark on Qwen targets. | Generalised one engine's device gate to the whole method. |
| "No Qwen3.8 drafter exists for the bench." | DFlash2 (`incoai/Qwen3.8-27B-DFlash2`) and community DSpark heads exist. | Did not search for model-specific drafters. |
| "Use lightning-mlx for MTPLX on the 35B-A3B." | MTPLX supports the 35B-A3B natively with official packs, and refuses foreign sidecars. | Relied on a third-party bundle page instead of the MTPLX catalog. |
| "No Mac engine batches and speculates together on Qwen hybrids." | mlx-serve does (Qwen3.8-27B), and MTPLX does (35B-A3B B3/B8 lane). | Checked three engines and generalised; twice. |
| First revision of the engine matrix listed MTPLX and mlx-serve as the only engines combining batching and speculation on Qwen hybrids. | Inco Splash (launched 2026-09-17) also does, for both models in this build. | Searched only engines named in the session. |
| "Check mlx-dspark `--help`; flags unknown." | Flags are documented: `--max-draft auto`, `--confidence-threshold`, `--mode`, `--max-batch`. | Did not read the README before answering. |
| Owner statement: "Qwen3.8-27B through Inco Splash is fastest." | Plausible and the leading candidate, but not established: vendor numbers on M5 hardware, against engines other than MTPLX, mlx-serve and mlx-dspark. WP5 decides. | Not an analysis error; recorded so the claim is tested, not assumed. |
| Owner inference: "DeepSeek V4 Flash Q4 is faster than Qwen3.8-27B 8-bit." | Not established. Plausible for decode against plain Qwen, likely false against Qwen with MTP, likely false for prefill. | Bytes read per token is one input to speed, not the verdict. |

14
Unresolved questions (owner decides before build proceeds)
Expected concurrency for Hermes.
Typical and peak simultaneous requests. Decides whether the swarm route matters and which WP5 cells count.
p95 TTFT ceiling for the swarm route.
Needed before WP5 runs (decision rule 4).
Quant for the 35B-A3B.
8-bit default for quality versus 4-bit/6-bit MTPLX packs; MTPLX packs are Speed (4-bit) and Balance (6-bit), so a like-for-like 8-bit comparison across engines is not available.
Role of the M2 Ultra.
Reserve it, or host one backend to avoid bandwidth contention. ds4 on M2 Ultra is
Unverified
.
Does the 35B-A3B replace Qwen3.6-27B?
Requires an eval on Hermes tasks, not a speed test.
mlx-serve checkpoint.
MTPLX Optimized-Speed pack or
ddalcu/Qwen3.8-27B-MLX-Serve-4bit
(contents unverified).
Version pins.
Whether #446 is in a tagged mlx-serve release; whether mlx-lm PR #1642 has been released.
Two MTPLX servers side by side.
Confirm A and B in WP1 run as independent processes.
macOS version on the M3 Ultra.
Splash needs 26.4+, mlx-serve 26.2+. An OS upgrade affects every backend on the host; schedule it before WP3 and WP3b.
Is 4-bit acceptable for agent traffic?
Splash offers no 8-bit option. If 8-bit is required for Hermes, Splash can only take the latency route.
Splash port flag and telemetry.
Not confirmed from the README; resolve with
splash --help
.
Consolidation.
mlx-serve can also host ds4 and GGUF models; one process for many models is a single point of failure. Decide later, after WP5.
15
Sources
MTPLX:
README
,
concurrency modes
,
35B-A3B B8 MTP lane
,
changelog
,
35B Speed card
,
35B Balance card
mlx-dspark:
README with tables and tuning
mlx-serve:
README
,
releases
,
#446
,
#454
,
PR #412
,
Flash-Next pack
vllm-metal:
release blog
; vllm-mlx:
continuous batching guide
Inco Splash:
README
,
launch post with method and tables
,
Qwen3.8-27B package
,
LM Studio integration
mlx-vlm:
#1317
DFlash2 on MLX 4-bit targets:
M5 Max discussion
M3 Ultra 35B-A3B reference:
oMLX benchmark
; ds4:
antirez/ds4
; Qwen3.6:
Unsloth docs
Figures cited for M4 Pro, M4 Max and M5 Max are the projects' own. Treat all of them as starting points to beat on the M3 Ultra, not as expectations.
