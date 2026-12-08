# 图表索引

来源 `paper.pdf`（78 页）：图 31 张、表 3 张。全部裁剪拼在 `figures/_contact.png`，一次看完。

> 讲到哪张图就把那个 PNG 发给用户；讲之前自己先看一眼——caption 不会告诉你图是怎么排的。
> 裁得不对：`crop.py paper.pdf --page P --grid` 看带刻度的整页，再 `crop.py paper.pdf --page P x0 y0 x1 y1 -o figures/fig-NN.png` 重裁（坐标是页面比例 0–1）。

## 图 1 · 第 1 页 · `figures/fig-01.png`
**caption**：Figure 1 | Overview of MiniMax-M4 agentic performance and serving efficiency. (a) M4 sets a new open-weight state of the art across six core agentic benchmarks, closely approaching fron- tier proprietary models and surpassing them in certain domains. (b) Our architecture enables the 2.7T M4 on Huawei Ascend 950DT to match smaller peer models on NVIDIA’s flagship GPUs. With 0.50× GB300’s HBM capacity/bandwidth and 0.13× its FP4 peak computation (inset), M4 reaches 1,589 tps/chip at 100 tps/user, matching GB300 peers and beating all GB200 baselines2.

## 图 2 · 第 4 页 · `figures/fig-02.png`
**caption**：Figure 2 | Overview of MiniMax-M4 post-training and RL scaling. Left: Built upon model–system– hardware co-design, post-training scales out 28 domain-specialized RL experts across multiple do- mains and scales in via multi-teacher on-policy distillation (MOPD) into a single model with frontier coding and agency at low latency and high throughput. Right: Scaling up RL compute from small- to large-scale regimes yields non-saturating gains on the Composite Benchmark Index, with ongoing training (dashed arrow and shaded band) projecting continued scaling into the unexplored compute regime.

## 图 3 · 第 5 页 · `figures/fig-03.png`
**caption**：Figure 3 | Overview of M4 architecture. Text embeddings and MiniMax ViT features are processed by stacked MSA2 and MoE layers. For 𝑛≥2, the Main Branch performs sparse attention on 𝑥𝑛, while the lookahead Index Branch uses 𝑥′ The MoE router combines shared and routed experts, routing each text token to its selected experts and applying block-wise expert-choice routing to visual tokens.

## 图 4 · 第 7 页 · `figures/fig-04.png`
**caption**：Figure 4 | Vision pathway of M4. Images and video frames are resized to multiples of 28 pixels, grouped into 2×14×14 spatio-temporal patches, encoded by a 32-layer ViT with 3D RoPE, projected and merged 2 × 2 into language-model tokens, and interleaved with text.

## 图 5 · 第 10 页 · `figures/fig-05.png`
**caption**：Figure 5 | Left: the M4 schedule maps singular values as small as 10−5 close to 1. Right: precision around one is similar for all three schedules under TF32.

## 图 6 · 第 12 页 · `figures/fig-06.png`
**caption**：Figure 6 | Relative sparse attention kernel TFLOP/s for QSA, GLM DSA, DeepSeek-V4-Pro Compressed Sparse Attention (CSA), MSA, and MSA2 (MSA = 1×). Left: BF16 training. Right: FP8 prefill and decode.

## 图 7 · 第 15 页 · `figures/fig-07.png`
**caption**：Figure 7 | Overview of our training scheduler. (a) Interleaved combined-1F1B pipeline schedule for one training step with PP = 4, VPP = 2, and 8 micro-batches, where numbers denote micro-batch IDs. (b) Detailed view of the boxed forward-and-backward (F&B) segment, illustrating the UltraEP replica operations and computation–communication overlap.

## 图 8 · 第 16 页 · `figures/fig-08.png`
**caption**：Figure 8 | Three-tier load balancing for the vision encoder, following one example through all tiers: DP-level sample reassignment, image-level LPT placement, and token-level ViT-CP for tail inputs. Each tier starts from the result of the previous one. Dashed lines mark the average load per rank. One bar per rank; each block is one input, labeled by its sample.

