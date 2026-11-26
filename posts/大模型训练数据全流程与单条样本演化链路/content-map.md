# 大模型训练数据内容地图

本文档是三篇式 Markdown 与交互式 HTML 的共同命名和关系来源。正文、表格、代码、引用和图中的阶段/对象/指标必须使用本文件中的 ID。

## 1. ID 规则

- 概念 ID：小写下划线，如 `quality_score`、`data_contamination`。
- 阶段 ID：单样本演化使用 `S0`–`S14`；管线阶段使用 `PIPE_*`。
- 对象 ID：小写下划线，如 `warc_record`、`packed_sequence`。
- 算子 ID：小写下划线，如 `minhash_lsh_dedup`。
- 指标 ID：小写下划线，如 `dedup_rate`。
- 证据 ID：格式为字母 `E` 加三位数字，必须存在于 `evidence-log.md`。

## 2. S0–S14 阶段映射

| stage_id | 概念目标 | 输入对象 | 输出对象 | 核心算子 | 监督信号/loss | 质量门 | 样本变化 | evidence_id |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S0 | 原始语料与 provenance | none | warc_record | warc_reader | none | HTTP/记录可解析；保留 URL、时间、来源 | 从网页变成带元数据的原始记录 | E008 |
| S1 | 正文抽取与噪声剥离 | warc_record | extracted_document | trafilatura_extract | none | 正文长度；编码归一；表格/导航开关 | 删除导航、页脚、脚本，保留正文 | E050 |
| S2 | 语言与启发式质量 | extracted_document | language_tagged_document | fasttext_lid + gopher_heuristics | none | lang_conf≥0.65；词数/词长/符号/停用词通过 | 写入语言和启发式标签，未通过则丢弃/降级 | E018,E051 |
| S3 | 质量分与模糊去重 | language_tagged_document | scored_deduped_document | edu_classifier + minhash_lsh_dedup | none | edu_score≥3；去重簇唯一或降权 | 写入教育分、质量权重、MinHash、dedup_cluster | E011,E012,E052,E053 |
| S4 | PII、去污与合规 | scored_deduped_document | sanitized_document | pii_redactor + decontamination + compliance_check | none | pii=none；13gram_hit=false；robots/license 合规 | 掩码/删除 PII；命中评测集则丢文档；写合规证据 | E015,E016,E017,E019,E054,E055 |
| S5 | 多维打标 | sanitized_document | tagged_document | domain_classifier + verifiability_rules | none | 六维标签齐全；许可/风险标签可追溯 | 新增 domain、edu、length、license、risk、verifiable | E065 |
| S6 | 配比采样与 packing | tagged_document | packed_sequence | mixture_sampler + sequence_packer | next-token CE | packing 利用率；块对角 mask 正确 | 多文档拼接为定长序列，插入 EOS/分隔符并生成 mask | E026,E056 |
| S7 | 中训练/退火加料 | packed_sequence | midtrain_variant | rewriter + qa_augment + long_context_scheduler | next-token CE | 域分布漂移；退火评测不回退 | 同一事实改写成概念、QA、长上下文三种形态 | E028,E030,E033 |
| S8 | SFT 指令样本 | midtrain_variant | instruction_sample | chat_template + assistant_loss_mask | assistant-only CE | mask 只覆盖回答段；多示例不串味 | 加入 system/user/assistant 结构，仅回答段计损 | E057,E033 |
| S9 | Long-CoT 冷启动 | instruction_sample | cot_sample | teacher_sampler + difficulty_filter | SFT CE / rejection sampling | 不全对、不全错；可读性和语言一致 | 加入长推理链，筛掉过易/过难/无结论样本 | E032,E033 |
| S10 | RLVR 可验证任务 | cot_sample | rlvr_item | verifier_builder + grpo_dapo_trainer | reward / group-normalized advantage | verifier 覆盖率；动态采样有效 | 变成 prompt + reference/verifier + reward 规则 | E034,E035,E058 |
| S11 | 偏好对与偏好优化 | rlvr_item | dpo_item | preference_pairer + dpo_family_loss | preference loss（DPO/KTO/ORPO/SimPO） | 长度偏置；偏好噪声；margin 合理 | 加入 chosen/rejected 或二元 label，生成偏好损失 | E036,E037,E038,E039,E059 |
| S12 | Agent/工具轨迹 | rlvr_item | agent_trajectory | tool_env_rollout + trajectory_reward | process + final reward | parser 成功率；工具 schema；最终验证 | 加入多轮 tool call、observation、retry 和最终答案 | E043,E044,E060 |
| S13 | 蒸馏与 on-policy 轨迹 | student_rollout | distilled_item | teacher_logit_scorer + opd_mopd_trainer | SFT / reverse KL / dense token signal | 教师确有新增能力；师生思维兼容 | 学生 rollout 获得教师 token 分布或表示监督 | E040,E041,E045,E061 |
| S14 | 跨阶段总览与验收 | all_stage_artifacts | stage_overview | consistency_checker | none | 阶段编号、字段、证据、图一致 | 汇总同一条事实在六个训练阶段的形态 | E001,E003,E066 |

