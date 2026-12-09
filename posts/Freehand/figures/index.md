# 图表索引

来源 `paper.pdf`（31 页）：图 7 张、表 15 张。全部裁剪拼在 `figures/_contact.png`，一次看完。

> 讲到哪张图就把那个 PNG 发给用户；讲之前自己先看一眼——caption 不会告诉你图是怎么排的。
> 裁得不对：`crop.py paper.pdf --page P --grid` 看带刻度的整页，再 `crop.py paper.pdf --page P x0 y0 x1 y1 -o figures/fig-NN.png` 重裁（坐标是页面比例 0–1）。

## 图 1 · 第 1 页 · `figures/fig-01.png`
**caption**：Figure 1 Performance and cost of mainstream harnesses and Freehand. Five-benchmark mean score vs. per-task cost (log scale). All baselines lie in the shaded region bounded by dashed lines from Freehand (costlier and lower-scoring); Freehand achieves the highest score and lowest cost in all 11 settings (Table 2).
· label `fig:teaser` · paper.tex L36 · 源文件 `figures/fig1_teaser.pdf` · 正文引用：§1 Introduction (L67)

## 图 2 · 第 2 页 · `figures/fig-02.png`
**caption**：Figure 2 Architecture comparison between mainstream harnesses and Freehand. Mainstream harnesses wrap the model in behavioral rules, runtime reminders, preset tool suites, and threshold auto-compaction, whereas Freehand exposes only a ∼200-word runtime description, a single bash interface, and runtime context self-management.
· label `fig:method` · paper.tex L44 · 源文件 `figures/fig2_method.pdf` · 正文引用：§1 Introduction (L65)；§3 \method (L120)

## 图 3 · 第 7 页 · `figures/fig-03.png`
**caption**：Figure 3 Average performance across the ten GPT-6-astra and Claude Opus 5.5 settings. Mean score, per-task cost, and normalized net runtime of each harness across five benchmarks and two models (per- setting results in Table 2; runtime normalization and controlled validation in Appendix H; the score axis starts at 50).
· label `fig:means` · paper.tex L143 · 源文件 `figures/fig_means.pdf` · 正文引用：§4.2 Main Results (L150)；§H Normalized Runtime Accounting and Contro (L879)

## 图 4 · 第 9 页 · `figures/fig-04.png`
**caption**：Figure 4 Controlled factor ablations inside the Freehand loop on Agents’ Last Exam and Terminal- Bench 4 (GPT-6-astra). Across (a) Agents’ Last Exam (3 rounds) and (b) Terminal-Bench 4 (5 rounds, alongside mini-swe-agent and native Codex), removing context self-management raises per-task cost at unchanged accuracy, whereas restoring Codex’s prompt and specialized tools lowers accuracy while sharply inflating cost.
· label `fig:ablation` · paper.tex L249 · 源文件 `figures/fig2_ablation.pdf` · 正文引用：§5.2 Controlled Ablations and Scale Compariso (L266)

## 图 5 · 第 10 页 · `figures/fig-05.png`
**caption**：Figure 5 From crutch to cage on Terminal-Bench 4. Across three lower-tier models (left), each first- party harness outscores Freehand by 5.1–6.7 pp; across three frontier models (right), the order reverses completely (5-round means).
· label `fig:scale` · paper.tex L274 · 源文件 `figures/fig_scale.pdf` · 正文引用：§5.2 Controlled Ablations and Scale Compariso (L282)；§E Controlled Ablations and Lower-Tier Scal (L576)

## 图 6 · 第 11 页 · `figures/fig-06.png`
**caption**：Figure 6 Cross-benchmark context self-management distribution and per-turn memory trajectories. (a) Share of Freehand tasks invoking transcript.json editing (bars), scaling monotonically with task horizon across text/CLI benchmarks without prompt rules on when to prune, and reaching 78–92% on GUI OSWorld 2.1 where models also insert and prune screenshots directly via transcript.json (×N: mean edits per edited task). (b) Paired context trajectories on TB-Science microarch-modeling (GPT-6-astra), contrasting Codex’s monotonic context growth (241.6K) against Freehand’s six subtask-boundary resets (48.7K peak).
· label `fig:dynamics` · paper.tex L287 · 源文件 `figures/fig4_dynamics.pdf` · 正文引用：§5.3 Trajectory-Level Behavioral Dynamics (L297)

## 图 7 · 第 12 页 · `figures/fig-07.png`
**caption**：Figure 7 Trajectory case studies of three harness-preset bottlenecks. (a, b) Specialized tools: Codex spends a separate tool call on every action, screen capture, and image view, whereas Freehand batches them into model-written scripts that also prune stale screenshots; OpenCode’s read tool loads an entire PDF that every later call re-sends, whereas Freehand greps the converted text. (c) Fixed limits: a hardcoded 30 s timeout forces mini-swe-agent into 334 polling steps, whereas Freehand sets its own timeouts. (d) Heavy prompts: swapping in Codex’s prompt alone triggers false refusals of a benign task. Panels (a–c) show single runs; coin stacks are to scale within each pair.
· label `fig:cases` · paper.tex L303 · 源文件 `figures/fig5_cases.pdf` · 正文引用：§5.4 Qualitative Case Studies (L310)；§5.4 Qualitative Case Studies (L316)