## 图 9 · 第 17 页 · `figures/fig-09.png`
**caption**：Figure 9 | Communication–computation overlap within MSA2 in the forward and backward passes.

## 图 10 · 第 18 页 · `figures/fig-10.png`
**caption**：Figure 10 | KL backward prefetch enables computation–communication overlap in 1F1B scheduling; timings are schematic, and dashed boxes mark exposed waits.

## 图 11 · 第 21 页 · `figures/fig-11.png`
**caption**：Figure 11 | MFlashKV execution timeline. The lookahead indexer selects blocks for layer 𝑛during layer 𝑛−2. Separate I/O submission and completion kernels overlap asynchronous SSD reads with intervening computation, making selected KV available before attention consumes it. No I/O polling kernel remains resident while reads are in flight.

## 图 12 · 第 24 页 · `figures/fig-12.png`
**caption**：Figure 12 | Relative FFN and INT8 combine costs across EP widths. (a) Increasing EP width reduces the FFN–combine crossover load and stage time. (b) Expressing load per expert and dividing stage time by the local expert count reveal a common communication-limited crossover, before the FFN reaches its compute roofline. Wider EP thus shortens the stage time without increasing the useful per-expert token limit. Axes are normalized within each panel; absolute token counts and latency scales are omitted. Curves are analytical estimates using the fused activation-traffic accounting in Equation 19, rather than measurements.

## 图 13 · 第 26 页 · `figures/fig-13.png`
**caption**：Figure 13 | Decoding timeline of the persistent kernel chain, illustrated for single-request decoding (𝐵= 1). From layer 2 on, each layer is two persistent kernels per GPU (outlined), chained by early kernel launch; hand-offs across GPUs are epoch-tagged records pushed into peer-mapped GPU memory (within a GPU also release/acquire counters and per-token stamps), and the tensor-parallel all-reduces (hatched boxes marked AR) run inside the kernels. Rank0 serves the Index Branch: in the kernels of layer 𝑛it scores and selects the blocks of layer 𝑛+1 from 𝒙′ to other ranks, whose attention kernel of layer 𝑛+1 prefetches exactly the selected KV blocks while its consumers normalize and project.

## 图 14 · 第 31 页 · `figures/fig-14.png`
**caption**：Figure 14 | Overview of the MSynth RL task synthesis system. Left (Coverage): Four agentic domains (Coding, Cowork, Computer Use, and Cybersecurity) are standardized in Harbor format as (Query, World, Verifier) triplets. Center (Synthesize): A broad Standard Pipeline mines real-world scenarios, while three Targeted Pipelines synthesize tasks from weak categories, de-identified on- line failure patterns, and opt-in internal workspace snapshots. Right (Refine): All candidates pass through Mill, a context-isolated Author →Solver →Reviewer loop that reduces false negatives (FN) and false positives (FP) before promotion to the RL training pool. A continuous feedback loop routes newly observed failure signals back into the targeted pipelines.

## 图 15 · 第 32 页 · `figures/fig-15.png`
**caption**：Figure 15 | Detailed workflow of the Mill refinement loop. Mill holds the problem statement (instruction.md) and base image (environment/) fixed while refining the verifier (tests/) and proof artifacts (traps/, alternatives/) across four automated stages. (1) Requirement- Driven Authoring builds a blind alternative before aligning tests and crafting single-requirement traps. (2) Mechanical Validation runs an agent-free gate checking reference reproducibility, no-op failure, trap rejection (false positives, FP ↓), and alternative acceptance (false negatives, FN ↓), triggering in-attempt repair on mismatch. (3) Blind Rollout Review audits verifier-blind Solver rollouts with an isolated Reviewer to grade each trial as correct, FN, or FP. (4) State-Controlled Iteration routes bounded attempts into clean, usable, disputed, or unsolvable outcomes to promote verified tasks or discard unrecoverable ones.