## 3. 管线阶段与工程执行映射

| pipeline_stage | 输入 | 算子 | 参数 | 输出 | 指标 | 失败处理 | 风险 | 对应正文 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PIPE_CRAWL | seed URLs / CC index | warc_fetch | robots.txt；并发；重试 | warc_record | 抓取成功率；重复 URL 率 | 限流、断点续跑、黑名单隔离 | 违规抓取；站点压力 | 第二篇 8.1 |
| PIPE_COMPLIANCE | warc_record + URL | compliance_gate | ToS；license；robots；地区规则 | approved_warc_record | 合规通过率；证据完整率 | 进入隔离区，人工复核 | 版权/隐私/合同风险 | 第二篇 8.2 |
| PIPE_EXTRACT | approved_warc_record | trafilatura_extract | favor_precision=True；include_tables=False | extracted_document | 正文密度；抽取耗时 | 换抽取器或保留原页供复核 | 正文丢失；版式误判 | 第二篇 8.3 |
| PIPE_LANG | extracted_document | fasttext_lid | threshold=0.65（英文）；多语分语言调 | language_tagged_document | 语言分布；置信度分布 | 繁简转换后重判或降级 | 语言误判；多语阈值失效 | 第二篇 8.4 |
| PIPE_HEURISTIC | language_tagged_document | gopher_c4_heuristics | 词数 50–100000；平均词长 3–10；符号/行比阈值 | heuristic_passed_document | 启发式命中率；保留率 | 记录 reason code，抽样复核 | 误删低频但有用文本 | 第二篇 8.5 |
| PIPE_QUALITY | heuristic_passed_document | quality_classifier | FineWeb-Edu int_score≥3；DCLM top10% 等 | scored_document | 质量分分布；小模型下游分 | 改权重而非全删；分层抽样 | 分类器偏学术化/域偏差 | 第二篇 8.6 |
| PIPE_DEDUP | scored_document | minhash_lsh_dedup | 5-gram；14 buckets；8 hashes/bucket（FineWeb 示例） | deduped_document | dedup_rate；簇大小分布 | 保留代表文档或降权 | 过度去重破坏时效性/多样性 | 第二篇 8.7 |
| PIPE_PII | deduped_document | pii_redactor | regex + NER；email/IP/phone/ID/API key | sanitized_document | PII precision/recall；掩码率 | 高风险文档丢弃；低置信送审 | 误报破坏可读性；漏报合规风险 | 第二篇 8.8 |
| PIPE_DECONTAM | sanitized_document + eval set | decontamination | 13-gram；question+option；可加语义检索 | decontaminated_document | 13gram_hit_rate；评测泄漏率 | 命中即删文档或切段 | 短题漏检；误删通用知识 | 第二篇 8.9 |
| PIPE_TAG | decontaminated_document | tagger | domain；edu；length；license；risk；verifiable | tagged_document | 标签完整率；标签一致性 | 回退到上一版标签或人工补标 | 标签漂移导致配比失真 | 第二篇 8.10 |
| PIPE_MIXTURE | tagged_document pool | mixture_sampler | 域权重；温度 T；epoch；多语比例 | mixture_batch | 配比偏差；有效 token 数 | 调整权重并重采样；记录版本 | 域失衡；重复过多 | 第二篇 9.2 |
| PIPE_PACKING | mixture_batch | sequence_packer | window=8192 示例；EOS；block-diagonal mask | packed_sequence | packing_utilization；mask_error_rate | 拆包重排；修复 mask 后重跑 | 伪连续文本；跨文档注意力 | 第二篇 9.3 |
| PIPE_PRETRAIN | packed_sequence | pretrain_trainer | WSD/cosine；token budget；LR | base_checkpoint | train/eval loss；下游 proxy score | 早停、回滚 checkpoint、换配比 | catastrophic overtraining；污染 | 第二篇 9.1、9.4 |
| PIPE_MIDTRAIN | base_checkpoint + packed_sequence | midtrain_trainer | long-context；SFT 高质量混合；退火窗口 | mid_checkpoint | 长文指标；知识/指令 proxy | 缩小上下文或调整退火数据 | 长文过拟合；能力覆盖不均 | 第二篇 9.4 |
| PIPE_POSTTRAIN | mid_checkpoint + SFT/RL/DPO/Agent 数据 | posttrain_trainer | loss mask；β；reward；rollout G；temperature | aligned_checkpoint | SFT loss；RL pass rate；pref margin；tool success | 停止该分支、回滚、降采样坏数据 | reward hacking；长度偏置；parser 失败 | 第二篇 10.1–10.5 |
| PIPE_EVAL | checkpoint + benchmark suite | evaluation_runner | 版本锁；污染检查；多次采样 | eval_report | 下游分数；校准；污染率 | 触发数据需求单；不只调模型 | 代理指标失真；评测泄漏 | 第二篇 13.1–13.2 |
| PIPE_FEEDBACK | eval_report + failure analysis | data_feedback_loop | 新难例；新 verifier；新配比；新清洗规则 | new_data_requirement | 回流转化率；下一版提升幅度 | 冻结旧版本，增量发布 | 错误回流放大偏差 | 第二篇 13.3 |

