# 图表索引

来源 `paper.pdf`（22 页）：图 9 张、表 11 张。全部裁剪拼在 `figures/_contact.png`，一次看完。

> 讲到哪张图就把那个 PNG 发给用户；讲之前自己先看一眼——caption 不会告诉你图是怎么排的。
> 裁得不对：`crop.py paper.pdf --page P --grid` 看带刻度的整页，再 `crop.py paper.pdf --page P x0 y0 x1 y1 -o figures/fig-NN.png` 重裁（坐标是页面比例 0–1）。

## 图 1 · 第 1 页 · `figures/fig-01.png`
**caption**：Figure 1: GDPval Pass@1 comparison. Agent-R2-4B im- proves the Qwen3-4B-Thinking base model by 18.6 points and surpasses several larger open-source baselines.
· label `fig:intro_gdpval_pass1` · paper.tex L18 · 源文件 `Figures/intro_gdpval_pass1.pdf` · 正文引用：§1 Introduction (L29)

## 图 2 · 第 3 页 · `figures/fig-02.png`
**caption**：Figure 2: Agent-R2 data synthesis pipeline. The framework extracts file-oriented workflow blueprints from real web-corpus evidence, retrieves and verifies public attachments, and synthesizes instructions, rubrics, and references in sandbox.
· label `fig:pipeline` · paper.tex L87 · 源文件 `Figures/pipeline.pdf` · 正文引用：§3.1 Pipeline (L94)

## 图 3 · 第 4 页 · `figures/fig-03.png`
**caption**：Figure 3: Rubric-based RL training. Agent-R2 samples multi-turn rollouts in sandbox, renders generated deliverables for MLLM-as-a-judge scoring against rubrics and references, and updates the policy with group advantages and KL regularization.
· label `fig:train` · paper.tex L117 · 源文件 `Figures/train.pdf` · 正文引用：§4.1 Training Framework (L188)

## 图 4 · 第 6 页 · `figures/fig-04.png`
**caption**：Figure 4: Model behavior and completion quality. Left: completion rate, average tool-call steps, and average tool- call errors across the base, SFT, and RL variants. Right: win/tie/loss outcomes of the RL-trained model against the SFT-only model after valid completion on GDPval, where green, orange, and gray segments indicate RL wins, ties, and SFT wins, respectively.
· label `fig:sft_rl_behavior_tooluse` · paper.tex L253 · 源文件 `Figures/rl_behavior.pdf` · 正文引用：§4.4 Analysis (L248)；§4.4 Analysis (L251)

## 图 5 · 第 6 页 · `figures/fig-05.png`
**caption**：Figure 5: Effective Steps vs. GDPval Performance. Ef- fective steps are computed as average tool-call steps minus tool-call errors. Models with more effective steps generally achieve higher GDPval Pass@1.
· label `fig:effective_steps_pass1` · paper.tex L260 · 源文件 `Figures/effective_steps_pass1.pdf` · 正文引用：§4.4 Analysis (L279)；§B.5 Why Effective Steps Decrease after RL (L543)

## 图 6 · 第 7 页 · `figures/fig-06.png`
**caption**：Figure 6: Case study of shortcut behavior in materials-test report generation. The base model and Gemini-2.5-Pro produce flawed reports from incomplete or invalid spreadsheet evidence, whereas Agent-R2-4B recovers from parsing and execution errors, computes the required values, and verifies the generated plots in the final PDF deliverable.
· label `fig:case_study` · paper.tex L268 · 源文件 `Figures/case_study.pdf` · 正文引用：§4.4 Analysis (L302)

## 图 7 · 第 10 页 · `figures/fig-07.png`
**caption**：Figure 7: Training reward during reinforcement learning.
· paper.tex L405 · 源文件 `Figures/training_reward.pdf`（2026-12-08 改用源 PDF 300 DPI 渲染，原为整页兜底图）· 正文引用：§A.2.2 Training Details (L389)

## 图 8 · 第 10 页 · `figures/fig-08.png`
**caption**：Figure 8: Cosine similarity across synthesis stages.
· label `fig:embedding_similarity` · paper.tex L416 · 源文件 `Figures/embedding_similarity.pdf`（2026-12-08 改为仅嵌入本图，原误含图 7+图 8 两张）· 正文引用：§A.2.2 Training Details (L389)；§E.2 Semantic Similarity Across Synthesis Stages (L610)