## 图 16 · 第 38 页 · `figures/fig-16.png`
**caption**：Figure 16 | Joint reasoning and turn penalties improve the performance–efficiency trade-off. (a)–(d) are five-effort training means from a shared checkpoint. Relative to the length penalty alone, the joint penalty reaches a higher training reward (a), sharply reduces the number of interaction turns (b), and finishes with about 20% fewer total response tokens (c), while increasing the number of tokens produced in each turn (d). (e) and (f) show the corresponding DeepSWE v1.1 Pareto frontiers on mini-SWE-agent and OpenCode. At every effort level, the joint penalty attains a higher pass rate with about 20% fewer output tokens.

## 图 17 · 第 39 页 · `figures/fig-17.png`
**caption**：Figure 17 | RL training across domains. Solid lines show the benchmark score, while dashed lines show output length as a function of cumulative RL steps. The disconnected colored segments repre- sent successive training stages separated by changes in the task mixture or training strategy. Early- stage training focuses on scaling performance without penalizing output length or the number of turns. Length and turn penalties are introduced in the middle and later stages to curb further growth in output length, or reduce it, while performance continues to improve.

## 图 18 · 第 41 页 · `figures/fig-18.png`
**caption**：Figure 18 | Mean expert–student log-probability gap during MOPD under different Muon momentum coefficients 𝛽. A large momentum (𝛽= 0.95) causes a sharp early drop and converges to a worse plateau, whereas 𝛽= 0.80 recovers rapidly and reaches a much smaller steady-state gap. Reducing 𝛽further to 0.50 brings no additional gain in the final plateau.

## 图 19 · 第 43 页 · `figures/fig-19.png`
**caption**：Figure 19 | Staged horizon expansion versus full-length MOPD on three representative benchmarks: DeepSWE v1.1, ProgramBench, and AutomationBench. Vertical dotted lines mark horizon expan- sions, and horizontal dash-dotted lines indicate domain expert performance. Staged expansion closes most of the gap during the initial prefix stage and approaches or slightly exceeds the expert ceiling using only a fraction of the GPU hours required by full-length training.

## 图 20 · 第 44 页 · `figures/fig-20.png`
**caption**：Figure 20 | Overall architecture of Forge. Rollout and Trainer colocate on a shared accelerator pool orchestrated by the RL Scheduler, with Encode–Prefill–Decode (EPD) disaggregation, switchable P/D instances, and a low-latency Fast MegaEngine tier on the rollout side, alongside time-multiplexed Expert Nodes for OPD. Checkpoint Service, a distributed Storage Pool, and a Standby Node Pool form a unified weight, state, and cache plane, while AFlow decouples external agent harnesses and sandboxes behind the Inference Gateway.

## 图 21 · 第 45 页 · `figures/fig-21.png`
**caption**：Figure 21 | Execution timeline across one RL iteration. Student rollout and trainer nodes transi- tion from an all-prefill reprefill opening to workload-aware P/D hot-switching with proactive Fast MegaEngine routing, followed by a semi-asynchronous tail overlapped with policy training and weight synchronization (WS). Under OPD (top), Expert Nodes score completed trajectories in paral- lel with rollout and host Fast MegaEngine instances for residual student stragglers during the training window.

## 图 22 · 第 46 页 · `figures/fig-22.png`
**caption**：Figure 22 | Coordinated predictive rollout scheduling between AFlow and the Forge RL Scheduler. AFlow tracks all active sessions in a Global Session Table and forecasts tool-return waves and remain- ing trajectory turns/tokens via a Unified Trajectory Predictor; the RL Scheduler consumes these live states and forecasts to drive proactive P/D role switching and early top-𝐾long-tail routing to Fast MegaEngine.