## 4. 数据对象血缘

| from_object | to_object | transformation | fields_added | fields_removed | fields_renamed | masked_or_packed | visual_edge |
| --- | --- | --- | --- | --- | --- | --- | --- |
| none | warc_record | 抓取/读取 | warc_headers,url,timestamp,source | none | none | no | PIPE_CRAWL->S0 |
| warc_record | extracted_document | 正文抽取 | text,extractor_version | html_tags,scripts,nav | payload->text | no | S0->S1 |
| extracted_document | language_tagged_document | 语言识别+启发式 | lang,lang_conf,heuristic_flags | none | none | no | S1->S2 |
| language_tagged_document | scored_deduped_document | 质量分+去重 | edu_score,quality_weight,minhash,dedup_cluster | rejected_docs | none | no | S2->S3 |
| scored_deduped_document | sanitized_document | PII+去污+合规 | pii,decontam,robots_allowed,license | pii_spans,hits | none | masked | S3->S4 |
| sanitized_document | tagged_document | 多维打标 | domain,length,risk,verifiable,stages | none | none | no | S4->S5 |
| tagged_document | packed_sequence | 配比采样+packing | input_ids,attention_mask,position_ids,doc_boundaries | metadata subset | text->input_ids | packed | S5->S6 |
| packed_sequence | midtrain_variant | 退火/中训练改写 | stage_label,rewrite_style,long_context | none | none | packed | S6->S7 |
| midtrain_variant | instruction_sample | chat template+mask | messages,loss_mask | raw paragraphs | answer->assistant | packed | S7->S8 |
| instruction_sample | cot_sample | Long-CoT 生成与筛选 | thinking,pass_at_k,difficulty | rejected rollouts | response->thinking+answer | packed | S8->S9 |
| cot_sample | rlvr_item | verifier 题目化 | prompt,reference,verifier,reward_fn | none | question->prompt | no | S9->S10 |
| rlvr_item | dpo_item | 偏好对构造 | chosen,rejected,label,margin | verifier internals | none | no | S10->S11 |
| rlvr_item | agent_trajectory | 工具/环境 rollout | tool_calls,observations,retries,final_answer | none | answer->trajectory | packed | S10->S12 |
| student_rollout | distilled_item | 教师蒸馏/OPD/MOPD | teacher_logits,teacher_label,routing_domain | none | none | packed | S12/S10->S13 |
| all_stage_artifacts | stage_overview | 一致性汇总 | stage_form,supervision,loss,scale,verifiable | none | none | no | S0-S13->S14 |