## 表 1 · 第 4 页 · `figures/tab-01.png`
**caption**：Table 1 Audited task-execution mechanisms across representative agent harnesses. Static call-path and isolated-request audit (Appendix A); static prefix sums default instructions and enabled built-in tool schemas, and A1 lists illustrative rules. Freehand leaves all three axes to the model.
· label `tab:anatomy` · paper.tex L82 · 正文引用：§2 How Harnesses Shape Agents (L79)；§2 How Harnesses Shape Agents (L109)；§5.1 Sources of Cost Reduction (L256)；§5.1 Sources of Cost Reduction (L259)；§A Nine-Harness Mechanism Audit (L356)

## 表 2 · 第 8 页 · `figures/tab-02.png`
**caption**：Table 2 Main evaluation across five benchmarks and three frontier model families (high reasoning effort). Mean official score (%), per-task cost ($), and normalized net agent runtime (minutes; Appendix H) across evaluation rounds (per-round means ± SD in Table 5).
· label `tab:main` · paper.tex L153 · 正文引用：正文开头 (L40)；§1 Introduction (L67)；§4.2 Main Results (L146)；§4.2 Main Results (L150)；§5.1 Sources of Cost Reduction (L256)；§D Complete Per-Round Results (L458)

## 表 3 · 第 17 页 · `figures/tab-03.png`
**caption**：Table 3 Architectural summary of the nine audited harnesses. Evaluated versions in Section 4 are listed separately in Table 4.
· label `tab:audit_prov` · paper.tex L358 · 正文引用：§A Nine-Harness Mechanism Audit (L356)

## 表 4 · 第 20 页 · `figures/tab-04.png`
**caption**：Table 4 Benchmarks, task counts, and pinned harness versions across evaluations.
· label `tab:eval_versions` · paper.tex L428 · 正文引用：§A Nine-Harness Mechanism Audit (L360)；§C Experimental Setup, Pinned Versions, and (L426)；§H.2 Controlled 5-Way Lockstep Validation (L903)

## 表 5 · 第 21 页 · `figures/tab-05.png`
**caption**：Table 5 Per-round official scores (%), costs ($), normalized net runtimes (min; Appendix H), and mean input tokens (M) across evaluation rounds.
· label `tab:all_rounds` · paper.tex L460 · 正文引用：§4.1 Experimental Setup (L138)；§4.2 Main Results (L155)；§5.1 Sources of Cost Reduction (L256)；§5.1 Sources of Cost Reduction (L259)；§D Complete Per-Round Results (L458)

## 表 6 · 第 22 页 · `figures/tab-06.png`
**caption**：Table 6 Controlled factor ablations on Terminal-Bench 4 and Agents’ Last Exam (GPT-6-astra). Runtimes report normalized net agent time (Appendix H).
· label `tab:ablation_full` · paper.tex L550 · 正文引用：§D Complete Per-Round Results (L458)；§G Statistical Significance Analysis (L645)；§G.4 Controlled Ablations and the Crutch-to-C (L806)

## 表 7 · 第 22 页 · `figures/tab-07.png`
**caption**：Table 7 Lower-tier models on Terminal-Bench 4 (63 tasks, 5 rounds). Mean ± SD score, per-task cost, normalized net runtime (Appendix H), mean input tokens, and per-round official scores (GPT-6 Sol and Claude Sonnet 5.5 at high reasoning effort; DeepSeek V4.1 Flash runs on a self-hosted deployment with DeepSeek Harness 0.2.2rc2, so API cost is omitted and paired 5-round mean runtime is reported). These 30 lower-tier rounds are evaluated separately from the 191 frontier evaluation rounds.
· label `tab:scale` · paper.tex L578 · 正文引用：§5.2 Controlled Ablations and Scale Compariso (L282)；§E Controlled Ablations and Lower-Tier Scal (L576)；§G Statistical Significance Analysis (L645)；§G.4 Controlled Ablations and the Crutch-to-C (L806)；§G.4 Controlled Ablations and the Crutch-to-C (L813)

## 表 8 · 第 23 页 · `figures/tab-08.png`
**caption**：Table 8 Context self-management statistics in Freehand across all five benchmarks (measured over one complete evaluation round per setting). On OSWorld 2.1, transcript.json edits include both attaching cropped screenshots for visual inspection and pruning stale images.
· label `tab:ctx_stats` · paper.tex L608 · 正文引用：§F Extended Trajectory Statistics and Case  (L606)