## 图 23 · 第 48 页 · `figures/fig-23.png`
**caption**：Figure 23 | Per-instance scoring throughput without and with expert hot-switching. (a) Without expert switching, dedicating one instance per expert leaves instances 2–4 largely underutilized or idle under skewed domain traffic. (b) With low-overhead expert switching, a shared instance time- multiplexes multiple experts to sustain high scoring throughput.

## 图 24 · 第 49 页 · `figures/fig-24.png`
**caption**：Figure 24 | Delta-based expert hot-switching for MOPD. (a) Normal mode: per-instance max-queue scheduling and parallel shard loading from Checkpoint Service. (b) Blocking mode: preemptive switching to the expert holding up the head-of-window trajectory under Windowed FIFO.

## 图 25 · 第 50 页 · `figures/fig-25.png`
**caption**：Figure 25 | Tree-MSA prefix-shared tree training and capacity-aware packing. (a) Merging multi-turn calls of a trajectory into a prefix tree eliminates redundant prefix recomputation across branches under tree attention. (b) Under a fixed sequence-row capacity 𝑀, main-path-first packing avoids the cross-row deep-prefix replication incurred by insertion-order packing and preserves contiguous free capacity for other trees.

## 图 26 · 第 51 页 · `figures/fig-26.png`
**caption**：Figure 26 | Rollout-driven EPLB across training and rollout. Per-token routing statistics recorded in step 𝑛−1 rollout guide (1) mini-batch cross-node Expert Shuffle and (2) per-layer intra-node temporary-buffer Expert Duplication during step 𝑛−1 training, as well as (3) static cross-node resi- dent expert and replica placement upon weight synchronization into step 𝑛rollout.

## 图 27 · 第 52 页 · `figures/fig-27.png`
**caption**：Figure 27 | Expected acceptance length (EAL, including the bonus token) of DSpark over RL training steps on a coding RL task under a frozen draft model, joint training without Rollout Anchor Replay (RAR), and joint training with RAR.

## 图 28 · 第 56 页 · `figures/fig-28.png`
**caption**：Figure 28 | Score versus output length across the five reasoning effort levels (low, medium, high, xhigh, and max) on Code++ (internal), OSWorld V2.1, and Frontier Finance. Each effort level occupies a distinct operating point: on all three benchmarks, both output length and score increase monotonically from low to max, so higher levels consistently spend more tokens and achieve higher scores. Moving from low to max improves the score by 18.3, 10.6, and 7.4 points at 1.5×, 1.9×, and 5.7× the output tokens, respectively, allowing users to trade inference compute for performance in predictable steps.

## 图 29 · 第 58 页 · `figures/fig-29.png`
**caption**：Figure 29 | Stone arch and Jacquard loom. The film frames show timber support before closure, the crown joint, and the opening after support removal (A–C). The browser views show the loom, the card that selects the warp threads, and the resulting interlacing (D–F).

## 图 30 · 第 59 页 · `figures/fig-30.png`
**caption**：Figure 30 | Grey Tide’s quay and warehouse (A–B). The ski route on survey contours and in the game (C–D). Elevation profiles and residuals at matching route positions (E).

## 图 31 · 第 60 页 · `figures/fig-31.png`
**caption**：Figure 31 | Marina Bay in the Cycles finale (A), on the working map (B), and across the Canvas-to-CSS wipe (C). Map data © OpenStreetMap contributors. In the bogie film, the spring traces accompany the three axles crossing the joint (D). Close-ups show the leading wheel at the joint (E) and on the curve (F).

## 表 1 · 第 35 页 · `figures/tab-01.png`
**caption**：Table 1 | Overview of our domain-specialized expert portfolio, comprising 28 specialized experts across 7+ domains.

## 表 2 · 第 55 页 · `figures/tab-02.png`
**caption**：Table 2 | Benchmark results across five capability domains.

## 表 3 · 第 77 页 · `figures/tab-03.png`
**caption**：Table 3 | Coefficients of the 10-step Newton–Schulz schedule used in M4.