## 5. 概念索引

| concept_id | 概念名称 | 一句话定义 | 关键权衡 | 主要误区 | 对应阶段 | evidence_id |
| --- | --- | --- | --- | --- | --- | --- |
| data_lifecycle | 数据生命周期 | 数据从抓取到评测回流经历的一组状态 | 覆盖度 vs 成本；一致性 vs 灵活性 | 把数据集当成静态文件 | S0-S14/PIPE_* | E004,E007 |
| taxonomy | 数据分类法 | 按预训练、指令、偏好、评测等用途组织数据 | 分类清晰 vs 阶段交叉 | 把四类当成互斥集合 | S5-S14 | E003 |
| provenance | 血缘/溯源 | 记录样本来自哪个 URL、版本、算子和参数 | 可审计 vs 元数据成本 | 只存最终文本不存来源 | S0-S14 | E004,E008 |
| quality_score | 质量分 | 用规则、分类器或 LLM 对文档/样本打分 | 高分纯度 vs 多样性 | 分数高就一定对下游好 | S3/S5/S6 | E011,E012,E063,E066 |
| diversity | 多样性 | 样本在域、风格、语言、难度上的覆盖 | 覆盖 vs 重复/噪声 | 把去重当成唯一目标 | S3/S5/S6 | E021,E066 |
| deduplication | 去重 | 识别精确或近重复内容并删除/降权 | 去冗余 vs 时效性 | 全局去重总是更好 | S3/PIPE_DEDUP | E010,E062 |
| contamination | 评测污染 | 训练数据泄漏评测题目或答案 | 防泄漏 vs 通用知识保留 | 只用 13-gram 就能全覆盖 | S4/S14/PIPE_EVAL | E019,E048,E055 |
| compliance | 合规 | 抓取、许可、隐私和司法辖区约束 | 可训练 vs 法律风险 | 训练阶段转换性可替代获取合法性 | S0/S4/PIPE_COMPLIANCE | E014,E015,E016 |
| packing | 序列 packing | 把多个样本拼进定长窗口并隔离注意力 | 吞吐 vs 实现复杂度 | 不加 mask 直接拼接 | S6/S8 | E026,E056 |
| annealing | 退火/中训练 | 在预训练后期换料、降 LR、强化高质量数据 | 收益 vs 过拟合 | 退火就是单纯降低 LR | S7/PIPE_MIDTRAIN | E027,E028 |
| synthetic_data | 合成数据 | 由模型、规则或程序生成/改写的训练数据 | 规模 vs 事实漂移 | 所有合成数据风险相同 | S7/S9-S13 | E029,E030,E031 |
| rlvr | 可验证强化学习 | 用可执行/可判定的奖励训练推理能力 | 信号密度 vs reward hacking | 奖励正确就等于能力提升 | S10/PIPE_POSTTRAIN | E034,E035,E058 |
| preference_optimization | 偏好优化 | 用 chosen/rejected 或二元标签调整模型行为 | 对齐 vs 长度/风格偏置 | DPO 家族可以互换 | S11 | E036,E037,E038,E039 |
| agent_trajectory | Agent 轨迹 | 模型、工具、环境多轮交互样本 | 过程监督 vs 解析噪声 | 把轨迹当普通多轮对话 | S12 | E043,E044,E060 |
| distillation | 蒸馏 | 把教师能力迁移到学生 | 离线简单 vs on-policy 稠密信号 | 教师分数高就一定可蒸馏 | S13 | E040,E041,E045,E061 |
| evaluation_loop | 评测闭环 | 评测结果回流为数据需求和管线变更 | 快速迭代 vs 评测过拟合 | 只看 loss 不看下游适应性 | S14/PIPE_EVAL/PIPE_FEEDBACK | E047,E048,E049 |