## 图 9 · 第 11 页 · `figures/fig-09.png`
**caption**：Figure 9: Synthesized task statistics: attachments per task, rubric items per task, and expert-trajectory length.
· label `tab:attachment_profile, fig:data_statistics` · paper.tex L433 · 源文件 `Figures/statistics.pdf` · 正文引用：§3.2 Statistics (L136)

## 表 1 · 第 5 页 · `figures/tab-01.png`
**caption**：Table 1: Main results on GDPval. Pass@k allows up to k attempts and scores the first attempt that produces a deliverable; results are reported for office, non-office, and full subsets. Agent-R2-4B consistently improves over its base and SFT variants and outperforms several larger open-source baselines on the full set.
· label `tab:main_gdpval_results` · paper.tex L144 · 正文引用：§4.3 Main Results (L217)；§A.2.3 Evaluation Protocol (L431)；§B.1 Judge Stability across Repeats and Judge (L469)

## 表 2 · 第 5 页 · `figures/tab-02.png`
**caption**：Table 2: OOD results on OfficeQA. Pass@k measures whether at least one of k attempts yields a correct answer (k = 1, 3). Agent-R2-4B outperforms Qwen3-235B-A22B- Thinking-2507.
· label `tab:officeqa` · paper.tex L219 · 正文引用：§4.3 Main Results (L240)；§A.2.3 Evaluation Protocol (L431)

## 表 3 · 第 7 页 · `figures/tab-03.png`
**caption**：Table 3: Direct evidence on shortcut behavior on GDPval. All values are percentages: re-checking and placeholder rates are measured over eligible tasks, bypass and fix rates over the corresponding error episodes, and numeric traceability as the mean per-task share of traceable numbers.
· label `tab:shortcut_stats` · paper.tex L282 · 正文引用：§4.4 Analysis (L281)

## 表 4 · 第 7 页 · `figures/tab-04.png`
**caption**：Table 4: Ablation of real files and rubric rewards on GDP- val. SFT models use matched real-file or synthetic-file tasks. RL variants use or omit rubric rewards, starting from the same SFT model.
· label `tab:ablation` · paper.tex L307 · 正文引用：§4.5 Ablation Studies (L325)；§4.5 Ablation Studies (L326)

## 表 5 · 第 10 页 · `figures/tab-05.png`
**caption**：Table 5: Auxiliary vision models used for text-only solvers in GDPval evaluation.
· label `tab:solver_vision_models` · paper.tex L359 · 正文引用：§A.1 Model Configuration (L350)；§A.2.3 Evaluation Protocol (L431)

## 表 6 · 第 10 页 · `figures/tab-06.png`
**caption**：Table 6: Hyperparameters used for reinforcement learning.
· label `tab:rl_training_hyperparameters` · paper.tex L396 · 正文引用：§A.2.2 Training Details (L389)（2026-12-08 补裁）

## 表 7 · 第 11 页 · `figures/tab-07.png`
**caption**：Table 7: Attachment statistics. Counts and complexity statistics for the four major office-oriented attachment types.
· label `tab:attachment_profile` · paper.tex L438 · 源文件 `Figures/training_reward.pdf`、`Figures/embedding_similarity.pdf` · 正文引用：§3.2 Statistics (L136)

## 表 8 · 第 10 页 · `figures/tab-08.png`
**caption**：Table 8: GDPval Pass@1 range over three independent eval- uations by each judge model.
· label `tab:judge_stability` · paper.tex L471 · 正文引用：§B.1 Judge Stability across Repeats and Judge (L469)

## 表 9 · 第 11 页 · `figures/tab-09.png`
**caption**：Table 9: Data scaling of SFT on 100 held-out synthesized tasks and on GDPval.
· label `tab:data_scaling` · paper.tex L499 · 正文引用：§B.2 Data Scaling (L490)（2026-12-08 补裁）

## 表 10 · 第 11 页 · `figures/tab-10.png`
**caption**：Table 10: Separating the effect of additional data from the RL stage.
· label `tab:ablation_rl_vs_data` · paper.tex L517 · 正文引用：§B.3 Additional Data versus the RL Stage (L513)

## 表 11 · 第 11 页 · `figures/tab-11.png`
**caption**：Table 11: Decomposition of effective steps on GDPval from SFT to RL.
· label `tab:effective_step_breakdown` · paper.tex L545 · 正文引用：§B.5 Why Effective Steps Decrease after RL (L543)