## 表 9 · 第 26 页（未裁出，需要时手动裁）
**caption**：Table 9 Stratified cross-benchmark significance tests of aggregate frontier claims. Macro ∆weights every setting equally (matching Section 4.2); Micro ∆weights settings by task count N. Cost red. denotes reduction in aggregate mean per-task cost 1 −¯cF 46.4%, 47.4%, 35.0%, 23.1%, 55.9%, and 32.9%, respectively, all p < 0.001). CIs from stratified two- level paired cluster bootstrap (20,000 replicates); two-sided p-values from stratified task-level sign-flip permutation (50,000 replicates). Macro ∆t uses normalized runtimes (Appendix H). ∗Adversarially selects the highest-scoring baseline in each setting. ‡Includes cell-level aligned OSWorld 2.1 DeepSeek Harness averages.
· label `tab:sig_agg` · paper.tex L679 · 正文引用：§G.2 Cross-Benchmark Aggregate Significance a (L675)

## 表 10 · 第 26 页 · `figures/tab-10.png`
**caption**：Table 10 Leave-one-benchmark-out sensitivity for Freehand vs. first-party harnesses (macro-averaged over remaining settings). Both accuracy gains (+4.80 to +5.52 pp) and cost reductions (40.0%–54.2% mean cost; 44.3%–48.5% avg-setting) remain highly significant (p < 0.001) regardless of which benchmark is excluded.
· label `tab:sig_lobo` · paper.tex L701 · 正文引用：§G.2 Cross-Benchmark Aggregate Significance a (L677)

## 表 11 · 第 27 页 · `figures/tab-11.png`
**caption**：Table 11 Complete task-level paired significance tests for all 42 Freehand-versus-baseline comparisons in Table 2. †First-party harness. ∆: Freehand minus baseline score (pp); 95% CI via two-level cluster bootstrap (20,000 replicates); p: two-sided paired sign-flip permutation (50,000 replicates); pHolm: Holm– Bonferroni adjusted over all 42 score comparisons (bold indicates pHolm < 0.05). W/T/L: tasks where Freehand’s round-averaged score is higher/equal/lower. Cost R = ¯cF /¯cB (< 1: Freehand cheaper; bold indicates Holm-adjusted pcost < 0.05 over all 42 cost tests); pcost/pWilc reports sign-flip permutation and Wilcoxon signed-rank p-values on task cost differences. ∆t: normalized net runtime difference in minutes (Appendix H; bold indicates Freehand faster with p < 0.05; ‡cell-level aligned difference, raw task-level p < 0.001).
· label `tab:sig_main` · paper.tex L735 · 正文引用：§G.3 Complete Per-Setting Pairwise Comparison (L724)；§G.4 Controlled Ablations and the Crutch-to-C (L824)

## 表 12 · 第 28 页 · `figures/tab-12.png`
**caption**：Table 12 Task-level paired significance tests for controlled ablations (GPT-6-astra) and registered lower-tier models on Terminal-Bench 4. ∆: first-named minus second-named score (pp). The 90% bootstrap CI provides the TOST equivalence check (equivalence at a ±3 pp margin holds when the 90% CI lies inside [−3, +3]). Cost R: first-named divided by second-named mean per-task cost. Procedures as in Table 11.
· label `tab:sig_ablation` · paper.tex L822 · 正文引用：§G.4 Controlled Ablations and the Crutch-to-C (L806)；§G.4 Controlled Ablations and the Crutch-to-C (L808)

## 表 13 · 第 29 页 · `figures/tab-13.png`
**caption**：Table 13 Direct crutch-to-cage capability × harness interaction tests (difference-in-differences) on Terminal- Bench 4 (63 paired tasks, 5 rounds per arm). Each row tests δi = (¯sFH against zero. 95% CIs from two-level cluster bootstrap (20,000 replicates); pperm from two-sided paired sign-flip permutation (50,000 replicates); pHolm,2 adjusts across the two individual families; pt and pWilc give paired t-test and Wilcoxon signed-rank cross-checks.
· label `tab:sig_did` · paper.tex L845 · 正文引用：§G.4 Controlled Ablations and the Crutch-to-C (L806)；§G.4 Controlled Ablations and the Crutch-to-C (L812)；§G.4 Controlled Ablations and the Crutch-to-C (L815)

## 表 14 · 第 31 页 · `figures/tab-14.png`
**caption**：Table 14 Controlled 5-way lockstep validation summary across all five benchmarks. All five harnesses run concurrently on identical/homogeneous hardware, identical API endpoints, and the same time window over the common task set completed normally across both models (GPT-6-astra and Claude Opus 5.5, high effort) and all five harnesses (44 tasks: 20 AutomationBench, 9 ALE, 9 OSWorld 2.1, 4 TB4, 2 TB-Science; 440 trials total). Values are equal-weight macro averages across all 10 benchmark–model cells.
· label `tab:lockstep_summary` · paper.tex L910 · 正文引用：§H.2 Controlled 5-Way Lockstep Validation (L908)

## 表 15 · 第 31 页 · `figures/tab-15.png`
**caption**：Table 15 Per-setting controlled 5-way lockstep runtimes (strict common-task subset). Entries report mean net agent execution time in minutes and relative ratio vs. Freehand in parentheses; bold denotes the fastest harness per row. Across all 10 cells, Freehand achieves the lowest macro-average runtime and relative ratio, closely matching the normalized main-paper hierarchy.
· label `tab:lockstep_detail` · paper.tex L929 · 正文引用：§H.2 Controlled 5-Way Lockstep Validation (L908)