## 6. 指标与验收索引

| metric_id | 指标名称 | 定义/计算 | 目标或用法 | 关联阶段 | evidence_id |
| --- | --- | --- | --- | --- | --- |
| lang_pass_rate | 语言通过率 | lang_conf≥阈值的文档占比 | 按语言监控，异常即查阈值 | S2/PIPE_LANG | E051 |
| quality_score_dist | 质量分分布 | edu/quality score 的直方图 | 看尾部和域偏移，不只看均值 | S3/PIPE_QUALITY | E011,E012,E052 |
| dedup_rate | 去重率 | 被识别为重复的文档/token 比例 | 过高需查时效性损失 | S3/PIPE_DEDUP | E010,E062 |
| pii_precision_recall | PII 精确率/召回率 | 人工或金标集上的检测质量 | 高风险类型优先保召回 | S4/PIPE_PII | E017,E054 |
| decontam_hit_rate | 去污命中率 | 与评测集共享 n-gram 的文档比例 | 命中即处理并记录原因 | S4/PIPE_DECONTAM | E019,E055 |
| label_completeness | 标签完整率 | 六维标签非空样本占比 | 接近 100%，缺失需回退 | S5/PIPE_TAG | E065 |
| packing_utilization | Packing 利用率 | 非 padding token / 总 token | 高利用率但不能牺牲 mask 正确 | S6/S8/PIPE_PACKING | E026,E056 |
| mixture_deviation | 配比偏差 | 实际域比例与目标比例的差 | 每版数据集冻结前检查 | S6/PIPE_MIXTURE | E025 |
| loss_mask_error | Loss mask 错误率 | mask 与标准模板不一致的比例 | 接近 0，覆盖 SFT/多示例 | S8 | E057 |
| rlvr_pass_rate | RLVR 通过率 | rollout 被 verifier 判对的比例 | 监控全对/全错与动态采样 | S10 | E034,E035,E058 |
| preference_margin | 偏好 margin | chosen 与 rejected 隐式奖励差 | 过小难学，过大可能过拟合 | S11 | E036,E039 |
| tool_success_rate | 工具成功率 | 工具调用被正确解析且返回有效结果的比例 | 低则先修 parser/schema | S12 | E043,E044 |
| teacher_advantage | 教师优势 | 教师在学生 rollout 上的得分/分布优势 | 无优势则换教师或路由 | S13 | E040,E041 |
| eval_leakage_rate | 评测泄漏率 | 评测题在训练数据中的可检测重合 | 必须随评测版本更新 | S14/PIPE_EVAL | E048,E055 |

## 7. 风险与失败模式

| risk_id | 风险 | 触发条件 | 影响 | 检测信号 | 处理动作 | 关联阶段 |
| --- | --- | --- | --- | --- | --- | --- |
| RISK_OVERFILTER | 过度过滤 | 阈值过严；分类器偏置 | 多样性下降；下游能力变差 | 保留率骤降；域分布偏移 | 降权/降采样；小模型消融 | S3/PIPE_QUALITY |
| RISK_OVERDEDUP | 过度去重 | 全局去重；跨时间片合并 | 丢失时效性；长尾域消失 | dedup_rate 过高；新事件覆盖差 | 按 dump/时间片去重；保留代表簇 | S3/PIPE_DEDUP |
| RISK_PII_LEAK | PII 泄漏 | 正则漏报；NER 不覆盖 | 合规风险；用户信任损失 | 金标集召回低 | 扩大实体类型；高风险文档隔离 | S4/PIPE_PII |
| RISK_CONTAM | 评测污染 | 评测集进入抓取池 | 分数虚高；无法比较 | 13gram/检索命中 | 去污；冻结评测版本 | S4/PIPE_EVAL |
| RISK_PACKING | Packing 串味 | mask 错误；EOS 缺失 | 跨文档幻觉；loss 失真 | mask_error_rate；异常注意力 | 修复 mask；拆包回归测试 | S6/S8 |
| RISK_REWARD_HACK | 奖励 hacking | verifier 有漏洞；格式奖励过强 | 分数上升但能力不升 | reward 与真实评测背离 | 补 verifier；降格式权重；人工抽检 | S10/PIPE_POSTTRAIN |
| RISK_LENGTH_BIAS | 长度偏置 | DPO/SFT 奖励偏好长回答 | 啰嗦；成本上升 | 长度与胜率强相关 | 长度归一；SimPO/控制 max_new_tokens | S8/S11 |
| RISK_TOOL_PARSER | 工具解析失败 | schema 变更；输出格式漂移 | 轨迹标签错误；Agent 训练失效 | parser 成功率下降 | 冻结 schema；重放轨迹；隔离坏样本 | S12 |
| RISK_TEACHER_STALE | 教师无新增能力 | 教师与学生同分布或更弱 | 蒸馏无收益；浪费算力 | teacher_advantage≈0 | 换教师；off-policy cold start；改路由 | S13 |
| RISK_EVAL_PROXY | 代理指标失真 | loss/ppl 与下游适应性背离 | 错误优化方向 | catastrophic overtraining；评测回退 | 把下游微调评测纳入门禁 | S14/PIPE_EVAL |

## 8. 可视化分组

| visual_group | 视图 | 主要节点来源 | 主要边来源 | 详情字段 |
| --- | --- | --- | --- | --- |
| VIEW_GLOBAL | 全局管线总览 | pipeline_stage | object lineage + feedback edges | 输入/输出、参数、指标、风险 |
| VIEW_SAMPLE | S0–S14 单样本演化 | stage_id | stage_id main/branch edges | 样本片段、字段变化、loss/reward |
| VIEW_LINEAGE | 数据对象血缘 | object_id | lineage transformation edges | fields_added/removed/renamed/masked |
| VIEW_ENGINEERING | 工程执行与验收 | pipeline_stage + operator_id + metric_id | PIPE_* 主链；失败/回滚详情见卡片与 Markdown | 算子、参数、验收、失败动作 |
| VIEW_EVIDENCE | 证据与不确定性 | evidence_id + concept_id | claim-source edges | 来源、置信度、适用条件、caveat |
| VIEW_SERVING | 从一条数据到模型服务 | object_id + stage_id + checkpoint/request/response | data-production → training → serving → feedback edges | 对象转换、checkpoint、请求、响应、评测回流 |

## 9. 正文与图的使用约定

- 第一篇使用 `concept_id` 和 `evidence_id`，重点解释“为什么”。

- 第二篇使用 `pipeline_stage`、`operator_id`、`metric_id`、`risk_id`，重点解释“怎么做、如何验收”。

- 第三篇使用 `stage_id`、`object_id`、`sample_change`，重点解释“同一条样本如何变化”。

- Markdown 静态图只展示主干；HTML 展示主干、分支和详情。

- 任何新增 ID 必须先写入本文件，再进入正文或图。
