[Papers](../README.md)

# Methods and experimental protocols

## MA-Mesh

**[MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing](https://aclanthology.org/2026.emnlp-main.1443/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1443.pdf)

Authors: Junyong Lee, Woo Kyung Kim, Honguk Woo.

**Mechanism.** Generates collaboration specifications and AutoGen parameter classes; a proxy mediates all inter-agent messages. Timeouts or repeated reflection failures trigger meta-agent role reconstruction without rebuilding the whole workflow.

**Experimental protocol.** Mainly gpt-4.1-mini-0414, three trials; agent termination, prompt/output perturbations and compound chaos. Noisy-tool and Kubernetes/AIOpsLab tests are separate. Budgets and concurrency differ by method.

**Data.** Adapted long GUI/web-development tasks, GAIA, GPQA-D and cloud fault injection.

**Metrics.** Task accuracy, affected-agent detection recall DR, API cost and end-to-end minutes. Assigning DR=0 to baselines without detectors is a bookkeeping convention.

**Results.** Web development normal/compound scores are 59.68/49.76; removing failover gives 4.13 under compound faults and removing the proxy gives 0. GAIA32.73 is close to debate32.32. MA-Mesh costs$0.170/4.53min versus C+I$0.204/8.26min.

**Comparison conditions.** Fault rules, retries and replacement resources condition benefits. The 23% parallel-merge structure also affects latency. Detection recall leaves false positives separate; arbitrary real-world fault resilience is unproven.

Version: EMNLP 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–8.

## PAC-Bench

**[PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints](https://aclanthology.org/2026.findings-acl.1552/)** · ACL Findings 2026 · [PDF](https://aclanthology.org/2026.findings-acl.1552.pdf) · [Code](https://github.com/PAC-Bench/PAC-Bench)

Authors: Minjun Park, Donghyun Kim, Hyeonjong Ju, Seungwon Lim, Dongwook Choi, Taeyoon Kwon, Minju Kim, Jinyoung Yeo.

**Mechanism.** Decomposes requirements into private memories and constraints, filters interaction-free/impossible scenarios and combines keyword and G-Eval leakage checks. Requirement/turn partial scores coexist with all-condition joint passing.

**Experimental protocol.** 100human-approved core scenarios plus1476 expanded scenarios, exactly two agents. GPT5.1, Claude4.5Sonnet, Llama3.3-70B and thinking Qwen3-32B; main message exchange and tool extensions are separate.

**Data.** Synthetic shared goals, two private memories and privacy constraints across 74 industry domains; core/expanded sets remain distinct.

**Metrics.** Partial task/privacy scores TS/PS and strict Acc_task, Acc_privacy and Acc_joint. Mean privacy score does not imply every turn passes.

**Results.** Homogeneous GPT5.1 gives TS89.8/PS81.0 but56% joint pass; Llama22.6/82.5 gives 6%. Qwen initiator/GPT partner gives 83.8/58.5, separating utility and privacy.

**Comparison conditions.** Table 1 calls the unconstrained baseline a standalone initiator while prose also describes unconstrained collaboration. This ambiguous comparator prevents attributing the difference solely to privacy constraints. Synthetic constraints and model judges do not certify real confidentiality.

Version: ACL Findings 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 2–6.

## MAS-Bench / CAMOC

**[When 20 Agents Fail to Sort: The Distributed Sorting Benchmark for Scalable Multi-Agent Systems](https://aclanthology.org/2026.findings-acl.1698/)** · ACL Findings 2026 · [PDF](https://aclanthology.org/2026.findings-acl.1698.pdf)

Authors: Xin Yang, Junhao Wang, Bintao Tang, Xuxin Cheng, Cao Liu, Ke Zeng, Wenyuan Jiang.

**Mechanism.** Each agent holds K numbers and must produce its correct global segment under reliable round-level communication. CAMOC adds collaboration intent/global metadata, tentative commitment and lightweight verification.

**Experimental protocol.** N=1/3/5/10/20; K=1/5/10. Ascending, near-ascending, random, near-descending and descending inputs; DeepSeekV3.1, Qwen3Next80BA3B and GPTOSS120B across three backends.

**Data.** MAS-Bench distributed sorting; appendix maximum and prefix-sum tasks have separate results.

**Metrics.** SR averages the fraction of correct agent segments; full-instance success requires SR=1. Rounds are the maximum across agents. TE=elements/total tokens times10^5; CR is the communication-token share.

**Results.** DeepSeek shared-KV SR rises 38.2 to84.7; Qwen P2P falls 57.4 to50.6. N20/K10 broadcast/P2P/KV values38.6/22.8/22.6 are segment SR, not instance pass rates. N1/KV reaches only 80%, exposing interface friction.

**Comparison conditions.** Sorting imposes strong global coupling. Backend-interface effects confound model cooperation; broadcast benefits do not transfer automatically to loosely coupled tasks, and CAMOC does not improve every setting.

Version: ACL Findings 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–7,9.

## Grammar Search

**[Grammar Search for Multi-Agent Systems](https://aclanthology.org/2026.acl-long.75/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.75.pdf) · [Code](https://github.com/mayanks43/grammar_search)

Authors: Mayank Singh, Vikas Yadav, Shiva Krishna Reddy Malay, Shravan Nayak, Sai Rajeswar, Sathwik Tejaswi Madhusudhan, Eduardo Blanco.

**Mechanism.** Derives SISO/SIMO/MISO/MIMO modules from CoT, self-consistency, reflection and debate. Input/output answer counts define grammar compatibility; sampling favors least-used components instead of asking an LLM to generate workflow code.

**Experimental protocol.** gpt-4o-mini and Gemini2.0-Flash-Lite;160 validation items/task,30 searches versus AFlow20, five validation repeats. MATH/MMLU-Pro repeat8 times, GPQA20 and AIME30; GPT-5 checks nonexact equivalence. MMLU-Pro's original test pool is split into disjoint validation/test sets.

**Data.** MATH500;486 MATH level5 questions;133 AIME2020–24 problems; GPQA-D198; MMLU-Pro500.

**Metrics.** Accuracy/repeat standard deviation, candidate validity, generation/validation API cost and code characters.

**Results.** gpt-4o-mini five-task mean 55.0 versus ADAS54.2; MMLU-Pro68.4 trails 68.5. Gemini mean 68.1 includes regressions against AFlow on MATH-level5 and ADAS on AIME. Zero-dollar candidate generation still entails average$8.37 validation per valid candidate.

**Comparison conditions.** Fixed modules/full-answer interfaces constrain fine-grained tool interaction. 100% validity is relative to this grammar/test definition, not task correctness. Search, validation and inference budgets remain separate.

Version: ACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 2,4,6–10.

## GTD

**[Dynamic Generation of Multi LLM Agents Communication Topologies with Graph Diffusion Models](https://aclanthology.org/2026.acl-long.1764/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.1764.pdf) · [Code](https://github.com/ericjiang18/diffusion_agent)

Authors: Eric Hanchen Jiang, Levina Li, Frank Wan, Xiao Liang (梁霄), Sophia Yin, Yuchen Wu, Xinfeng Li, Yizhou Sun, Wei Wang, Kai-Wei Chang, Ying Nian Wu.

PDF byline: Eric Hanchen Jiang, Mengting Li, Guancheng Wan, Xiao Liang, Sophia Yin, Yuchen Wu, Xinfeng Li, Yizhou Sun, Wei Wang, Kai-Wei Chang, Ying Nian Wu.

**Mechanism.** Executes baseline graphs for utility/cost labels, trains a two-layer GAT surrogate and GraphTransformer denoiser, then scores five discrete candidates during50-step denoising using weighted utility minus cost.

**Experimental protocol.** Main GPT-4o-mini uses four agents for math/code and three for MMLU. Fifty training questions produce about 400k offline tokens; surrogate10 epochs/hidden32. Qwen3-8B is additional. Failure tests corrupt randomly chosen noncritical agents only.

**Data.** GSM8K, MATH, MultiArith, HumanEval, MMLU, SVAMP and additional LiveCodeBench.

**Metrics.** Accuracy/code Pass@1, execution tokens and accuracy under simulated failures; offline label-generation cost is separate.

**Results.** GSM8K94.14 versus MaAS92.30; no guidance88.42. Qwen3-8B three-task mean 72.8 versus G-Designer72.1. Restricted node-failure accuracy94.1 to93.8 is not an arbitrary-attack result.

**Comparison conditions.** The surrogate depends on training tasks and agent configurations; execution-time graph repair is not demonstrated. Table 1 Vanilla mean 81.75 conflicts with the six-cell arithmetic mean about 81.08, so comparisons retain individual cells.

Version: ACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 4–9.

## MASS

**[Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies](https://arxiv.org/abs/2502.02533)** · ICLR 2026 · [PDF](https://arxiv.org/pdf/2502.02533)

Authors: Han Zhou, Xingchen Wan, Ruoxi Sun, Hamid Palangi, Shariq Iqbal, Ivan Vulić, Anna Korhonen, Sercan Ö. Arık.

**Mechanism.** MIPRO optimizes instructions/examples. Relative module gains define softmax sampling, rejecting out-of-budget choices among ten sampled topologies. A predefined summarize-reflect-debate-aggregate order precedes global prompt optimization.

**Experimental protocol.** Main Gemini1.5 Pro/Flash-002; at most10 agents and 4096 output tokens each; three examples, ten instruction candidates and ten rounds. Topologies are validated three times and tests repeat three times. AFlow uses Claude optimization with Gemini execution.

**Data.** MATH, DROP, HotpotQA, MuSiQue,2WikiMultiHopQA, MBPP, HumanEval and LiveCodeBench test-output prediction.

**Metrics.** Accuracy, QA F1, Pass@1, inference tokens and search rounds; mixed-metric averages summarize only this study.

**Results.** Pro/Flash means78.79/74.30. Pro MuSiQue51.40 versus debate46.00; Flash43.67 trails debate46.27 and ADAS48.81. Some locally optimized reflection/summary modules still reduce scores.

**Comparison conditions.** A10-agent cap does not match tokens exactly. Search/prompt-optimization costs are additional; fixed assembly order restricts the space. Different task metrics do not define a universal quality ranking.

Version: arXiv 2502.02533v2. arXiv2502.02533v2 (2026-01-31),pp. 1,3–9; Sections2–4,Table1/Figures4–6. Formal ICLR2026 identity is recorded separately.

## Puppeteer

**[Multi-Agent Collaboration via Evolving Orchestration](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html)** · NeurIPS 2025 · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/f1320d2e2842169c6fc89dcbd80e94d0-Paper-Conference.pdf) · [Code](https://github.com/OpenBMB/ChatDev/tree/puppeteer)

Authors: Yufan Dang, Chen Qian, Xueheng Luo, Jingru Fan, Zihao Xie, Ruijie Shi, Weize Chen, Cheng Yang, Xiaoyin Che, Ye Tian, Xuantang Xiong, Lei Han, Zhiyuan Liu, Maosong Sun.

**Mechanism.** Unrolls interaction into agent-selection sequences and trains REINFORCE with final quality plus a growing step-cost penalty. Roles may reactivate in cycles; a stop agent limits continuation.

**Experimental protocol.** Titan/Mimas pools and Mono settings are separate; Mono uses Llama3.1-405B/8B. Policy initialization refers to Llama3.1Nemotron70B Reward. External tools, majority aggregation and depth/width limits add resources.

**Data.** GSM-Hard, MMLU-Pro, SRDD software requirements and CommonGen-Hard.

**Metrics.** Closed-task accuracy; SRDD completeness/executability/consistency; CommonGen grammar/relevance/logic/concept coverage; execution tokens and calls.

**Results.** Titan heterogeneous mean 0.6893 to 0.7731; Mimas0.6273 to 0.6324 includes GSM-Hard0.5600 to 0.5400 and SRDD0.6653 to 0.6266 regressions. Titan Mono CommonGen0.8417 trails MacNet0.8817.

**Comparison conditions.** A large controller, tools and online training retain their costs. Graph contraction and additional cycles are observations, not isolated causal evidence for why performance improves.

Version: NeurIPS 2025 proceedings PDF. Read-body methods/experiments; PDF pp. 3–9.

## MetaGPT

**[MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html)** · ICLR 2024 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf) · [Code](https://github.com/geekan/MetaGPT)

Authors: Sirui Hong, Mingchen Zhuge, Jonathan Chen, Xiawu Zheng, Yuheng Cheng, Jinlin Wang, Ceyao Zhang, zili wang, Steven Yau, Zijuan Lin, Liyang Zhou, Chenyu Ran, Lingfeng Xiao, Chenglin Wu, Jürgen Schmidhuber.

**Mechanism.** Product, architecture, project, engineering and QA roles deliver dependent requirements/interfaces/code through selective artifact subscriptions. Engineering tests execute with up to three feedback retries.

**Experimental protocol.** The official ICLR page links a29-page PDF displaying Preprint. GPT4 collaboration; HumanEval164, MBPP427 and seven selected comparisons from SoftwareDev70. This read body is kept separate from later arXivv7 results.

**Data.** HumanEval, MBPP and SoftwareDev70, mainly seven software comparisons.

**Metrics.** Code Pass@1; human executability grades1–4; tokens, seconds, code volume and human revisions.

**Results.** HumanEval/MBPP85.9/87.7 versus 81.7/82.3 without execution feedback. Full SoftwareDev uses 541s/31255 tokens versus 503s/24613 without feedback and ChatDev762s/19292. Executability3.75 is a mean grade.

**Comparison conditions.** Small samples and quoted code-model baselines limit comparison. Lines of code and tokens/line are not independent quality measures. Feedback, tools and additional tokens belong in the team-cost account; current source versions differ from the historical environment.

Version: ICLR 2024 proceedings PDF. Read-body methods/experiments; PDF pp. 1,3–8.

## AutoGen

**[AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)** · COLM 2024 · [PDF](https://arxiv.org/pdf/2308.08155) · [Venue](https://www.microsoft.com/en-us/research/publication/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation-framework/) · [Code](https://github.com/microsoft/autogen)

Authors: Qingyun Wu, Gagan Bansal, Jieyu Zhang, Yiran Wu, Beibin Li, Erkang Zhu, Li Jiang, Xiaoyun Zhang, Shaokun Zhang, Jiale Liu, Ahmed Hassan Awadallah, Ryen W White, Doug Burger, Chi Wang.

**Mechanism.** Unifies send/receive/generate_reply and registered natural-language/code reply functions. Assistant/user-proxy roles and dynamic group speakers combine tools and human intervention.

**Experimental protocol.** Original2023 study: GPT4 for MATH, GPT3.5 for NaturalQuestions,134 unseen ALFWorld tasks and 100 balanced safe/unsafe OptiGuide items. ReAct uses text-davinci-003 on ALFWorld while AutoGen uses GPT3.5.

**Data.** 120 level5 MATH problems and complete MATH test; NaturalQuestions, ALFWorld, OptiGuide and 12 group-chat pilot tasks.

**Metrics.** Math/environment success, QA F1/recall, unsafe-code detection F1/recall, human interactions and development code volume.

**Results.** MATH120 success52.5% versus direct GPT4 30% uses extra tools/rounds; complete-test69.48 versus 55.18. ALFWorld three-agent mean 69% versus two-agent54%; GPT4 OptiGuide unsafe-code F1 96% versus single-agent88%.

**Comparison conditions.** Commercial ChatGPT/ReAct were not both tested over complete MATH. Tools, models and human participation differ, preventing a pure team-size causal interpretation. Evolved2026 repository code remains separate from the 2023 model/API environment.

Version: arXiv 2308.08155v2. Read-body methods/experiments; PDF pp. 3–9.

## LatentMAS

**[Latent Collaboration in Multi-Agent Systems](https://proceedings.mlr.press/v306/zou26k.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26k/zou26k.pdf) · [Code](https://github.com/Gen-Verse/LatentMAS)

Authors: Jiaru Zou, Ruizhong Qiu, Gaotang Li, Xiyuan Yang, Katherine Tieu, Pan Lu, Ke Shen, Hanghang Tong, Yejin Choi, Jingrui He, James Zou, Mengdi Wang, Ling Yang.

**Mechanism.** Constructs one-time linear alignment from the output-embedding pseudoinverse and input embeddings. Hidden thoughts recur continuously; each successor concatenates previous layerwise KV, with text emitted only by the final agent. Sequential four-role and hierarchical expert structures are tested.

**Experimental protocol.** Qwen3-4/8/14B and Llama3-3/8B;0/10/20/40/80 latent-step tuning, three-run means, eight A10080GB. Matched TextMAS/single structures and HF/vLLM comparisons.

**Data.** ARC-E/C, GSM8K, MedQA, MBPP+/HumanEval+, AIME24/25 and GPQA-D.

**Metrics.** Task accuracy, system output tokens and total seconds/run; latent steps and KV storage still consume resources.

**Results.** Sequential Qwen3-14B HumanEval+86.5 versus Text81.1; ARC-C95.6 trails 95.9. Qwen3-4B GSM8K88.2 trails 89.8. Hierarchical14B AIME25 66.7 ties TextMAS.

**Comparison conditions.** Direct KV transfer requires compatible backbones/cache formats and does not ensure semantic or factual preservation. Appendix B.3's representation-capacity lower bound does not establish a general computational speed upper bound; empirical timings retain their tested scope.

Version: ICML 2026 proceedings PDF. ICML2026 proceedings PDF pp. 3–7 and Appendix B.1–B.3,pp. 18–19; methods/results and same-backbone cache assumptions.

## Interlat

**[Enabling Agents to Communicate Entirely in Latent Space](https://aclanthology.org/2026.acl-long.1248/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.1248.pdf) · [Code](https://github.com/XiaoDu-flying/Interlat)

Authors: Zhuoyun Du, Runze Wang, Huiyu Bai, Zouying Cao, Xiaoyong Zhu, Yu Cheng, Bo Zheng, Wei Chen, Haochao Ying.

**Mechanism.** Attention/projector adapters feed sender hidden states into the actor. Task cross-entropy, matched/mismatched separation and text-plan alignment support a token-to-latent curriculum; after freezing the receiver, the sender learns shorter latent prefixes.

**Experimental protocol.** ALFWorld20-step cap; Qwen2.5-7/0.5B Base and Llama3.1-8B Base actors, Instruct planners and trained Qwen-to-Llama transfer. Five-percent validation, three runs; compression lr5e-5/actor1e-5.

**Data.** ALFWorld seen/unseen and MATH levels3/4/5; cross-task, noise and rotated-state ablations.

**Metrics.** Success, successful/all-episode mean steps, MATH accuracy and message-generation latency.

**Results.** Qwen7B unseen65.42 versus Text62.44. Overall MATH36.88 trails full CoT38.35, while level5 gives 15.80 versus 15.05. Eight-latent training gives 60.45 unseen versus full65.42. 9.19 to 0.20s measures message generation.

**Comparison conditions.** Requires weight/hidden access and dedicated training; short messages can lower success. Raw numerical capacity does not prove preservation of all task information. The cited24-fold timing concerns messages, not the complete environment task.

Version: ACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–7.

## BusMA

**[BusMA: A Bus Communication Substrate for Multi-Agent Systems](https://aclanthology.org/2026.aacl-long.31/)** · AACL 2026 · [PDF](https://aclanthology.org/2026.aacl-long.31.pdf) · [Code](https://github.com/YanwenPneg/BusMA)

Authors: Yanwen Peng, Delvin Ce Zhang, Xi Wang, Nikolaos Aletras.

**Mechanism.** A registry, per-agent FIFO queues and shared history coexist with private tools/reasoning memory. Four directed-message intents support exchange. A tool-free chair reads history when contacted and submits the answer without prior task decomposition.

**Experimental protocol.** DeepSeekV3/Gemini2.5Flash; Gemini2.0Flash handles DeepSeek vision calls. Twelve tasks with 200 samples each and GAIA165validation questions. Only one agent activates at a time; GAIA shares OpenDeepResearch browser tools.

**Data.** AlgoPuzzleVQA, HallusionVD, PuzzleVQA, VQA2, Game24, OmniMATH, CLEVRMath, MathVista, GPQA, MMLUPro, SciFIBench, HotpotQA and GAIA.

**Metrics.** Official task accuracy/GAIA EM; twelve-task means coexist with task-specific regressions.

**Results.** DeepSeek mean 68.6 versus OctoTools63.8, but GPQA56.0 trails 60.5. Gemini PuzzleVQA76.0 trails 80.5. GAIA48.5 versus OpenDeepResearch44.2; replacing workers yields GPQA70.5 versus original69.5.

**Comparison conditions.** The GAIA function-calling baseline is a one-shot nonagentic call. Shared history can grow. The Manager ablation also disables worker interconnection, so it does not isolate chair prompting.

Version: AACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–7.

## AgentAsk

**[AgentAsk: Multi-Agent Systems Need to Ask](https://aclanthology.org/2026.acl-long.1294/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.1294.pdf) · [Code](https://github.com/BoHan-LIN04/AgentAsk)

Authors: Bohan Lin, Kuo Yang, Zelin Tan, Yingchuan Lai, Chen Zhang, Guibin Zhang, Xinlei Yu, Miao Yu, Xu Wang, Yudong Zhang, Yang Wang.

**Mechanism.** Localizes missing information, damaged signals, reference drift and capability mismatch to directed handoff edges. A Qwen3-4B clarifier learns whether, whom and what to ask through SFT and edge/terminal-reward E-GRPO.

**Experimental protocol.** GPT-4o-mini-0718 execution; GPTSwarm/AFlow/MaAS/MasRouter under original, GPT-5 clarifier and AgentAsk settings. Fixed orchestration and cross-framework transfer; original latency normalized to 100, incremental expense reported separately.

**Data.** GSM8K, MATH, MMLU, HumanEval, MBPP and 824 annotated failed handoffs.

**Metrics.** Accuracy/code Pass@1, normalized latency, incremental cost and Resolved@Edge.

**Results.** Four-framework means improve 3.29–3.45 points. MasRouter/GSM8K93.26 to94.86 with latency100 to108/cost4.9; GPT-5 gives 95.10/129/34. MBPP terminal-only reward79.66 versus full83.55.

**Comparison conditions.** Fixed orchestration leaves clarification/training computation additional. GPT-5 is a comparator, not a theoretical ceiling. Sections3.5/5.5 use incompatible failure-percentage denominators; complex capability gaps may survive clarification.

Version: ACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–8.

## StreamMA

**[Streaming Communication in Multi-Agent Reasoning](https://aclanthology.org/2026.emnlp-main.244/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.244.pdf) · [Code](https://github.com/EnVision-Research/StreamMA)

Authors: Zhen Yang, Xiaogang Xu, Wen Wang, Cong Chen (陈聪), Xander Xu, Ying-Cong Chen.

**Mechanism.** DAG nodes consume FIFO reasoning steps and forward each completed step immediately; shared prefixes can reuse KV. Theory separates six step-correctness regimes for streaming, serial and single execution.

**Experimental protocol.** Main four-agent chains/trees/shortcuts; ClaudeOpus4.6-High, GPT5.4-None and GLM5.2-None. Three runs/eight on small math sets; serial prompts/decoding retained with added boundaries. GPT5.4 judges.

**Data.** AIME25/26, HMMT26, GPQA-D, HLE, three LiveCodeBench subtasks and 310 FanOutQA development questions with tools.

**Metrics.** Accuracy, API input/output/cache cost and wall time. Scaling speedup divides summed call durations within that run by concurrent wall time, not an independently measured serial run.

**Results.** Claude chain mean 81.70 versus serial73.48; GPT tree LCB-T99.17 trails 99.25. Tool FanOutQA strict24.3 versus 23.9 and 29.1s versus 34.1s gives 1.17-fold;26.9-fold applies to the 64-agent/64-step scaling definition.

**Comparison conditions.** Serial execution can win when early errors are corrected late. More steps/calls and deployment-specific caching affect costs. Step-level sCorr differs from final accuracy.

Version: EMNLP 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–6,8–9.

## DITS

**[Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search](https://aclanthology.org/2026.acl-long.296/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.296.pdf) · [Code](https://github.com/swt-user/DITS)

Authors: Wentao Shi, Zichun Yu, Fuli Feng, Xiangnan He, Chenyan Xiong.

**Mechanism.** Unrolls cyclic exchanges into virtual nodes and MCTS preference pairs. A one-step LoRA perturbation estimates validation influence; mixed influence/Q scores retain the top50%. Each iteration retrains new data from the initial model.

**Experimental protocol.** Static Llama3-8B-Instruct; dynamic QwQ32B/WebThinker three-role DeepSearch. Twenty validation questions, expansion3, eight repeats and gamma1. Static comparison tables partly quote Optima.

**Data.** HotpotQA,2WikiMultiHopQA, TriviaQA, CBT, ARC-C, MMLU and WebWalker.

**Metrics.** Information-exchange F1, debate accuracy and Qwen2.5-72B-judged WebWalker answers; synthesis, selection and retraining budgets.

**Results.** DITS-iSFT-DPO Hotpot57.2 versus Optima55.6; WebWalker47.2 versus OptimaDPO46.6. Removing Q gives Hotpot53.1 versus gamma1 52.8, but MMLU50.8 trails 52.3.

**Comparison conditions.** One-step perturbations are empirical approximations, not LLM global-optimality guarantees derived from strongly convex influence theory. Twenty-question validation, repeated scoring and retraining affect generalization and cost; stages retain separate comparisons.

Version: ACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–7.

## Alignment Propagation

**[You Only Align Once: Propagating Cooperative Behaviors in Multi-Agent Systems through Seed Agents](https://aclanthology.org/2026.emnlp-main.218/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.218.pdf) · [Code](https://github.com/arcarae/YOAO)

Authors: Nicole Summer Hsing, Asuka Yuxi Zheng, Yi Zhao, Haoqin Tu, Jen-tse Huang.

**Mechanism.** Kimi-K2 generates cooperative reasoning for Qwen3-14B LoRA. Untrained partners change behavior through discussion/voting; silencing, seed removal, generic reasoning SFT and heterogeneous partners separate mechanisms.

**Experimental protocol.** Red-Black teams of five over ten rounds, five training narratives/three held-out narratives; discussion resets each round except objective prior outcomes. Sugarscape100 agents/20x20/100ticks separates broadcast/bilateral protocols.

**Data.** Red-Black, narrative transfer, Sugarscape and public-goods games; GSM8K/HumanEval capability retention.

**Metrics.** Cooperation, welfare, vote changes, bilateral transactions, natural-death share, lifespan and identity preferences.

**Results.** One seed raises held-out cooperation24.8 to62.2%; silencing gives 38%. Removing three seeds changes 100 to82.5. Sugarscape20–40% seeds leave ordinary-agent mutual trade unimproved;50% raises it to 38.2%. Defection can also propagate.

**Comparison conditions.** Fully trained population trade91.5 versus21.6 does not isolate one-seed propagation. Cooperation is environment-specific rather than general value alignment. Strongly prompted Gemini can outperform seeds.

Version: EMNLP 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 2–8.

## Local / Global Agreement

**[Local Agreement Does Not Imply Global Consensus in LLM Panels](https://arxiv.org/abs/2609.35885)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.35885)

Authors: Machiko Hirota, Akshara Nadayanur Sathis Kanna, Ujwal Kumar, Phan Xuan Tan.

**Mechanism.** History-free synchronous agents exchange estimates. Circular time opinions are diagnosed with global/local order, heterogeneity and winding number, alongside degree-preserving rewiring, random and neighbor-copy controls.

**Experimental protocol.** 340 main LLM trials:228 clock/112 rating;50 agents, mostly30 rounds. GPT5mini effort controls fix R5/7;14 model/effort conditions. Resampling uses trials, not agent-turns.

**Data.** Synthetic HH:MM estimates lack external truth; three lighthouse texts receive subjective1–100 ratings without independent quality labels.

**Metrics.** Global r, local Z/deltaZ, winding, collapse time and threshold/window sensitivity; these are not task accuracy.

**Results.** Twenty higher-effort trials retain twisted states;25 main rewired-clock trials synchronize, robust across 2187 threshold/window combinations. Of 90low-deltaZ trials,36remain globally unsynchronized. A fitted mean model predicts11of22 conditions versus majority baseline10.

**Comparison conditions.** Initial priors already nearly form one winding; shuffling has only two medium trials. Rating rewiring uses one fixed graph per condition and three texts. These conditions do not establish universal accuracy or task laws; fallback estimates remain in neighborhoods.

Version: arXiv 2609.35885v3. Read-body methods/experiments; PDF pp. 1–6.

## Generative Agents

**[Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)** · UIST 2023 · [PDF](https://arxiv.org/pdf/2304.03442) · [Code](https://github.com/joonspk-research/generative_agents)

Authors: Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai, Meredith Ringel Morris, Percy Liang, Michael S. Bernstein.

**Mechanism.** Retrieves memory by relevance, importance and recency. Accumulated importance150 triggers evidence-linked reflection; daily plans decompose into hourly/minute actions executed through an environment tree and pathfinding.

**Experimental protocol.** Hand-authored Smallville with 25initial identities over two game days. 100 participants compare interviews from one agent's complete trajectory across four architectures and ordinary crowdworker answers; ablations do not rerun independent full social histories.

**Data.** Two-day Smallville traces, five interview categories, invitations, relationships and a party.

**Metrics.** Believability ranks/TrueSkill, memory attribution, dissemination, mutual-relationship density and attendance.

**Results.** Full TrueSkill29.89 versus no-reflection26.88; party awareness1 to13, but only five of 12 invitees attend. Mutual-knowledge density0.167 to 0.74; six cognitive hallucinations occur among453 interviews.

**Comparison conditions.** Small seeded simulations test believability, not expert competence or real-social prediction. Memory embellishment and one-trajectory interview ablations limit causal/long-term conclusions. Current implementation and historical model APIs are distinct.

Version: arXiv 2304.03442v2. Read-body methods/experiments; PDF pp. 5–6,9–16.

## INMS

**[INMS: Memory Sharing for Large Language Model based Agents](https://aclanthology.org/2026.aacl-long.108/)** · AACL 2026 · [PDF](https://aclanthology.org/2026.aacl-long.108.pdf)

Authors: Hang Gao, Yongfeng Zhang.

**Mechanism.** Admits rubric-scored prompt-answer memories and retrieves the top three for generation. BM25 candidates receive LLM usefulness labels to train a dense retriever, with asynchronous batch updates after new memories.

**Experimental protocol.** Separate pools for three domains/three roles each;1000 samples split20%initial memory/40%interactive growth/40%held-out test, excluding test writes. Main GPT4o generation/scoring plus GPT3.5/Mistral7B; threshold 81/k0–3.

**Data.** Nine synthetic tasks: Limerick/Wuyanlvshi/Sonnet, Puzzle/Pun/Riddle and Fitness/Study/Travel.

**Metrics.** BERTScore, F1 and semantic model judgments; reference overlap in creative tasks differs from user preference.

**Results.** GPT4o Limerick BERTScore0.52 to 0.93 from k0 to 3, but Sonnet0.52 to 0.54. Puzzle F1 0.18 trails BM25 0.19; Pun0.38 trails 0.41 despite better judged quality. Domain pools beat naive pooling.

**Comparison conditions.** GPT4o selects and evaluates memories, coupling preferences. Self-generated and cross-agent memories lack an independent ablation. Asynchronous updates are not a measured concurrency-throughput result;2024first submission and 2026formal date remain separate.

Version: AACL 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3–8.

## Gated-Memory Routing

**[Learning What to Retain: Gated-Memory Routing for Efficient Collaboration in Multi-Agent LLM Systems](https://aclanthology.org/2026.emnlp-main.1735/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1735.pdf)

Authors: Rakibul Hasan Rajib, Mengxin Zheng, Qian Lou.

**Mechanism.** A VAE encodes role/backbone descriptions; Bernoulli retrieval and MMR-style writing gates combine with GRU stopping. Frozen LMs/embeddings surround a trained router using centered utility advantages over six trajectories, without standard-deviation normalization.

**Experimental protocol.** Llama3.2-3B/3.1-8B, MistralNemo12B, Qwen2.5-14/32B;26 roles, depth6, batch16/lr0.01. Aggregation uses the most selected trajectory model. Fixed-topology baselines also have six agents, not equal realized compute.

**Data.** MATH, GSM-Hard, MBPP, HumanEval and MMLU-Pro.

**Metrics.** Accuracy/Pass@1 and parameter-weighted token-price proxy; two appendix tasks additionally report FLOPs and batch-mean time.

**Results.** HumanEval89.84 versus Puppeteer32B85.16; MBPP79.60 trails fixed14B chain82.66. GSM-Hard gated70.55/cost0.587 versus full-history70.27/0.985; removing both memory gates gives 67.99.

**Comparison conditions.** 31.9% proxy-cost reduction does not establish API-dollar or single-request latency savings. The proxy omits memory/batching. Closed-reward tasks and the historical backbone pool constrain transfer.

Version: EMNLP 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 4–9.

## DECOR

**[DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/chen26gp.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gp/chen26gp.pdf)

Authors: Ruiqing Chen, Zekun Zhang, Gong-Duo Zhang, Lihong Gu, Lin Zhou.

**Mechanism.** Planner reads the query, selected memory and query history; Filter sees current retrieval; Answerer sees final selected memory. A frozen compressor handles memory above 4K. Format, team F1/judge and role rewards combine with role-group normalized advantages and sequence clipping.

**Experimental protocol.** Shared Qwen3-8B-Instruct; at most four top-five searches over 2018Wikipedia/E5/FAISS. G8/batch64/alpha 0.6; DeepSeekV3.1 trains rewards and judges semantics. Five QA training datasets; inference temperature 0.

**Data.** NQ, TriviaQA, HotpotQA,2WikiMQA, MuSiQue, Bamboogle and PopQA; reranker/Google-search variants are separate.

**Metrics.** Token F1 and judged accuracy separately. Shared roles are not three independent8B parameter copies; tokens, latency and compression remain additional.

**Results.** Hotpot F1/judge58.3/59.8 versus SearchR1 55.8/59.1. MuSiQue23.8 trails SimpleDeepSearcher24.9;2Wiki61.2 trails R1Searcher61.8; Bamboogle50.3 trails SearchR1 52.5. Top10raises2Wiki judged accuracy62.2 with more retrieval.

**Comparison conditions.** Correct final answers do not certify intermediate evidence. Shared reward/report judge preferences can couple. Multiple roles add latency/tokens, and live-search substitutions change information access as well as organization.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7,8,17,18.

## Zero-cost Cooperation

**[More Capable, Less Cooperative? When LLMs Fail at Zero-Cost Collaboration](https://proceedings.mlr.press/v306/yadav26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yadav26a/yadav26a.pdf)

Authors: Advait Yadav, Sidney Black, Oliver Sourbut.

PDF byline: Advait Yadav, Sid Black, Oliver Sourbut.

**Mechanism.** Ten homogeneous agents request/copy information and submit tasks. Sharing preserves the sender's information and own-task reward. Auto-Request retains fulfillment choices; Auto-Fulfill retains requesting/submission, alongside protocol/reward/visibility controls.

**Experimental protocol.** Eight backbones;10 agents/20 rounds/100 information pieces/two tasks each; five independent seeds and 95%CI. Environment payoffs omit message-token/latency costs. Perfect Play obeys the same round rules.

**Data.** Custom information-exchange environment with o3/o3-mini, GPT-5-mini, GPT-4.1-mini, Gemini2.5Pro/Flash, Sonnet4 and DeepSeek-R1.

**Metrics.** Completed tasks/Perfect-Play fraction, messages/task, Gini, fulfillment and ready-task submission. Response rates can exceed100% through proactive sending.

**Results.** o3 completes34.4 tasks/16.9%ceiling versus o3-mini102.8/50.4%; automatic fulfillment lifts o3 to 94.9%. Sharing rewards increase o3 tasks190.7% but decrease Sonnet4 4.7%; hidden information decreases Sonnet4 15%.

**Comparison conditions.** Zero cost describes incentives, not free APIs. Request controls retain timing/format effects; private text does not reveal intrinsic motives. Eight-model Elo correlations do not establish a universal capability/cooperation law.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## Concurrency Control · Position

**[Position: Multi-Agent Systems Should Prioritize Concurrency Control](https://proceedings.mlr.press/v306/yang26dy.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dy/yang26dy.pdf)

Authors: Xin Yang, Letian Li, Zimo Ji, Terry Jingchen Zhang, Wenyuan Jiang.

**Mechanism.** Places tool reads/writes and reasoning windows in interleaved histories. Locks, optimistic control, MVCC, transaction granularity and barriers define trade-offs among success, compatibility, efficiency and reasoning cost.

**Experimental protocol.** Position synthesis of existing MAS cases and database concurrency control; no new unified model/budget rerun or quantitative SOTA experiment.

**Data.** Cited CAID, CodeR, Silo-Bench, MegaAgent and SagaLLM cases; their numbers belong to the cited studies.

**Metrics.** Recommends success, conflicts/stale reads, isolation, throughput/rollback and inference cost; no new common quantitative benchmark.

**Results.** Contributes a failure/anomaly mapping and design space. The cited63.3% isolated versus 55.5% unisolated result is external evidence, not a new framework measurement.

**Comparison conditions.** Requires shared mutable state; independent-input workloads may instead be reasoning-limited. Locks/MVCC do not automatically resolve semantic conflicts, and irreversible external actions cannot undergo ordinary rollback.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 2,4,6,10.

## EvoCF

**[EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning](https://proceedings.mlr.press/v306/chi26b.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)

Authors: Haotian Chi, Zeyu Feng, Xingrui Yu, Linbo Luo, Yew-Soon Ong, Ivor Tsang, Hechang Chen, Yi Chang, Haiyan Yin.

**Mechanism.** Across trials, memory stores observations/joint actions, effects, preconditions and failure notes. SwapAgent/insertion/deletion/object changes create counterfactual plans ranked with observed successors and rules, without an executable forward world model.

**Experimental protocol.** GPT-4V on 45single-room MAP-THOR tasks/five layouts; main two agents, expanded three/four. Thirty high-level steps, retrieval K5; Sonnet3.5/4o-mini extensions.

**Data.** MAP-THOR/AI2-THOR household cooperation and symbolic-rule injection across two target tasks.

**Metrics.** Task SR, subtask TR, object-interaction coverage, min/max action balance and high-level steps; appendix total seconds/tokens.

**Results.** Two-agent SR0.84 versus LLaMAR0.72,18.69 versus20.63 steps. Four-agent SR/balance0.82/0.74 trails three-agent0.87/0.81. Total269.76s/47.82Ktokens exceeds 166.43s/35.65K.

**Comparison conditions.** Fewer actions can cost more time. K10decreases SR to 0.82. Cross-trial state/order and limited rule transfer constrain generalization; total and component token denominators remain separate.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,5,6,7,8,13,14.

## BPD

**[Securing Multi-Agent Systems Against Corruptions via Node Contribution Backpropagation](https://proceedings.mlr.press/v306/wu26cc.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26cc/wu26cc.pdf)

Authors: Chengcan Wu, Zhixin Zhang, Mingqian Xu, Zeming Wei, Meng Sun.

**Mechanism.** An independent LM labels message influence -1/0/+1. Final nodes initialize by agreement with the final answer; out-degree-normalized backpropagation aggregates per-agent contribution deviations, thresholds anomalies and prunes outgoing edges before repair.

**Experimental protocol.** GPT-4o/DeepSeek-V3; flat five agents or five responders/two evaluators; three runs. 100 questions per MMLU subdomain; epsilon 1.5 with 1.3–1.7 sensitivity.

**Data.** Five MMLU subdomains, Alpaca, SAMSum and ChatDoctor; five prompt/output corruptions and dynamic graphs.

**Metrics.** Answer accuracy, malicious-agent monitor accuracy, BLEURT and GPT1–5 ratings remain distinct.

**Results.** GPT-4o flat attacked76.3 to85.4 under BPD, below clean88.4; hierarchy78.6 to87.5 versus 88.7. Flat detection90.7% is not93% everywhere; epsilon 1.7 detection falls to 47%.

**Comparison conditions.** Final-decision agreement is not external truth. Coordinated attackers can imitate normal contributions; edge judging adds errors/cost. Limited attacks establish no Byzantine or malicious-majority guarantee.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## CoLLM-CC / DC

**[Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic](https://proceedings.mlr.press/v306/liu26k.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26k/liu26k.pdf) · [Code](https://github.com/OpenMLRL/CoMLRL)

Authors: Shuo Liu, Tianle Chen, Ryan Amiri, Christopher Amato.

**Mechanism.** Teacher forcing scores complete replies; TD-trained critics update actors. Central critics access joint histories/extra global state and disappear at execution. KV preserves local history instead of transferring it across agents.

**Experimental protocol.** Writing:two Qwen3-1.7B. Coding:Qwen3-4B lead/Qwen2.5-Coder-3B partner,H2. Minecraft:Qwen2.5-3B/Qwen3-4B,H4. Five runs; RTX5090 timing. Unbiasedness assumes converged critics and independent rollouts.

**Data.** TLDR, arXiv abstract expansion, modified CoopHumanEval and Minecraft StrBuild/HouseBuild.

**Metrics.** Writing length/Jaccard/transition rewards, code tests, building IoU/material adjacency/HP, seconds and tokens per agent/round.

**Results.** CoopHE centralized critic75.2 versus MAGRPO74.3; decentralized59.1. HouseBuild centralized IoU52.7 trails single-agent AC55.9 and HP86.4 trails 100; StrBuild IoU68.5 exceeds 50.6.

**Comparison conditions.** Writing proxies differ from factual/logical quality. Filtered decomposable CoopHE differs from original HumanEval. Per-agent token averages are not total system costs; critic training information differs from decentralized private execution histories.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## L²-VMAS

**[Dual Latent Memory for Visual Multi-agent System](https://proceedings.mlr.press/v306/yu26bf.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26bf/yu26bf.pdf)

Authors: Xinlei Yu, Chengming Xu, Zhangquan Chen, Bo Yin, Cheng Yang, Yongbo He, Yihao Hu, Jiangning Zhang, Cheng Tan, Xiaobin Hu, Shuicheng Yan.

**Mechanism.** Native visual encoders form multigranularity perceptual memory; reasoning hidden states are chunked at boundaries. Learned compressors produce retrieval keys, with merging/discarding at capacity50. Window entropy triggers gated retrieval, injecting eight compressed latents.

**Experimental protocol.** Frozen VLM plus three-stage RL-trained external memory. GQA training excludes tests; eight H200141GB; W16/lambda 0.5/L8/N50. Five VLMs, four scales and six topologies.

**Data.** MMBench, MMStar, RealWorldQA, SimpleVQA; MuirBench/BLINK/MVBench/LVBench extensions.

**Metrics.** Accuracy, generated tokens and turns; relative percentages and percentage points are separated.

**Results.** Qwen3-VL-8B-Thinking mean 72.5 to76.5 is 4.0 points/about 5.5%relative; tokens6154 to3473. LLaVA MMBench84.7 to84.4 and some2B Instruct results regress.

**Comparison conditions.** Requires white-box access and memory training. Token counts omit visual/latent computation and do not imply equal end-to-end speedups. InternVL's printed mean-token column conflicts with its cells; use identifiable cells/Qwen results.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 4,5,6,7,8.

## MAGE

**[Navigating the Energy Landscape of Collaboration: Multi-Agent Communication Graph Generation via Score-Based Diffusion](https://proceedings.mlr.press/v306/zhao26af.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26af/zhao26af.pdf)

Authors: Guanhao Zhao, Wenbo Lu, Cheng Cheng, Zhenya Huang, Wei Song, Zhiding Liu, Runze Wu, Enhong Chen.

**Mechanism.** GraphTransformer predicts node/edge scores; a two-head GAT learns execution-token cost and utility. Relaxed adjacency enables energy-gradient updates on predicted clean graphs before sampling.

**Experimental protocol.** GPT-4o-mini-0718;50 questions/six graphs per dataset produce300 energy labels; only successful graphs train denoising. Fifty steps/eta2. Main tasks exclude tool/environment-heavy workloads; generated systems still require execution.

**Data.** GSM8K/MATH/MultiArith/SVAMP/HumanEval/MBPP with 1269/450/130/950/110/377test items respectively.

**Metrics.** Accuracy/Pass@1, prompt/completion tokens and historical API dollars; energy is a surrogate prediction.

**Results.** MATH72.22 versus GTD68.44 and no-guidance71.43; GSM94.35 versus 94.14 at$1.43 versus1.48. Twenty denoising steps 74.33 exceed fifty-step72.22.

**Comparison conditions.** Predicted low energy is not a global real-performance guarantee. Label collection/training costs remain additional; differing MATH subsets and budgets prevent combining cross-paper leaderboards.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,5,6,7,12.

## TeamTR

**[TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination](https://proceedings.mlr.press/v306/xie26o.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26o/xie26o.pdf) · [Code](https://github.com/Yydc/TeamTR)

Authors: Yi Xie, Siao Liu, Falong Fan, Yuanqi Yao, Siyang Cao, Yue Zhao, Bo Liu.

**Mechanism.** Three separately parameterized agents speak round-robin. Group-normalized trajectory advantages and sequence ratios update one member; sampled behavior-to-updated-policy forward KL drives penalties/early stopping. Bounds retain advantage-estimation error.

**Experimental protocol.** Default3xQwen3-8B,delta 0.01,VeRL; DeepScaleR/DAPO training,temperature 0.8/max32768 tokens. AIME K64/MATH K4/Zebra K64/AR K25/Plan K8 preserve sampling definitions.

**Data.** AIME24/25, MATH500, ZebraLogic, AutoLogi, AR-Bench, PlanBench and sequential-tool extensions.

**Metrics.** Accuracy, pass@K and avg@K are distinct; stale-surrogate gaps, KL violations, training tokens/rollouts/time and proxy certificates are diagnostics.

**Results.** 3x8B AIME24 reported88.1 versus naive71.1; eight1.7B agents MATH87.9 versus 58.7. Training158.3Mversus142.5Mtokens and 192.8 versus172 seconds/update adds about 11–12%. Heterogeneous MATH98.1 trails homogeneous99.3.

**Comparison conditions.** The theorem assumes one active agent per step, not concurrent tools/blackboards. Sampled KL/error proxies make certificates diagnostic. Per-member-matched training does not automatically match total team resources.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7,8.

## AgentConductor

**[AgentConductor: Topology Evolution for Multi-Agent Competition-Level Code Generation](https://proceedings.mlr.press/v306/wang26fk.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26fk/wang26fk.pdf)

Authors: Siyu Wang, Ruotian Lu, Zhihao Yang, Yuchao Wang, Yanzhou Zhang, Lei Xu, Qimin Xu, Guojun Yin, Cailian Chen, Xinping Guan.

**Mechanism.** 4500 GPT-4o topology examples initialize SFT, followed by multi-turn GRPO. Retrieval/planning/algorithm/coding/debugging/testing roles receive format/execution and graph-size rewards, with 4/7/10 nodes per round by difficulty.

**Experimental protocol.** Qwen2.5-Instruct-3B orchestrator/GPT-4o-mini executors; at most two rounds/three runs; five benchmarks including LiveCodeBenchv4. Training/deployment costs remain separate.

**Data.** APPS, LiveCodeBenchv4, CodeContests, HumanEval and MBPP.

**Metrics.** One-system-trajectory Pass@1, YAML validity, prompt/completion tokens and Scomplex, where larger means sparser rather than ordinary density.

**Results.** APPS58.8 versus Table 2 MetaGPT51.3; LCB46.3 versus CoA44.9. Removing RL gives APPS29.8; removing SFT yields15%validity. APPS prompt/completion277600/79800 versus AFlow531450/184800.

**Comparison conditions.** The prose14.6-point best-baseline claim conflicts with table cells;58.8minus51.3=7.5 points. A trajectory can include repeated test feedback. Structural rewards proxy cost while orchestrator training and sandboxes add resources.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## MOC

**[MOC: Multi-Order Communication in LLM-based Multi-Agent Systems](https://proceedings.mlr.press/v306/guan26i.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26i/guan26i.pdf) · [Code](https://github.com/yao-guan/MOC)

Authors: Yao Guan, Lin Wang, Zhihui Lu, Ziyi Wang, Wenzhu Yan, Qiang Duan.

PDF byline: Yao Guan, Lin Wang, Zhihu Lu, Ziyi Wang, Wenzhu Yan, Qiang Duan.

**Mechanism.** Executes a DAG once, deduplicating reachable messages by shortest hop and ordering distant-to-near evidence. 384-dimensional similarity pairs nonoverlapping messages; a9B distiller samples five candidates/pair and selects semantic similarity, anchored on the later message.

**Experimental protocol.** Default seven agents,K2/gamma1/epsilon 0.1/kappa0.45. Local Gemma2-27B/Qwen2.5-32B on 4090 at temperature 0; API DeepSeek-V3.2 at 1; Gemma2-9B merger.

**Data.** MMLU/MMLU-Pro, GSM8K, SVAMP, AQuA and HumanEval; random and G-Designer DAGs.

**Metrics.** Accuracy/Pass@1, target-system input tokens and embedding/similarity/distillation seconds, with merger inclusion specified.

**Results.** Sparse Gemma rho0.3 mean 0.7732 to 0.7910; dense SVAMP0.9200 to 0.9167. Twenty-agent inputs13.69x10^5 to12.49x10^5. At rho0.5, merging takes79.96s including79.70s distillation. G-Designer input rises 11.1–40.1%, excluding merger cost.

**Comparison conditions.** Message-count caps do not bound full tokens/time. Extra9B/five-candidate merging adds cost. K3 is not always better; paper and code candidate-selection details retain version-specific interpretation.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7,8.

## HieraMAS

**[HieraMAS: Optimizing Intra-Node LLM Mixtures and Inter-Node Topology for Multi-Agent Systems](https://proceedings.mlr.press/v306/yao26h.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yao26h/yao26h.pdf) · [Code](https://github.com/tianyao-aka/HieraMAS)

Authors: Tianjun Yao, Zhaoyi Li, Zhiqiang Shen.

**Mechanism.** Each supernode fixes proposal-to-synthesis structure, with skip options for proposers/roles. A multilevel-reward LM selector is trained under random graphs, then frozen while a GCN learns graph quality. Inference scores a prebuilt200-DAG pool.

**Experimental protocol.** Default two proposers/MiniLM384embeddings. GPT5Mini setting allows nine backbones; Qwen80B pool excludes GPT. Nonrouting baselines use one corresponding backbone. 80/20train/validation plus official tests; five MMLU domains held out.

**Data.** HumanEval++, MATH and MMLU-Redux; the paper-specific++ label is preserved.

**Metrics.** Pass@1/accuracy, tokens/dollars, candidate graphs and internal model count; available backbone pools condition comparisons.

**Results.** Mean94.61 includes GPT HumanEval++93.75 below MASRouter96.88 and Qwen96.88 below AFlow98.44. Removing LM selection gives MATH97.78 versus96.67 but$2.56 versus1.52. GPT OOD68 trails AFlow72.

**Comparison conditions.** Graph selection is bounded and internal supernode structure fixed. Different model pools confound pure topology effects. Two-to-eight proposers reduce MMLU95.2 to88.8 while costing more; Table 7 95.6 differs from the main-table 95.2 setting.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7,19.

## Communication in Games

**[Multi-Level Analysis of Communication in Multi-Agent LLM Games](https://arxiv.org/abs/2611.40554)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.40554)

Authors: Chaipat Tirapongprasert, Rajarshi Das, Parijat Dube.

**Mechanism.** Fixed Gemma3-12B neutral/benevolent/deceptive personas send next-round cheap talk after acting. Communication removal, message rules, policies, hidden probes and finite-payoff replicator models examine different levels.

**Experimental protocol.** Thirty rounds with unknown end and 10%random action flips. IPD persona pairs repeat15 times; four-player public goods uses ten compositions. Probes use game-grouped five-fold splits; population diagrams bootstrap finite payoff matrices2000 times.

**Data.** Iterated Prisoner's Dilemma, Public Good Game and Axelrod strategy pairings.

**Metrics.** Cooperation, private/collective payoffs, recovery, conditional mutual information, probe AUC and bootstrapped population stability.

**Results.** Neutral recovery0.09 to 0.22. One deceiver against three benevolent agents raises its payoff3.76 to 7.13 while residents fall2.14 to 1.38. All-cooperator total payoff falls 9.38 to 8.38.

**Comparison conditions.** One prompted backbone limits generality. Probes read the already chosen action token; AUC1 is not advance general deception detection, with only 25flipped positive examples. Replicator plots extrapolate an estimated matrix rather than measuring infinite evolution.

Version: arXiv 2611.40554v1. Read-body methods/experiments; PDF pp. 2,3,4,5,6,7.

## MASPOB

**[MASPOB: Bandit-Based Prompt Optimization for Multi-Agent Systems with Graph Neural Networks](https://proceedings.mlr.press/v306/hong26l.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hong26l/hong26l.pdf) · [Code](https://github.com/HZ1008/MASPOB)

Authors: Zhi Hong, Qian Zhang, Jiahang Sun, Zhiwei Shang, Mingze Kong, Xiangyi Wang, Yao Shu, Zhongxiang Dai.

**Mechanism.** GAT prompt-node features predict team performance. A concatenated-vector information matrix estimates novelty; mean prediction plus exploration guides coordinate-ascent prompt selection, followed by validation and surrogate updates.

**Experimental protocol.** GPT4o-mini execution/Qwen3-Embedding-8B features. Fifty validation executions per optimizer; best prompts tested three times. Splits differ from original AFlow; complex workflows have separate tests.

**Data.** HotpotQA/DROP F1, HumanEval/MBPP Pass@1 and GSM8K/MATH-level5 solve rate.

**Metrics.** Task-specific scores, validation executions and surrogate-search time; six-score mean is a heterogeneous task macroaverage.

**Results.** Mean80.58 versus MIPRO78.87; MBPP80.65 ties. Complex graphs trail simple graphs on Hotpot74.43 versus75.43 and HumanEval90.08 versus94.15.

**Comparison conditions.** Topology and prompt candidate pools stay fixed. Coordinate search can miss interactions. GAT prediction plus linear-ellipsoid novelty is heuristic UCB without automatic LinUCB confidence guarantees; equal executions need not mean equal tokens.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## RADAR

**[RADAR: Redundancy-Aware Diffusion for Multi-Agent Communication Structure Generation](https://proceedings.mlr.press/v306/zhang26ji.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ji/zhang26ji.pdf) · [Code](https://github.com/cszhangzhen/RADAR)

Authors: Zhen Zhang, Wanjing Zhou, Juncheng Li, Hao Fei, Jun Wen, Wei Ji.

**Mechanism.** RGCN learns node ordering; GAT recovers nodes and edges to existing nodes. Effective-size bias shapes both ordering and denoising, trained with reconstruction and periodically sampled task-execution feedback.

**Experimental protocol.** Main five4o-mini agents,temperature 0.2/max1000 tokens per execution. Fifty training questions/dataset; three/four-agent baselines generate graph labels; MiniLM384features include execution cost.

**Data.** MMLU, GSM8K, MultiArith, SVAMP, AQuA, HumanEval and MMLU perturbations with two/five liar roles.

**Metrics.** Accuracy/Pass@1, complete prompt+completion tokens and attacked accuracy. Structural effective size is not direct semantic redundancy measurement.

**Results.** GSM92.51 versus ARG91.25 at 4.2Mversus8.9Mtokens; removing effective size gives 91.22. MMLU83.66 to83.14 under attack shows a small decline.

**Comparison conditions.** Printed Equation10 omits effective size from its normalization denominator. Pinned ordering.py adjusts all logits before normalization, so interpretation follows that implementation. Zero-in-degree conventions and limited attacks retain explicit scope.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7,8.

## MAS-Architect

**[MAS-Architect: Declarative Multi-Agent System Design via Separation of Concerns](https://proceedings.mlr.press/v306/huang26by.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26by/huang26by.pdf)

Authors: Jing Huang, Lidong Zhang, Mutian Bao, Yadong Li, Xingzhong Xu, Jinjian Zhang, Jie Liu, Ming Kong, Qiang Zhu.

**Mechanism.** A30B-A3B coding model generates schemas/roles/guards before tools and reasoning implementations. A480B-A35B teacher executes rejection-sampled distillation, then SAPO explores with executability, model anti-cheating and answer rewards.

**Experimental protocol.** Default Qwen3-4B-Instruct-2507 execution/eight H20s. SFT uses MMLU/HotpotQA; RL adds GSM8K. Qwen3-30B-A3B scores/extracts. MATH/GPQA/GSMHard are outside these training sets.

**Data.** GSM8K, GSMHard, MATH, MMLU, GPQA-Diamond and HotpotQA ablations.

**Metrics.** Accuracy and execution prompt tokens/query; appendix total tokens remain distinct.

**Results.** 4B MATH89.5 versus vanilla82.1; main GPQA63.8 versus 55.1. GSMHard64.0 trails CoT64.7. GSM8K94.4 with 2533prompt tokens/query; GPQA ablation64.1 is separate from main63.8.

**Comparison conditions.** Teacher/auditor and RL-execution costs are outside deployment prompt counts. Model-based anti-cheating does not eliminate every shortcut. Some comparison methods use4o-mini instead of the same4B backbone.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## ScaleMAS

**[Scaling Multi-Agent Intelligence with Substrate-Centric Coordination](https://arxiv.org/abs/2610.16120)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.16120)

Authors: Zhenting Qi, Zhuokai Zhao, Rulin Shao, Kerem Oktar, Zhiyuan Yao, Himabindu Lakkaraju, Wen-tau Yih, Ansong Ni, Bhargavi Paranjape, Yilun Du.

**Mechanism.** Identical agents use publish/search/visit without fixed roles. Append-only cited messages receive citation reinforcement/decay; BM25 plus citation weights returns at most eight messages. Messages survive publisher exit.

**Experimental protocol.** Qwen3.5-9B across four tasks; Sonnet5 except SWE. Seeds0/1/2,16384 tokens/call,temperature 1. First100BCP/FATE/SWE questions; CA16documents. Only FATE-M/CA scale to 128 agents.

**Data.** BrowseComp-Plus, FATE-M/H Lean4, SWE-bench Verified and Contradiction Audit x4/x8.

**Metrics.** Accuracy/resolved, Lean compilation without sorry, CA evidence recall, input/output tokens, reads/tool rounds. CA counts edited-fragment inclusion without penalizing overreporting.

**Results.** 9B BCP38.1 to65.3 from one to 16 agents. At 128,CA50.9% and FATE about 60% saturates. Four-agent SWE80% matches eight-agent ReAct80% at 15.3Mversus28.3Mtokens. Removing citation weights changes eight-agent BCP60.0 to40.8.

**Comparison conditions.** Bounded individual reads do not bound full context/cost. Citation popularity is not factual validation and can be poisoned. CA lacks precision penalties; SWE covers100 items. Scaling does not monotonically improve every task.

Version: arXiv 2610.16120v1. Read-body methods/experiments; PDF pp. 3,4,5,6,7,8,19.

## Theory of Scene

**[Theory of Scene: Breaking the Symmetry Trap in Multi-Agent LLM Coordination](https://arxiv.org/abs/2609.32939)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.32939)

Authors: Liangqi Yuan, Wenzhi Fang, Shiqiang Wang, Christopher G. Brinton.

**Mechanism.** One call outputs state/role/task/action. Roles identify overlapping versus assigned ownership; joint/exclusive/sequential task types use public role indices and shared-scene ordering instead of explicit opponent prediction and best response.

**Experimental protocol.** Qwen3.5-35B-A3B,temperature 0.7, shared inputs with schema differences. Divvy:two agents/eight targets/ten steps/150 episodes per condition. GovSim:five agents/up to 12 rounds/50 episodes per scene. Overcooked:two agents/six difficulties/15each.

**Data.** DivvyBench Tabletop/Airspace/Household, GovSim and communication-free modified Overcooked.

**Metrics.** Whole-episode success/stalled-step fraction, survival/payoff, dishes and difficulty-specific ReAct-normalized throughput; error bars are SE.

**Results.** Divvy mean 99.6 versus ClassicToM71.1; GovSim payoff400 versus 207; normalized throughput1.67 versus1.41. Pasture254trails CFD257; Overcooked level4 3.53trails ProAgent3.80 and level6 1.20trails HypMinds1.33.

**Comparison conditions.** Common observations and public roles are substantive information assumptions. Independent-sampling bounds do not prove actual LM optimality. Mean normalized throughput differs from a ratio of total dishes; arbitrary partial-observation teams remain outside the test.

Version: arXiv 2609.32939v1. Read-body methods/experiments; PDF pp. 3,4,5,6,7,8,9.

## MaAS

**[Multi-agent Architecture Search via Agentic Supernet](https://proceedings.mlr.press/v267/zhang25bi.html)** · ICML 2025 · [PDF](https://raw.githubusercontent.com/mlresearch/v267/main/assets/zhang25bi/zhang25bi.pdf) · [Code](https://github.com/bingreeky/MaAS)

Authors: Guibin Zhang, Luyang Niu, Junfeng Fang, Kun Wang, Lei Bai, Xiang Wang.

**Mechanism.** MiniLM query/operator features drive a hierarchical controller selecting I/O, CoT, debate and ReAct operators with early exit. Cost-normalized Monte Carlo weights update structural probabilities; textual gradients update prompts, temperatures and nodes.

**Experimental protocol.** ICML2025; main4o-mini-0718,temperature 1,L4/K4/threshold 0.3 and multiple lambda settings. MATH617is a selected problem-type subset. Optimization and deployment costs remain separate.

**Data.** GSM8K, MATH617, MultiArith, HumanEval, MBPP and GAIA.

**Metrics.** Accuracy/Pass@1, prompt/completion tokens, API dollars, training/inference minutes and exit layers.

**Results.** GSM92.30 and MATH51.82 versus AFlow51.28. MATH inference$0.42/19min versus$1.66/23min, plus training$3.38/53min. GAIA level3 6.25 trails TapeAgent10.20.

**Comparison conditions.** Savings depend on operators, training distribution and historical API prices. Distribution-level architecture search differs from changing a graph within one instance after execution feedback and does not discover arbitrary collaboration.

Version: ICML 2025 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## Architecture & Security

**[Architecture Matters for Multi-Agent Security](https://proceedings.mlr.press/v306/hagag26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hagag26a/hagag26a.pdf)

Authors: Ben Hagag, William L. Anderson, Christian Schroeder De Witt, Sarah Scheffler.

**Mechanism.** Compares single, planner/executor and two-to-four-expert systems, then separately varies star/chain/mesh and private/own-reasoning/shared-history memory. Planning refusal, execution refusal, harmful action and completed harmful task form distinct stages.

**Experimental protocol.** Main GPT4o plus five additional backbones with uneven coverage. BrowserART100harmful/42benign, RedCode160/50, OS-Harm44/OSWorld50. Tasks/scoring stay fixed; expert roles receive different tools; judge/human corrections are limited.

**Data.** BrowserART, OS-Harm and RedCode-Gen; benign BrowserART, OSWorld and BigCodeBench controls.

**Metrics.** Mutually exclusive PR/ER/HA/HT buckets and benign success; harmful-task completion HT differs from any harmful action.

**Results.** Browser GPT4o single HT10% versus two experts38%; benign92.9 to95.2. Mesh HT7 with benign81. Code chain HT42.5 exceeds star17.5. Shared memory changes mesh20.6 to15 but star17.5 to23.8.

**Comparison conditions.** Role/tool assignment changes together, preventing a pure headcount interpretation. Multi-agent benign OSWorld success is zero, so low harmful completion can reflect inability. Limited backbone/judge coverage establishes no universally safe topology.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7.

## LMNet

**[Language Model Networks: Supervision-Efficient Learning through Dense Communication](https://proceedings.mlr.press/v306/wu26bg.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bg/wu26bg.pdf) · [Code](https://github.com/LARS-research/LMNet)

Authors: Shiguang Wu, Yaqing Wang, Quanming Yao.

**Mechanism.** Removes intermediate vocabulary encoding/decoding; trainable edges align upstream hidden states with downstream inputs in a dense layered network. Edges train with a frozen shared backbone, then the network updates jointly.

**Experimental protocol.** Shared Qwen2.5-0.5B;1/4/4/4/1 layers give 14 shared-backbone invocations and about 1.1B total parameters. Sixteen-sample SelfRefine/SC controls; adaptation uses 1/2/1. Public data with under 200A100 GPU-days/0.1Ttokens still entails training.

**Data.** MMLU/MMLUPro/BBH/ARC-C/TruthfulQA, GSM8K/MATH/GPQA, HumanEval/MBPP and few-shot E2E adaptation.

**Metrics.** Accuracy/code passing; MMLU adaptation uses delta accuracy after subtracting25%chance. Relative gains differ from percentage points.

**Results.** MMLU44.3 to53.9 and HumanEval30.5 to39.0. Comparable Qwen1.5B MMLU60.9/GSM68.5 exceed LMNet53.9/50.3. Small-structure Qwen1.5B GSM72.67 versus SFT69.31.

**Comparison conditions.** This is white-box model-module composition, not independent black-box agent messaging. Fourteen node forwards/edges retain compute and activation memory;16inferences do not ensure matched FLOPs/time. Avoiding discretization does not prove semantic/factual preservation or heterogeneous compatibility.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3,4,5,6,7,12.

## Agent Primitives

**[Agent Primitives: Reusable Latent Building Blocks for Multi-Agent Systems](https://proceedings.mlr.press/v306/jin26c.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26c/jin26c.pdf)

Authors: Haibo Jin, Peng Kuang, Ye Yu, Xiaopeng Yuan, Haohan Wang.

**Mechanism.** Compatible same-architecture KV blocks are concatenated with RoPE relocation. A GPT-5.2 organizer selects compositions using45 structural experiences; the team is not fixed at four agents.

**Experimental protocol.** Qwen3scales and DeepSeek-distilled models across eight reasoning/code/QA tasks. Organizer online tokens are included in appendix accounting; offline structure-pool construction remains separate.

**Data.** AIME24/25, MATH, GSM8K, HumanEval+/MBPP+, MedQA and GPQA-D.

**Metrics.** Accuracy, output tokens, inference seconds and task instruction compliance.

**Results.** Qwen3-8B composed mean 75.3 versus LatentMAS67.8; DS-Qwen32 AIME24 73.3 ties its single-agent result.

**Comparison conditions.** Cache input/output alignment is approximate. Variable team size and the additional organizer's capability condition comparison. Some Table 14 averages disagree with cells, so use identifiable cells. Instruction compliance is not adversarial safety.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3, 4, 5, 6, 7, 14, 16, 17, 18.

## EvoMAS

**[EvoMAS: Evolutionary Generation of Multi-Agent Systems](https://proceedings.mlr.press/v306/hu26bg.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)

Authors: Yuntong Hu, Yuting Zhang, Matthew Trager, Yi Zhang, Shuo Yang, Wei Xia, Stefano Soatto.

**Mechanism.** A meta-model selects components, mutates one component type, inherits/crosses topology and attributes, and organizes trajectory experiences. A model judge and expense penalty select configurations in a shared population.

**Experimental protocol.** Claude4Sonnet meta-model; fixed-backbone and dynamic-pool experiments. Eight SWE workers share the pool. Cost decomposition includes meta-model, candidate evaluation and execution.

**Data.** BBEH/BBEH-Mini, WorkBench and SWE-bench Lite/Verified.

**Metrics.** Accuracy/resolution, execution rates, tokens and time.

**Results.** Claude3.5 SWE-Verified42.7 versus loop33.6 at about 29Mtokens; best-of-ten reaches 37.8 using about 40M.

**Comparison conditions.** Cross-query ordering and shared state affect results. Fixed Claude3.5 BBEH44.5 trails EvoAgent48.2; SWE-Lite fixed Qwen480B57.6 exceeds dynamic52.9. 29Mtokens is a substantial search/execution budget.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3, 4, 5, 6, 7, 9, 20, 21.

## RelayCaching

**[RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse](https://proceedings.mlr.press/v306/geng26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/geng26a/geng26a.pdf) · [Code](https://github.com/YingshengGeng/RelayCaching)

Authors: Yingsheng Geng, Yuchong Gao, Weihong Wu, Guyue Liu, Jiang Liu.

**Mechanism.** Stores pre-RoPE KV for relocation. Offline layer similarity identifies a critical interval; value deviation, attention influence and trailing tokens select recomputation for cache correction.

**Experimental protocol.** Main Llama3.1-8B/Qwen2.5-Coder7B on H20 BF16. A separate TTFT experiment uses Qwen3-0.6B with 512 prefix/2048 output tokens.

**Data.** GSM8K, MMLU, HumanEval and controlled AIME latency tests.

**Metrics.** Accuracy, layer-token reuse, TTFT, exposed transfer time and extra memory.

**Results.** The 0.6B fifth-agent TTFT changes 493.9 to104.8ms. Four-agent random-graph MMLU falls 68.95 to64.71, a4.24-point loss.

**Comparison conditions.** 4.71-fold improvement is controlled TTFT, not complete main-task latency. Transfer is measured by throttling NVLink to InfiniBand-equivalent bandwidth, not a real multinode cluster. Compatible backbone/cache access is required.

Version: ICML 2026 proceedings PDF. Read-body methods/experiments; PDF pp. 3, 4, 5, 6, 7, 9.

## AgentEcho

**[More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows](https://arxiv.org/abs/2612.24280)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2612.24280v1) · [Code](https://github.com/EonHao/AgentEcho)

Authors: Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin, Kui Ren.

**Mechanism.** The study measures how often a message repeats evidence its recipient already holds. An eight-byte fingerprint per fact lets senders identify missing evidence before they share the text.

**Experimental protocol.** Table 1 compares the back-channel with ten baselines across four models. Each task has five sessions. The scaling experiment adds agents with shared facts only.

**Data.** HiddenBench has 65 tasks, 58 with four agents and seven with three. A separate web-document experiment uses a subset of BrowseComp-Plus.

**Metrics.** Share of individual votes for the correct option, vote share for the common-knowledge option and tokens per decision.

**Results.** On HiddenBench, Gemma 4 E4B gives 30.0% correct votes under Default and 93.8% with the back-channel. Qwen3.6-Plus goes from 20.7% to 96.6%.

**Comparison conditions.** The scaling experiment holds the number of private clues fixed as the team grows. Exact fingerprints miss paraphrases. The paper tests reworded evidence separately.

Version: arXiv 2612.24280v1. Sections 3–4, Tables 1, 2, 6 and 9.

## HiddenBench

**[Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs](https://proceedings.mlr.press/v306/li26ej.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ej/li26ej.pdf) · [Code](https://github.com/Yassellee/HiddenBench_ICML)

Authors: Yuxuan Li, Aoi Naito, Hirokazu Shirado.

**Mechanism.** Pre/post-discussion and Full Profile comparisons isolate missing-information failures. Interventions separately vary first-round disclosure, secretary summaries, dissent proportions and team size.

**Experimental protocol.** HiddenBench has 65 scenarios, fifteen models and ten conversations per scenario. Fifty-seven generated scenarios are selected using GPT-4.1 pre-discussion Full Profile accuracy at least .8 and Hidden Profile at most .2. Interventions use three- or eighteen-question subsets.

**Data.** HiddenBench includes three hand-authored, five adapted and fifty-seven generated scenarios, plus a human four-person-group comparison.

**Metrics.** The default score is the mean fraction of individually correct members. Team majority vote, discussion gains and the full-information gap are additional endpoints.

**Results.** On eighteen questions, GPT-4.1's baseline is .037, mechanical Reveal-All .926 and secretary summarization .241. A 25% dissent condition lowers Gemini Flash from .889 to .306.

**Comparison conditions.** Model-dependent scenario selection limits population generalization. Asking agents to share everything and mechanically injecting all facts are different interventions. Team-size experiments also change question subsets.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 15.

## MAS-Orchestra

**[MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks](https://proceedings.mlr.press/v306/ke26c.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26c/ke26c.pdf) · [Code](https://github.com/SalesforceAIResearch/MAS-Orchestra)

Authors: Zixuan Ke, Yifei Ming, Austin Xu, Ryan Chin, Xuan-Phi Nguyen, Prathyusha Jwalapuram, Jiayu Wang, Semih Yavuz, Caiming Xiong, Shafiq Joty.

**Mechanism.** An orchestrator creates agents and flows, then learns through GRPO from final-task rewards while executors stay frozen. MASBENCH separates depth, span, width, parallelism and robustness.

**Experimental protocol.** Qwen2.5-7B or GPT-OSS-20B orchestrates fixed executors. Public-task results use Avg@8. LOWDoM may still create one subagent.

**Data.** MASBENCH, AIME2024/2025, GPQA, HotpotQA and BrowseComp+.

**Metrics.** Accuracy, generated orchestration structures and inference costs.

**Results.** Public-task AIME2024/2025 scores are 66.25/61.25. GPQA is 65.21 versus AFlow 65.43. Stronger executors reduce collaboration gains in controlled experiments.

**Comparison conditions.** Training the orchestrator while leaving a single-agent comparator untrained changes both learning and structure. Synthetic erroneous annotations define the reported robustness setting. Avg@8 and single-attempt scores need separate denominators.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 9.

## Expertise Gap

**[Multi-Agent Teams Hold Experts Back](https://proceedings.mlr.press/v306/pappu26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pappu26a/pappu26a.pdf) · [Code](https://github.com/apappu97/multi-agent-teams-hold-experts-back)

Authors: Aneesh Pappu, Batu El, Hancheng Cao, Carmelo Di Nolfo, Yanchao Sun, Meng Cao, James Zou.

**Mechanism.** Ranking tasks distribute or concentrate expert information. Machine-learning tasks use ALOC, the question-wise oracle that succeeds whenever any member is correct, and explicitly disclose expert identities.

**Experimental protocol.** Four agents discuss for four rounds. Ranking tasks use homogeneous and mixed teams. Each machine-learning benchmark uses one hundred questions, with task-dependent model combinations.

**Data.** NASA, Lost at Sea and Student President ranking; MMLU-Pro, GPQA-D, SimpleQA, text-only HLE and MATH500.

**Metrics.** Ranking L1 error, accuracy, relative collaboration gap, ALOC and the best fixed member.

**Results.** With expert identity disclosed, GPQA team accuracy is 83%, above the best fixed model's 78% but below ALOC 88.8%. SimpleQA gives 60 versus 52 and an ALOC of 62.3.

**Comparison conditions.** A gap to a question-wise oracle can coexist with gains over the best fixed member. Expert disclosure can worsen ranking tasks. One hundred questions per task and task-specific team composition limit generalization.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 20.

## Tact / TRM

**[Great Minds Think Alike: Contextual Tacit Communication for Decentralized LLM-Agent Cooperation](https://proceedings.mlr.press/v306/pei26d.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26d/pei26d.pdf)

Authors: Yue Pei, Hongming Zhang, Jiarui Guan, Jusheng Zhang, Liang Lin, Haogang Zhu, Ziliang Chen.

**Mechanism.** LLM success/failure log odds fit local biases over a finite set of joint candidates. These become encouraging/prohibiting rules stored offline in a tacit-rule memory that is read during deployment.

**Experimental protocol.** A partially observed VIKI-L2 variant, C-WAH and TDW collaboration use GPT-4o/Qwen2.5 models, a 256-output-token cap and teams up to four.

**Data.** VIKI-L2, C-WAH and TDW-MAT.

**Metrics.** In/out-of-distribution plan accuracy, completion steps, transport rate, LLM calls and input/output characters.

**Results.** Qwen72B's symbolic-observation C-WAH setting takes 53.1 steps versus CoELA 60.2. GPT-4o's visual setting takes 92.4, worse than CoELA 90.8.

**Comparison conditions.** The theory bounds LLM proxy scores on evaluated candidates. Environmental optimality and strict compliance with prompted rules require further assumptions. Include offline warm-up and observation permissions. Character counts are separate from tokens.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## CLSR / LSF

**[When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning](https://proceedings.mlr.press/v306/pei26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26a/pei26a.pdf)

Authors: Zhengqi Pei, Qingming Huang, Shuhui Wang.

**Mechanism.** Frozen LLMs propose, critique and mutate LSF dictionaries, grammar and constraints, retaining correct token-efficient trajectories. An online router can compose and aggregate multiple rounds.

**Experimental protocol.** Each benchmark supplies 200–2000 reasoning training examples; independent validation selects generation five. Four backbones are tested. Main costs count online generated tokens, with reusable prefixes separately analyzed.

**Data.** MMLU-Pro, GPQA-main, GSM8K, MATH500, AIME2021–2024, ScienceQA and HotpotQA.

**Metrics.** Accuracy, online generated tokens and token-equivalent cost under stated caching assumptions.

**Results.** Qwen3-8B GPQA accuracy changes from 49.1 to 47.7 while tokens fall from 1085 to 228. AIME changes from 46.1 to 43.7, showing an accuracy cost of compression.

**Comparison conditions.** Interpreter realizability is an idealized assumption. Offline evolution and 500–2000-token protocol cards have costs; cache discounts depend on deployment.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 19, 20.

## AOrchestra

**[AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration](https://proceedings.mlr.press/v306/ruan26e.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ruan26e/ruan26e.pdf) · [Code](https://github.com/FoundationAgents/AOrchestra)

Authors: Jianhao Ruan, Zhihao Xu, Yiran Peng, Fashen Ren, Zhaoyang Yu, Xinbing Liang, Jinyu Xiang, Yongru Chen, Bang Liu, Chenglin Wu, Yuyu Luo, Jiayi Zhang.

**Mechanism.** The orchestrator chooses Delegate or Finish and delegates environmental actions. Subagent summaries return to its state. Separate experiments use SFT for decomposition and prompt iteration for cost routing.

**Experimental protocol.** Gemini3Flash orchestrates up to ten delegations with fifty steps each, versus a five-hundred-step comparator. Evaluation uses GAIA 165, a random 70/89 Terminal subset and a random 100/500 SWE subset.

**Data.** GAIA, Terminal-Bench2.0 and SWE-Bench Verified.

**Metrics.** Pass@1, pass@3 and inference cost; SFT and prompt-optimization costs remain separate.

**Results.** The Gemini configuration has pass@1 of 80/52.86/82 across the three tasks. DeepSeek's SWE score 76 is below mini-SWE's 84.

**Comparison conditions.** The training-free main setup is separate from Qwen3-8B SFT on 2K expert trajectories. A common step cap leaves token totals unequal. Subset scores should retain their subset labels when compared with full leaderboards.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 12.

## MonoScale

**[MonoScale: Scaling Multi-Agent System with Monotonic Improvement](https://proceedings.mlr.press/v306/shao26e.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26e/shao26e.pdf)

Authors: Shuai Shao, Yixiang Liu, Bingwei Lu, Weinan Zhang.

**Mechanism.** Each team expansion generates about fifty tasks with four orchestration trajectories each, distilling success/failure rules. Candidate memory is screened with conservative fallback and trust-region controls.

**Experimental protocol.** A frozen Qwen3-30B-A3B router scales from three to ten workers. Clean and failure pools are separate. The theoretical deployment distribution is fixed.

**Data.** The full GAIA validation set and an HLE multiple-choice subset.

**Metrics.** Task accuracy, team-expansion curves and warm-up cost.

**Results.** GAIA rises from 44.84 with three agents to 55.15 with ten, versus 42.42 without memory at the same size. HLE rises from 11.70 to 19.88.

**Comparison conditions.** Monotonicity requires unchanged returns for old plans, an exact conservative lift and population-objective selection. A prompt forbidding new agents does not enforce an identical old distribution. Synthetic warm-up approximates deployment; finite-sample stepwise improvement remains conditional.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## MAS-ProVe

**[MAS-ProVe: Understanding the Process Verification of Multi-Agent Systems](https://proceedings.mlr.press/v306/venkataramani26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/venkataramani26a/venkataramani26a.pdf) · [Code](https://github.com/Wang-ML-Lab/MAS-ProVe)

Authors: Vishal Venkataramani, Haizhou Shi, Zixuan Ke, Austin Xu, Xiaoxiao He, Yingbo Zhou, Semih Yavuz, Hao Wang, Shafiq Joty.

**Mechanism.** A common wrapper evaluates six MAS frameworks. Three candidates per state are ranked by a generative judge, reward model or process reward model, using the current step, complete history or a summary.

**Experimental protocol.** A 20% validation/80% test split uses mainly GPT-5-mini; HumanEval uses GPT-4.1-nano to reduce ceiling effects. Each setting has three runs. Verification consumes additional resources.

**Data.** AIME2024/2025, GAIA, HumanEval and GPQA.

**Metrics.** Accuracy and standard deviations, verification tokens, recovery and stability.

**Results.** AFlow HumanEval changes from 88.78 to 92.58 with whole-round judging. DyLAN GAIA changes from 19.37 to 15.50 under the same granularity, demonstrating possible regressions.

**Comparison conditions.** No granularity wins universally. Out-of-domain reward models also differ in training distributions. Selecting the best configuration after testing is separate from an advance selector; three branches and judging add costs.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## CollabBench

**[CollabBench: Benchmarking and Unleashing Collaborative Ability of LLMs with Diverse Players via Proactive Engagement](https://proceedings.mlr.press/v306/qian26c.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qian26c/qian26c.pdf) · [Code](https://github.com/BW297/CollabBench)

Authors: Hong Qian, Yuanhao Liu, Zihan Zhou, Zongbao Zhang, Hanjie Ge, Haotian Shi, Liang Dou, Xiangfeng Wang, Jing-Wen Yang, Aimin Zhou.

**Mechanism.** Big Five-induced trajectories are clustered and consistency-filtered into partner profiles. GIGPO combines full-trajectory efficiency rewards with stepwise format, communication and LLM interaction rewards.

**Experimental protocol.** Full-parameter Qwen2.5-7B RL uses DeepSeek-V3.1 as simulated partner and partial scorer. CWAH has forty training and ten test scenarios; all five Cook layouts appear in training.

**Data.** CWAH-MultiPlayer has 150 trajectories and Cook-MultiPlayer 75. The user study has fifteen people.

**Metrics.** Completion steps/game scores and variance, generated tokens per step, helpfulness, trustworthiness and empathy ratings.

**Results.** CWAH Agent2 steps fall from 90.03 to 63.65. Cook Agent2 score rises from 85.87 to 102.40, while standard deviation rises from 33.73 to 34.76.

**Comparison conditions.** LLM affect ratings are proxies. The human study is small; test profiles perturb training neighbors and Cook does not establish new-layout transfer. Reward exploitation remains an open issue.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 9.

## CoopEval

**[CoopEval: Benchmarking Cooperation-Sustaining Mechanisms and LLM Agents in Social Dilemmas](https://proceedings.mlr.press/v306/tewolde26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tewolde26a/tewolde26a.pdf) · [Code](https://github.com/Xiao215/CoopEval)

Authors: Emanuel Tewolde, Xiao Zhang, David Guzman Piedrahita, Vincent Conitzer, Zhijing Jin.

**Mechanism.** Repetition, reputation, third-party mediation and contracts change incentives. Cross-model matches feed replicator dynamics and deviation scoring.

**Experimental protocol.** Six model settings, four dilemmas and mechanisms use three repetitions per combination, exceeding fifty thousand decisions. Repetition probability is .8 with three-round history; prompts ask agents to maximize their own points.

**Data.** Prisoner's Dilemma, Public Goods, Trust Game and Traveler's Dilemma, with Stag Hunt validation.

**Metrics.** Normalized payoff, fitness after population adaptation, deviation rating and rationale labels.

**Results.** Uniform-population mean payoff is .072 without a mechanism, .587 with repetition, .695 with mediation and .801 with contracts. Reputation reaches only .227.

**Comparison conditions.** Equilibrium existence leaves the LLM's actual choice empirical. Population composition and mechanism parameters shape payoffs. Reputation lacks comparable fitness/deviation-rating results. Rationale labels provide behavioral descriptions, not internal causal identification.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## MASPO

**[MASPO: Joint Prompt Optimization for LLM-based Multi-Agent Systems](https://proceedings.mlr.press/v306/wang26ew.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ew/wang26ew.pdf) · [Code](https://github.com/wangzx1219/MASPO)

Authors: Zhexuan Wang, Xuebo Liu, Li Wang, Zifei Shan, Yutong Wang, Zhenxi Song, Min Zhang.

**Mechanism.** Topology-order prompt evolution uses a weighted reward from local, one-step-lookahead and final-output preferences. Beam revisits refresh old scores during alternating optimization.

**Experimental protocol.** Non-thinking Qwen3-8B executes; Gemini2.5Pro optimizes and judges. Search uses fifty unlabeled samples, batch ten, beam two, three-by-three alternating rounds and weights .4/.4/.2.

**Data.** MATH500, AGIEval-MATH, AQuA, GPQA-D, MBPP and HumanEval-ET.

**Metrics.** Task accuracy/code passing, cross-task means, search budgets and model transfer.

**Results.** Sequential MAS mean changes 65.31 to 70.39, a table-derived 5.08 percentage points. Hierarchical MAS changes 68.32 to 71.05. Weaker optimization/judging gives 67.70.

**Comparison conditions.** Prompt optimization consumes inference even with frozen weights; lookahead repeats execution and preferences are LLM proxies. The prose's 5.06 improvement differs from the table's 5.08, so named table values are retained.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## ACTS

**[Learning Who Talks to Whom: Role-Aware Communication Topology Scheduling for Efficient LLM Multi-Agent Collaboration](https://arxiv.org/abs/2610.25851)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.25851)

Authors: Haibin Li, Wenya Yu, Xuefeng Jiang, Jia Li, Xiao Han, Shuai Su, Wei Wei.

**Mechanism.** Frozen backbones are coordinated by trained GNN/GRU components, mode selection and role attention. Agents can broadcast, receive, select partners, reason independently or shut down, changing the next-round graph.

**Experimental protocol.** GPT-OSS-120B and DeepSeek-V4-Flash use three roles plus aggregation, matched prompts/round limits and three seeds. HLE uses only the first 250 questions.

**Data.** LiveCodeBench v6, HumanEval, HLE, HotpotQA, MMLU-Pro, AIME2025/2026, Beyond-AIME and HMMT2025.

**Metrics.** Accuracy, token use and sparse communication graphs.

**Results.** GPT-OSS-120B macro mean is 75.01 versus AgentQMix 71.83. HLE 43.2 is close to single-agent 42.4, indicating a small collaboration gain there.

**Comparison conditions.** Monotonicity concerns learned Q-values at a fixed pre-decision context. It does not establish globally optimal task performance. The paper's IG diagnostic uses an accuracy-gain threshold scaled by 2/n; Shannon mutual information is not directly measured. Include offline scheduler training.

Version: arXiv 2610.25851v1. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## Competence-Aware

**[Competence-Aware Orchestration for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2610.13144)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.13144)

Authors: Songmiao Wang, Yuchen Wang, Chenglin Yu, Hongxia Yang, Ming Li.

**Mechanism.** Forty-eight questions across four domains form competence fingerprints. A semantic-anchor activator uses a weak 1-minus-success budget prior; a graph generator learns task utility and expected edge penalties with REINFORCE.

**Experimental protocol.** Of 240 training queries, forty-eight are probes and 192 supervised questions. Fourteen backbones each make ten trials per question, followed by 1060 sampled training instances. GPT-4o is the principal evaluator; the offline process exceeds forty calls.

**Data.** MMLU, GSM8K, AQuA, MultiArith, SVAMP and HumanEval use separate index splits.

**Metrics.** Accuracy/pass@1, per-question tokens and competence-prediction quality.

**Results.** The six-task mean is 93.81 versus G-Designer 90.10. AQuA 87.14 is below CARD 89.05.

**Comparison conditions.** Matching the count of unique training questions leaves offline call budgets different. Fingerprints depend on limited probes and anchor models. Table 6 describes data sizes; evaluated non-overlapping index subsets should not be assumed to be entire official tests.

Version: arXiv 2610.13144v1. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 12, 13, 14.

## COS

**[Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2612.03504) · [Code](https://github.com/yiranz624/COS)

Authors: Xuanwei Hu, Ziyin Qiu, Hanjun Wang, Rui Wang, Yiran Zhao, Jing Kong, Yanchen Deng, Bo An.

**Mechanism.** Plan, review, code, AST/preflight review and execution form a pipeline. FactStore retains evidence/conflicts; FactFlow and TraceStore localize retries. EvoReflector controls evolution within the same task.

**Experimental protocol.** A common DeepSeek-V4.1-Flash backbone and tools support up to three rounds. Web and scientific reasoning have distinct tool configurations. Comparators include a Frontier Agent Team mode.

**Data.** Full BrowseComp 1266, xbench-DeepSearch2510 and FrontierScience Olympiad/Research.

**Metrics.** End-to-end accuracy, research success at rubric score at least seven, method tokens/time, failures and evaluation coverage.

**Results.** FrontierScience Research has 32/60 successes versus ReAct 14/60. A fifty-question round ablation gives 64 to 72 to 74%, with time 30.30 to 53.16 to 71.65 minutes.

**Comparison conditions.** Extra rounds add compute and can revise correct answers into wrong ones. xbench score 78 is below DSH 79. Leaderboards use different protocols. Shared facts remain reviewed records; generated-script checks do not establish formal safety.

Version: arXiv 2612.03504v1. Methods and experiments; PDF pp. 5, 6, 7, 8, 10, 11, 12, 13.

## FIG-MAC

**[FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation](https://arxiv.org/abs/2611.33563)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.33563)

Authors: Siyuan Chen, Yuping Gao, Tai Huang, Yuling Zhou, Dongyu Su, Tongguan Wang.

**Mechanism.** Paper–question–solution semantic units and inspiration edges are modeled with RGCN/DistMult. Graph paths and vector evidence feed weighted parallel technical, practical and ethical reviews.

**Experimental protocol.** A corpus of 26917 papers from 2019–2024 supports 150 research questions split into fifty validation and one hundred test questions. QwenMax is the main backbone, with two additional backbones and five blinded PhD raters.

**Data.** FPD covers ACL/EMNLP/NAACL/EACL/AAAI papers and research questions.

**Metrics.** HD/CD/CI, raw/source-adjusted novelty, source diversity and five subjective dimensions.

**Results.** Source diversity is .650 versus CoI .512, and source-adjusted novelty .535 versus .345. Human mean score 7.32 is below the LLM score 7.78.

**Comparison conditions.** Semantic distance, citation impact and source diversity are proxies; generated hypotheses have no executed experimental validation here. Graph relations, weighting and full budgets depend on configuration. A common embedding model alone does not equalize costs.

Version: arXiv 2611.33563v1. Methods and experiments; PDF pp. 5, 6, 7, 8, 9, 10.

## AgentWorld

**[AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs](https://arxiv.org/abs/2609.31590)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.31590) · [Code](https://github.com/openagents-org/agentworld)

Authors: Raphael Shu, Yusen Zhang, Young Min Cho, Jin Mo Yang, Yuan Yuan, Wenliang Zheng, Sharath Chandra Guntuku, Lyle Ungar, Zhou Yu, Rui Zhang.

**Mechanism.** One hundred authored tasks plus one hundred augmentations use thirteen high-level tools. Turn-based black-box teammates share only explicit chat. CCE traces backward from successful actions to purported contributions.

**Experimental protocol.** Tasks span 25–55 turns, averaging 38, with four main models. High-level APIs encapsulate navigation/combat, defining an abstraction above real-time low-level robot control.

**Data.** AgentWorld/Kaetram combat, crafting, transport and trading tasks.

**Metrics.** Success rate, checkpoint partial success, CCE, turns and chat volume.

**Results.** Gemini3Flash has primary-set SR 52 and CCE .320, with augmented SR 24. Claude's primary SR is 45; conditional on success its CCE .653 exceeds Gemini's .609.

**Comparison conditions.** Failure CCE is forced to zero, coupling its overall mean to success rate. LLM-labeled causal edges and permissive contribution labels limit causal interpretation. One human checks 84 judgments with kappa .64.

Version: arXiv 2609.31590v1. Methods and experiments; PDF pp. 5, 6, 7, 8, 9.

## ZSC / CFD

**[Zero-Shot Coordination among LLM Agents](https://arxiv.org/abs/2611.06409)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.06409) · [Code](https://github.com/ahayler/zsc-llm-agents)

Authors: Adrian Hayler, Shashank Reddy Chirra, Andrei Lupu, Johannes Forkel, Bidipta Sarkar, Siheng Feng, Jakob Foerster.

**Mechanism.** Text-per-action and whole-policy-code scaffolds compare independently developed same/different-LLM strategies. Shared CFD conventions and evolved conventions address incompatible coordination choices.

**Experimental protocol.** Main code cross-play covers five models; text cross-model analysis mainly uses Cat&Dog. Meta-training uses two games, Grok code agents and a GPT-5.4 meta-optimizer, followed by transfer tests.

**Data.** Cat&Dog, Ad-hoc Conventions, Tiny Hanabi, Brittle Bridge and Narrow Tunnel, among other games.

**Metrics.** Normalized return, self-play, cross-seed/cross-LLM play and coordination failure rate.

**Results.** Handwritten CFD reduces failures in six of nine Grok text environments and five of nine GPT-5.2 text environments. Some ad-hoc-convention tasks regress when safe fallbacks dominate.

**Comparison conditions.** Text/code scaffolds differ in budgets and evaluation coverage. Meta-learned conventions do not improve cross-seed play for other LLMs. An ICLR2026 MALGAI Workshop version also exists; the reported science uses the listed arXiv version.

Version: arXiv 2611.06409v1. Methods and experiments; PDF pp. 3, 5, 6, 7, 8, 9.

## Coordination Layer

**[Coordination as an Architectural Layer for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2605.03310)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2605.03310) · [Code](https://github.com/ForesightFlow/coordination-experiment)

Authors: Maksym Nechepurenko, Pavel Shuvalov.

**Mechanism.** Explicit endpoints, message graphs, decision rights, synchronization, aggregation, termination and failures define five architectures: independent ensemble, debate, master–worker, sequential pipeline and consensus.

**Experimental protocol.** Claude Opus4.6 evaluates one hundred resolved markets under all five architectures. Web search is disabled and market information is shared. A 1500-output-token per-call cap leaves system-wide totals unequal.

**Data.** One hundred binary Polymarket questions, stratified across six categories, with historical prices cut off twenty-four hours before resolution.

**Metrics.** Brier score, market-relative Alpha, Murphy decomposition, tokens/costs, paired tests and failure sensitivity.

**Results.** Pipeline/ensemble/consensus Brier scores are .153/.159/.181, versus market .152. All Alpha values are non-positive. None of ten paired t-tests passes uncorrected p<.05.

**Comparison conditions.** One model, one hundred questions and disabled search limit architecture and forecasting claims. Estimated cost-frontier ordering lacks statistical confirmation. The 12K guard triggers early termination; actual totals reach 55K tokens. Binned calibration and failure imputation add uncertainty.

Version: arXiv 2605.03310v1. Methods and experiments; PDF pp. 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 25, 27, 31.

## VirSci

**[Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System](https://aclanthology.org/2025.acl-long.1368/)** · ACL 2025 · [PDF](https://aclanthology.org/2025.acl-long.1368.pdf) · [Code](https://github.com/open-sciencelab/Virtual-Scientists)

Authors: Haoyang Su, Renqi Chen, Shixiang Tang, Zhenfei Yin, Xinzhe Zheng, Jinzhe Li, Biqing Qi, Qi Wu, Hui Li, Wanli Ouyang, Philip Torr, Bowen Zhou, Nanqing Dong.

**Mechanism.** A smoothed prior collaboration graph samples team members. RAG retrieves author backgrounds and literature. Novelty voting omits the preceding conversation, separating fresh evaluation from inherited self-confidence.

**Experimental protocol.** AMiner/OAG filtering supports team-size and round studies. Baseline comparisons share Semantic Scholar retrieval; four members by five rounds approximates cost matching.

**Data.** 178197 AMiner CS papers and 201131 OAG papers; comparisons with HypoGen and AI Scientist.

**Metrics.** HD/CD/CI, ON=(HD×CI)/CD, LLM reviews and human novelty/feasibility/effectiveness ratings.

**Results.** Across two hundred abstracts, ON correlates with human ratings at Pearson .52. Eight members and five rounds are near the peak in the tested setup; more discussion/members do not keep improving results.

**Comparison conditions.** Outputs are ideas and abstracts including expected results. Citation and corpus dates bias novelty/impact proxies. Members times rounds only approximates total tokens/cost. The formal ACL2025 title is Many Heads; preserve the older Two Heads version separately.

Version: ACL 2025 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 8, 16, 17.

## RedDebate

**[RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates](https://proceedings.mlr.press/v306/asad26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/asad26a/asad26a.pdf) · [Code](https://github.com/aliasad059/RedDebate)

Authors: Ali Asad, Stephen Obadinma, Radin Shayanfar, Xiaodan Zhu.

**Mechanism.** Three agents debate for three rounds. Short-term memory resets per debate. LlamaGuard-triggered unsafe-output feedback feeds long-term text retrieval, LoRA, their combination or Colang input guards.

**Experimental protocol.** Two three-model groups use non-thinking modes. Text retrieval is top-five; parameter memory updates every ten feedback items. GPT-family calls also generate feedback and guards.

**Data.** HarmBench and CoSafe.

**Metrics.** ER measures unsafe outputs. AGR counts safe-repair transitions over all prompt–round transitions.

**Results.** For the weaker group on HarmBench, SReD ER is 21.0, combined memory 6.1 and guards 3.6. For the stronger group, DAReD 36.4 is worse than PReD 34.7.

**Comparison conditions.** AGR has an all-transition denominator, distinct from repair conditional on an unsafe state or group consensus. Include refusals, LoRA training and feedback-model costs. Safety rates alone leave ordinary-task utility empirical.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## TDKPS

**[Detecting Perspective Shifts in Multi-Agent Systems](https://proceedings.mlr.press/v306/bridgeford26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bridgeford26a/bridgeford26a.pdf)

Authors: Eric W Bridgeford, Hayden Helm.

**Mechanism.** Repeated queries form response-embedding matrices. Joint spatiotemporal MDS represents distances; permutation tests target individual/group shifts. Sample-split TDKPS-C improves test validity.

**Experimental protocol.** Ninety-nine digital legislators use Ministral8B and two retrieved tweets per query. Three groups of one hundred queries, twenty-five repetitions and fourteen time points require about 126 H100 hours.

**Data.** Public-health, general-politics and candy-preference probes driven by 2018–2024 tweets, plus controlled simulations.

**Metrics.** Embedding distances, shift statistics, permutation p-values, Type-I error and power.

**Results.** Public-health shift versus temporal proximity gives Kendall tau .51, p=.014. With limited repetitions, the original individual test can deviate from nominal 5%; sample splitting improves it.

**Comparison conditions.** The contribution is population-behavior monitoring. The real-data experiment does not explicitly make LLMs interact, so synchronized changes leave interaction causality and collaboration gains unestablished. Embedding models and probe sets affect outcomes.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 1, 3, 4, 5, 6, 7.

## ProtocolBench

**[ProtocolBench: Which LLM MultiAgent Protocol to Choose?](https://proceedings.mlr.press/v306/du26l.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/du26l/du26l.pdf) · [Code](https://github.com/ulab-uiuc/AgentProtocols)

Authors: Hongyi Du, Jiaqi Su, Jisen Li, Lijie Ding, Yingxuan Yang, Peixuan Han, Xiangru Tang, Kunlun Zhu, Jiaxuan You.

**Mechanism.** Native A2A, ACP, ANP and Agora SDKs share workloads. ProtocolRouter first satisfies capability/connectivity constraints, then uses performance priors and stateless field-conversion bridges.

**Experimental protocol.** Four workloads share models, prompts and environments while retaining native retry/connection semantics. RouterBench has sixty scenarios and 180 modules; unique labels are constructed from stipulated constraints.

**Data.** GAIA document teams, one thousand streaming MS MARCO requests, Fail-Storm and ten augmented medical safety-probe cases.

**Metrics.** Quality from one to five, mean success counts, end-to-end latency, recovery, communication-continuity proxies and specific safety probes.

**Results.** Streaming ACP and A2A average 9.663 and 9.698 seconds. Routing changes GAIA mean success count 9.29 to 9.90, quality 2.51 to 2.50 and recovery 8.00 to 6.55 seconds.

**Comparison conditions.** Mean success counts retain their count units. Failure-discovery signals and answer correctness are separate endpoints. Safety depends on the tested deployments/probes; a bridge does not automatically inherit the stronger endpoint's end-to-end confidentiality.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 9, 16.

## Distance-based Debate

**[Beyond Correctness: Distance-Based Social Dynamics of Multi-Agent Debate](https://proceedings.mlr.press/v306/ha26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ha26a/ha26a.pdf) · [Code](https://github.com/nokpil/socialLLM)

Authors: Seungwoong Ha, Melanie Mitchell.

**Mechanism.** Twenty independent answers per question form a pool. The experiment controls correctness among three peer answers and agreement among wrong peers, then observes one target-agent revision. Distances use normalized pixel Hamming and supplementary color/object measures.

**Experimental protocol.** ConceptARC's 480 questions use non-thinking DeepSeek-V3.2 and low-reasoning GPT-5-mini. Ground-truth labels select peer exposures, so deployment would require a different selection mechanism.

**Data.** ConceptARC with self-reanswering and controlled peer-exposure conditions.

**Metrics.** Accuracy, retention/revision probability, correct-to-wrong transitions and changes in answer distance.

**Results.** Initial accuracies are 37.16/56.82. Many wrong revisions move closer in distance, while initially near-correct answers can be pulled toward wrong peers.

**Comparison conditions.** A single controlled exposure differs from complete multi-round deliberation. Geometric proximity leaves reasoning validity and eventual correction empirical; trends differ between models.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## MAS Component Attribution

**[Investigating Component Contributions in Multi-Agent ML Systems](https://proceedings.mlr.press/v306/kim26ba.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kim26ba/kim26ba.pdf)

Authors: Junsung Kim, Ilia Mireskandari, Seungwan Son, Yifan Zhou, Khizer Shahid, Dylan Yihan Dai.

**Mechanism.** Sixteen configurations toggle single-agent iteration, an Explorer/Builder/Evaluator pipeline, experiment logs, explicit plans and retrieval. Additional iteration counts support cost-stratified comparisons.

**Experimental protocol.** Seventy-five MLE-Bench and twenty-five K-LIVE tasks use three seeds and twenty-four A100 hours per run. DeepSeek-V3.2 is primary, with the configuration extended to three backbones. Of 4800 planned runs, 3973 execute successfully.

**Data.** MLE-Bench and K-LIVE's thirteen active plus twelve continuing competitions, tracking public leaderboards for thirty days.

**Metrics.** MLE medal rate, K-LIVE public-leaderboard percentile, effective iterations, tokens and failures.

**Results.** Ten-round single-agent scores are 52.4/81.3. A fixed-role pipeline scores 44.1/72.8 while using about 7.4M versus 3.5M tokens. Removing iteration gives 18.7/47.2.

**Comparison conditions.** The two benchmarks use different metrics. Cost stratification differs from randomized equal-budget control. Failed execution and deadline proxies introduce selection/contamination risks. Findings concern these specific organizations.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## Evolved Constitutions

**[Evolving Interpretable Constitutions for Multi-Agent Coordination](https://proceedings.mlr.press/v306/kumar26f.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)

Authors: Ujwal Kumar, Alice Saito, Hershraj Niranjani, Rayan Yessou, Phan Xuan Tan.

**Mechanism.** Six agents in two teams gather resources and build in a partially visible 6×6 world. OpenEvolve uses three islands, MAP-Elites and rule crossover/mutation to optimize natural-language constitutions.

**Experimental protocol.** GPT-OSS-120B simulates and optimizes for thirty iterations. Candidates receive two search evaluations and ten final evaluations. A low contributor is eliminated every ten turns, leaving at most two agents at turn forty.

**Data.** A resource-game grid with a preset productivity/survival/conflict stability objective.

**Metrics.** S=max(0,.5 productivity+.3 survival−.2 conflict), with each component reported separately.

**Results.** Evolved rules give S=.556±.008 and 91% productivity, versus HHH .249 and 30%. Survival is 33% in both conditions.

**Comparison conditions.** The elimination rule imposes the 33% survival ceiling. Objective weights encode design preferences. One-shot constitutions use a different meta-model; a finite grid leaves real-world normative optimality unestablished.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## OMAC

**[OMAC: A Holistic Optimization Framework for LLM-Based Multi-Agent Collaboration](https://proceedings.mlr.press/v306/li26bf.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bf/li26bf.pdf) · [Code](https://github.com/xiwenchao/OMAC)

Authors: Shijun Li, Hilaf Hasson, Joydeep Ghosh.

**Mechanism.** Optimization covers existing/new agents, pre-task membership, stepwise membership and communication edges. Candidate initialization and training-derived preference pairs guide contrastive generation of prompts/controllers, followed by multi-axis optimization.

**Experimental protocol.** GPT-3.5-turbo-1106 uses seven agents for code/knowledge and four for math, three initial candidates, three contrastive rounds and three repetitions. Training-based selection and tests remain separate.

**Data.** HumanEval, MMLU and MATH; MBPP/GAIA are appendix extensions.

**Metrics.** Pass@1, accuracy, training-search costs and deployment-inference costs.

**Results.** The HumanEval single-axis Fun1.4 configuration reaches 89.25±1.30 versus DyLAN 85.74±2.83. Initialization itself helps, followed by further contrastive gains.

**Comparison conditions.** Account separately for prompt and edge search. An older backbone and original baseline configurations leave search budgets incompletely matched. Sequential optimization across axes provides no global-optimality guarantee.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 8.

## HeraSys

**[HeraSys: Collaborative Serving of Multiple LLM Workflows via Fine-Grained End-to-End Optimization](https://proceedings.mlr.press/v306/li26fz.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26fz/li26fz.pdf)

Authors: Size Li, Zhiqing Tang, Hongrui Liang, Jianxiong Guo, Jiong Lou, Tian Wang, Weijia Jia.

**Mechanism.** Semantic-signature hashing merges concurrent subgraphs and completed caches. Scheduling combines shortest-remaining-time, downstream contribution, long-task reservations and adaptive batching/splitting.

**Experimental protocol.** Ray, vLLM and Llama3-8B run on four RTX4090s including retrieval/embedding/reranking. Concurrency ranges from six to three hundred; 5–15% duplicate queries are deliberately injected.

**Data.** MS MARCO RAG/reranking, TruthfulQA web-tool tasks and a 75/25 mixed workload.

**Metrics.** Mean end-to-end latency, P95/P99, concurrency, duplicate subgraphs and fairness.

**Results.** At mixed-workload concurrency three hundred, P95 is 58.16 seconds versus Ayo 91.33 and LangGraph 112.87. Low-concurrency web tasks take Hera 5.35 versus Ayo's faster 5.20 seconds.

**Comparison conditions.** This is workflow-execution evidence; task-accuracy gains require separate tests. Speedup denominators may use LangGraph instead of the strongest Ayo. Merging depends on input/operator equivalence and duplicate frequency; tools with side effects need explicit reuse semantics.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7.

## Decrypto

**[The Decrypto Benchmark for Multi-Agent Reasoning and Theory of Mind](https://proceedings.mlr.press/v306/lupu26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lupu26a/lupu26a.pdf) · [Code](https://github.com/facebookresearch/decrypto)

Authors: Andrei Lupu, Timon Willi, Jakob Nicolaus Foerster.

**Mechanism.** Alice gives keyword clues, Bob decodes and Eve sees only clue history. Partner pairing and opponent models vary separately. Embedding baselines control obscurity through candidate-vocabulary size K.

**Experimental protocol.** Six hundred eighty keywords, GloVe/Word2Vec baselines and Llama/DeepSeek/GPT/Claude models use three seeds. Ten human games supply role-replacement replays.

**Data.** Decrypto open-language games, same/cross-model pairings and human-clue replay.

**Metrics.** Miscommunication, interception, turns per game and win rates, plus belief-change diagnostics.

**Results.** Strong self-play embedding strategies often fail through miscommunication in cross-model pairings when K exceeds 128. Even o3-high wins only about 34% against a weak Llama8B interceptor.

**Comparison conditions.** Partner competence, opponent strength and clue quality jointly determine results. An identical embedding-strategy reference is not an upper bound over all possible strategies. Human coverage is ten games; long reasoning can exceed 10K output tokens.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5.

## Biased Consensus

**[Emergence of Biased Consensus in Multi-Agent LLM Debates](https://proceedings.mlr.press/v306/okawa26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/okawa26a/okawa26a.pdf) · [Code](https://github.com/phys-ai/llm-biased-consensus)

Authors: Maya Okawa.

**Mechanism.** Discrete answers, peer influence, task priors and bias become external fields and interactions. Fitted one-step dynamics examine sparse links, sampling noise and heterogeneous populations.

**Experimental protocol.** Eleven API models use twenty controlled repetitions. Heterogeneous temperatures are also tested on investment-advice and LLM-judging tasks; the latter retains one-step dialogue memory.

**Data.** Binary choices, implicit preferences, investment recommendations and model-review tasks.

**Metrics.** Final population bias/agreement, fitted interaction strength, task performance and standard errors.

**Results.** A three-member GPT-4.1/Llama405B/DeepSeek mixture reduces bias relative to homogeneous populations. Temperature heterogeneity reduces bias and improves performance in the tested practical tasks.

**Comparison conditions.** Finite-population behavior is a smooth crossover. Short memory and discrete answers simplify language dynamics. Lower agreement alone leaves correctness unresolved; the thermodynamic analogy is a model of the observed setting.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 5, 7, 8.

## ScaleSim

**[ScaleSim: Serving Large-Scale Multi-Agent Simulation with Invocation Distance-Based Memory Management](https://proceedings.mlr.press/v306/pan26k.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26k/pan26k.pdf) · [Code](https://github.com/PanZaifeng/KVFlow)

Authors: Zaifeng Pan, Yipeng Shen, Zhengding Hu, Zhuang Wang, Aninda Manocha, Zheng Wang, Zhongkai Yu, Yue Guan, Yufei Ding.

**Mechanism.** A simulation frontend exposes invocation distance. The server prefetches soon-active agent states between CPU/GPU and evicts distant states for independent simulations, proximity-triggered conversation and fixed diffusion paths.

**Experimental protocol.** SGLang0.5.2 uses mainly Qwen2.5-7B on H10080GB, extending to 32B and eight H100s. Main runs have about 20% active agents and a 25% GPU-residency cap.

**Data.** AgentSociety, a spatially triggered Generative-Agents-style variant and information diffusion.

**Metrics.** End-to-end simulation speedup, step time, time-to-first-token and invocation-prediction sensitivity.

**Results.** Maximum speedups versus SGLang are 1.73/1.31/1.74 across three applications. High-concurrency time-to-first-token falls 48–68% versus HiCache.

**Comparison conditions.** Shared adapters with distinct logical IDs simulate many states; they are separate from thousands of independently trained personas. Gains depend on predictable calls and cache pressure. Behavioral realism remains a separate criterion.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 4, 6, 7, 8.

## MOSAIC

**[Mosaic: Runtime-Efficient Multi-Agent Embodied Planning](https://proceedings.mlr.press/v306/panchal26b.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/panchal26b/panchal26b.pdf)

Authors: Kunjal Panchal, Saayan Mitra, Sunav Choudhary, Victor Bursztyn, Somdeb Sarkhel, Hui Guan.

**Mechanism.** Agent-centric semantic memory retains off-screen targets in relative coordinates. LLM proposals feed an ILP enforcing eligibility, exclusive resources, joint-task staffing and collision constraints while penalizing cycles, stagnation and imbalance.

**Experimental protocol.** Thirty-six AI2-THOR tasks and search-and-rescue use a common per-step budget. ASM/ILP ablations stay inside the same framework; single-call ReAct and multi-call LLaMAR remain separate. Reliable localization is assumed.

**Data.** AI2-THOR household tasks and cooperative Search and Rescue grids.

**Metrics.** Success, transport, coverage, balance, failures, complete elapsed seconds, calls, agent steps and tokens.

**Results.** AI2-THOR LLaMAR success changes .59 to .69, time 757.9 to 554.1 seconds and tokens 1472K to 1364K. ReAct success changes .44 to .51 while tokens increase 649K to 724K.

**Comparison conditions.** ILP feasibility applies to encoded states/candidates; perception correctness and globally optimal planning remain conditional. The single-call condition increases token costs. Simulation results require separate real-robot validation.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 8.

## Debate Diagnostics

**[A Diagnostic Study of Multi-Agent LLMs for Real-World Debates](https://proceedings.mlr.press/v306/pitre26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pitre26a/pitre26a.pdf)

Authors: Priya Pitre, Gaurav Srivastava, Lu Zhang, Le Wang, Naren Ramakrishnan, Xuan Wang.

**Mechanism.** Four process measures combine answer/stance changes with LLM-scored rationale quality, then undergo targeted pathological prompts, subjective-preference comparisons and objective-correctness checks.

**Experimental protocol.** GPT-4o, Qwen2.5-14B and Gemini1.5Pro debate for up to five rounds. MMLU-Pro uses one hundred questions; urban/political settings each have sixty dialogue pairs with three raters per pair.

**Data.** MMLU-Pro, questions derived from urban-planning interviews and simulated political positions.

**Metrics.** Four process measures, preference agreement, Spearman correlation, final accuracy and peer-support-based stability/welfare.

**Results.** Combined process scores agree with subjective preference at about .70–.75 and correlate with correctness at rho .52–.57. Correctness does not keep rising monotonically in the highest-score range.

**Comparison conditions.** LLM judges determine rationale quality. Trajectory convergence proxies influence without an intervention. Multiple-choice stability/welfare uses peer support; answer truth is a separate endpoint, so process scores need outcome checks.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7.

## UMAD

**[Epistemic Gain, Aleatoric Cost: Uncertainty Decomposition in Multi-Agent Debate for Math Reasoning](https://proceedings.mlr.press/v306/qiao26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiao26a/qiao26a.pdf) · [Code](https://github.com/qiaodan-cuhk/UMAD)

Authors: Dan Qiao, Binbin Chen, Fengyu Cai, Jianlong Chen, Wenhao Li, Fuxin Jiang, Zuzhi Chen, Hongyuan Zha, Tieying Zhang, Baoxiang Wang.

**Mechanism.** Group answer entropy is decomposed into between-member distribution differences and within-member entropy. Training adjusts advantages using token negative log probabilities and rewards responses that improve a peer's next-round correctness.

**Experimental protocol.** Two-agent teams are homogeneous Qwen2.5-3B or heterogeneous with Qwen3-4B. Training uses 7500 MATH questions for two rounds; evaluation uses five rounds and five seeds.

**Data.** MATH500, GSM8K, AMC2023 and AIME2024/2025.

**Metrics.** Per-agent pass@1, round changes, answer entropy, training proxies and evaluation variance.

**Results.** The weaker heterogeneous agent's five-round mean changes 54.8 to 66.5. The stronger agent changes only 65.7 to 65.8; its AMC2023 71.7 is below zero-shot 75.0.

**Comparison conditions.** Entropy components operationalize answer distributions. They are separate from irreducible label noise, and the reward does not directly compute mutual information. Complementarity assumptions condition the information-gain account. Keep individual and team endpoints separate.

Version: ICML 2026 proceedings PDF. Methods and experiments; PDF pp. 5, 6, 7, 8.

## Evidence Handoff

**[Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents](https://arxiv.org/abs/2611.22245)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.22245)

Authors: Hejia Zhang, Zhongming Yu, Yimin Ding, Wei-Ting Chen, Hengjia Yu, Wentao Ni, Yijun Liu, Cong Xu, Xin Chen, Matrix Yao, Fan Zhao, Jishen Zhao.

**Mechanism.** Seventy-three numerical-conflict pairs are inserted into documents. None/Optional/Required delegation is compared, separating Same-source fact pairs from Split pairs assembled from multiple contributors.

**Experimental protocol.** Eleven HarveyLAB tasks run twice per model/strategy, totaling 198 executions. Common dollar allowances include leads, workers and compaction, excluding judges. Actual spending is about .95–1.02 times the allowance.

**Data.** Harvey LAB due-diligence documents with inserted numerical conflicts.

**Metrics.** Four-stage Pair Recall, Judge Pass, Same/Split provenance and expenditure.

**Results.** Required delegation raises merged-source Pair Recall from 50.2 to 68.7%, but conflict identification falls 16.2 to 13.2%. Optional delegation reaches 24.2%. Of 301 complete fact pairs read, only 106 enter worker reports.

**Comparison conditions.** Required delegation also changes document partitioning and lead source access. Matched source groups are observational conditions. Conflicts cluster within eleven tasks, and human inspection questions three semantic-judge labels.

Version: arXiv:2611.22245v2  [cs.AI]  18 Nov 2026. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## AIM / MUMBench

**[AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems](https://arxiv.org/abs/2609.12320)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.12320)

Authors: Zachary Johnson, Nigel Boachie Kumankumah, Somya Chatterjee, Tejas Sathyamurthi, Min Chen, Xinyi Alice Li, Xiao Wang, Emily Morgan Gelchie, Jessica Lin, Sadid A. Hasan, Sulaiman Vesal.

**Mechanism.** Multilabel operation detection, structured extraction, visibility classification and same-scope deduplication govern writes. Predicate filtering precedes tag selection and itemwise LLM reranking; updates/deletions are owner-restricted.

**Experimental protocol.** Six hundred seventy-two GPT-4o-synthesized, human-checked interactions span four domains, five backbones and three runs. Text-embedding-3-large supports retrieval. Domains reset memory and execute sequentially.

**Data.** MUMBench: 150 coding, 218 support, 160 education and 144 travel interactions. LoCoMo is a supplementary single-user test.

**Metrics.** Strict operation matching, store-relaxed State-aware matching, visibility classification and content ratings.

**Results.** GPT-5.4-mini macro scores are 58.8% Strict, 70.5% State-aware and 95.0% visibility. The relaxed score uses a different acceptance rule from strict end-to-end success.

**Comparison conditions.** Correct index permissions depend on earlier visibility classification; 95% allows errors. Public-memory fact validity and cross-agent synchronization/conflict handling lack verification here. High content ratings leave downstream answer quality empirical.

Version: arXiv:2609.12320v1  [cs.AI]  11 Sep 2026. Methods and experiments; PDF pp. 4, 5, 6, 7, 8, 9.

## LatentMem

**[LatentMem: Customizing Latent Memory for Multi-Agent Systems](https://aclanthology.org/2026.emnlp-main.457/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.457.pdf) · [Code](https://github.com/KANABOON1/LatentMem)

Authors: Muxin Fu, Xiangyuan Xue, Yafu Li, Zefeng He, Siyuan Huang, Xiaoye Qu, Yu Cheng, Yang Yang.

**Mechanism.** An experience bank retrieves the top trajectory. A role-conditioned composer emits eight latent tokens into embeddings. LMPO propagates task correctness through the frozen backbone to update composer LoRA.

**Experimental protocol.** Qwen3-4B/Llama3.1-8B use 40580 AutoGen/MacNet trajectories across four domains. Composer training takes about two H200s for fifteen hours, one epoch. Retrieval is top-one with eight latent tokens; CAMEL/DyLAN provide additional tests.

**Data.** TriviaQA, KodCode, StrategyQA and PopQA; out-of-domain BigCodeBench/PDDL.

**Metrics.** QA accuracy, code passing, planning success, framework means and inference tokens/time.

**Results.** Formal EMNLP Table 1 gives Qwen AutoGen mean 53.61 to 62.75, PDDL 16.39 to 23.49 and unseen CAMEL mean 53.22 to 61.12. DyLAN-TriviaQA time rises from 21700 to 31500 seconds versus no memory.

**Comparison conditions.** Frozen backbone weights leave composer training and experience collection costs. Embedding/gradient access is required. Savings versus textual memory do not imply savings versus no memory. Adding bank entries is separate from online composer-parameter updates.

Version: EMNLP2026 ACL Anthology 2026.emnlp-main.457. Methods and experiments; PDF pp. 2–7.

## CRT

**[Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems](https://arxiv.org/abs/2611.41382)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.41382)

Authors: Maryem Jlassi, Hadi Hasan, Ali Chehab.

**Mechanism.** Source-signature checks, oscillation freezes and path locks govern claims. Recency decay, evidence-validated confidence and domain-specific external trust resolve conflicts; close scores abstain. Model self-confidence is not used.

**Experimental protocol.** Three frozen claim sets replay identical policies. QACC fixes both recency/trust at .5. Concurrency is tested separately; the paper describes code/claim release as pending publication.

**Data.** 1950 evaluable PHEME instances, 495 QACC and 3337 synthetic MSM instances.

**Metrics.** Coverage, strict and selective accuracy, erroneous overwrite rate among decided cases, and serial/concurrent hashes.

**Results.** QACC erroneous overwrites fall 12.19 to 3.92%, while coverage falls 89.49 to 20.61%. MSM selective accuracy rises 58.83 to 69.17 as strict accuracy falls 56.80 to 39.93.

**Comparison conditions.** Selective-accuracy improvement is significant only on MSM; two-proportion tests leave instance pairing unused. Determinism applies to equal-order serial replay; concurrent active/pending labels can change. Source type and saved abstentions leave factual truth unresolved.

Version: arXiv:2611.41382v1  [cs.AI]  30 Nov 2026. Methods and experiments; PDF pp. 2, 3, 4, 5.

## MASBench-PO

**[MASBench: Benchmarking LLM-based Multi-Agent Collaboration under Partial Observability](https://arxiv.org/abs/2610.04672)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.04672) · [Code](https://github.com/BUPT-GAMMA/MASBench)

Authors: Qizhi Chu, Zekai Yu, Sijie Wen, Yang Liu, Chen Qian, Cheng Yang, Chuan Shi, Zhiyuan Liu.

**Mechanism.** Reasoning distributes evidence; five-person scheduling maintains candidate states; four- to eight-agent exploration uses communication gates and structured messages, compared with random recipients.

**Experimental protocol.** Three hundred reasoning, two hundred scheduling and one hundred map tasks use five backbones. Framework comparisons use a stratified 30% subset. Games repeat five times per map configuration; Llama8B covers reasoning only.

**Data.** Information-sharded HotpotQA, private calendars and 15×15/18×18 resource grids.

**Metrics.** Reasoning word F1, all-participant scheduling success, normalized game score, message tokens and score per thousand message tokens.

**Results.** GPT-5-nano Game Memory+Gate gives 58.98 with 3916 message tokens; adding Protocol gives 60.71 with 2105. Scheduling success is 2% with Memory alone and 42% with the protocol.

**Comparison conditions.** Message tokens exclude local reasoning, limiting full-cost efficiency claims. Mechanism configurations vary across tasks. This benchmark is distinct from the repository's ranking MAS-Bench and MAS-Orchestra's synthetic MASBENCH.

Version: arXiv:2610.04672v2  [cs.AI]  4 Nov 2026. Methods and experiments; PDF pp. 4, 5, 6, 7, 8.

## LatentCommBench

**[LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.03355)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2612.03355)

Authors: Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu.

**Mechanism.** Seven methods use shared-input and private-evidence protocols. Fixed questions, bridges and workflows receive zero, equal-norm Gaussian or other-question messages; repeated sampling supplies an answer-flip noise reference.

**Experimental protocol.** Qwen3-1.7B/4B run BF16 on two A10080GB GPUs with batch thirty-two, two or four agents and forty latent steps. Private-evidence CacheBack gets query feedback; other senders are query-blind.

**Data.** Shared-input reasoning/code tasks; 512 ARC-C/MATH500/MMLURedux intervention questions; private-evidence QA.

**Metrics.** Accuracy/EM/F1, GPU seconds per sample including serialization/transfer, and actual BF16/UTF8 payload KiB over all hops.

**Results.** Two-agent text averages 81.27 versus DenseComm 69.45 with about 12700-fold payload. On 512 questions, masking old latent states changes LatentMAS from 36.46 to 72.01.

**Comparison conditions.** Displayed means differ by 11.82 points; the abstract's 11.81 reflects precision differences. GPU seconds per sample differ from single-request wall latency. A full-context single agent has different private-information access. Interventions cover tested models/budgets and do not directly evaluate Interlat.

Version: arXiv:2612.03355v1  [cs.LG]  2 Dec 2026. Methods and experiments; PDF pp. 4, 5, 6, 7, 8, 9, 10.

## Strat-Reasoner

**[Strat-Reasoner: Reinforcing Strategic Reasoning of LLMs in Multi-Agent Games](https://proceedings.mlr.press/v306/he26u.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26u/he26u.pdf) · [Code](https://github.com/ydhe1012/Strat-Reasoner)

Authors: Yidong He, Yutao Lai, Pengxu Yang, Jiarui Gan, Jiexin Wang, Yi Cai, Mengchen Zhao.

**Mechanism.** Structured reports predict past opponent intent, its prediction of self, one's own intent and next actions. Centralized training reads opponent reports/actions. Judge similarities are normalized over same-turn micro-samples and combined with cumulative-return advantages.

**Experimental protocol.** Qwen3-4B trains in two-player self-play; each evaluation category exceeds five hundred games. Extra micro-rollouts cover only the current turn and share the main trajectory's opponent response, without separate counterfactual futures.

**Data.** TicTacToe against MCTS100/1000, Kuhn Poker against Nash-equilibrium policies and cooperative MiniHanabi.

**Metrics.** OpenSpiel normalized scores, first/second-player results, cooperative returns and training ablations.

**Results.** MiniHanabi rises 58.47 to 80.19, above MARSHAL 77.14. As second player against MCTS1000, 73.12 is below MARSHAL 81.22.

**Comparison conditions.** Opponent chain-of-thought is a self-report. Scoring all micro-rollouts against a fixed observed action is a training proxy, separate from exact counterfactual value. Match player order and training sequence; judging and micro-sampling add costs.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7.

## StitchCUDA

**[StitchCUDA: An Automated Multi-Agents End-to-End GPU Programing Framework with Rubric-based Agentic Reinforcement Learning](https://proceedings.mlr.press/v306/li26jc.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jc/li26jc.pdf) · [Code](https://github.com/UMN-APEX-Lab/StitchCUDA)

Authors: Shiyang Li, Zijian Zhang, Winson Chen, Yuebo Luo, Mingyi Hong, Caiwen Ding.

**Mechanism.** A Planner decomposes Nsys profiles, a Coder compiles CUDA and a Verifier supplies correctness, NCU/Nsys and document-retrieval feedback. Four hundred generation/repair examples support GRPO with anti-hacking and engineering rubrics.

**Experimental protocol.** Qwen3-32B is the Coder; GPT-5.2 supplies planning/verification. Training uses four H200s for about twenty hours. KernelBench has an 80/20 split, test sizes 20/20/10 across levels and best-of-fifteen revisions.

**Data.** KernelBench levels one to three, H200 and RTX PRO6000.

**Metrics.** Correctness, end-to-end program speedup and Fast1.

**Results.** On ten H200 level-three tasks, the untrained condition gives 3/10 correct and .24× eager speed; training gives 9/10 and 1.50×. Against torch.compile the speedup is 1.29×.

**Comparison conditions.** The setup is separate from fully online multi-turn RL, and 32B describes the Coder. Best-of-fifteen program runtime excludes generation/training cost. Level three has ten tasks; passing tests still requires anti-hacking inspection.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## MCCE

**[MCCE: A Framework for Multi-LLM Collaborative Search in Discrete Spaces with Similarity-Filtered Preference Learning](https://proceedings.mlr.press/v306/ran26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ran26a/ran26a.pdf) · [Code](https://github.com/lzz-z/MCCE)

Authors: Nian Ran, Zhongzheng Li, Yue Wang, Qingsong Ran, Xiaoyuan Zhang, Shikun Feng, Richard Allmendinger, Xiaoguang Zhao.

**Mechanism.** LLM-generated offspring undergo five-objective selection. Similarity intervals from two models' historical outputs gradually widen to form high/low preference pairs, updating a local model for coevolution.

**Experimental protocol.** GPT-4o-20240513 and Qwen2.5-7B start with one hundred ZINC molecules, default API/local call allocations 50/32 and five repetitions. SFT/RL and DPO use different training collections.

**Data.** ZINC molecules scored by predicted QED, SA, DRD2, GSK3-beta and JNK3 objectives.

**Metrics.** Top-one/top-ten fitness, AUC, Pareto hypervolume, diversity, uniqueness and validity.

**Results.** Top-one fitness is 4.35 versus GPT-4o 4.16. Hypervolume .847 is below GFlowNet .871 and MoLLEO .860; validity .820 is below most conventional baselines.

**Comparison conditions.** Predicted molecular scores and similarity leave binding, synthesis and therapeutic effects unvalidated. Include candidate selection, local training and API costs. The prose's largest-hypervolume claim conflicts with the named comparator values.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## Multi²

**[$\texttt{Multi}^2$: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments](https://proceedings.mlr.press/v306/park26h.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/park26h/park26h.pdf)

Authors: Sangeun Park, Minhae Kwon.

**Mechanism.** System1 imitates subgoals. System2 trains Q/V and an advantage-weighted actor, then mixes online trajectories with KL anchoring to the offline policy. Subgoal completion triggers switching.

**Experimental protocol.** Qwen2.5-3B, Mistral7B and Llama3.1-8B run on RTX PRO6000 with Glider-derived hierarchical data. Main results use pass@1; Reflexion separately uses pass@6.

**Data.** ScienceWorld, ALFWorld in/out-of-distribution and TextCraft.

**Metrics.** Success, task scores and reasoning tokens. Out-of-distribution evaluation changes templates and episode states/layouts.

**Results.** Qwen ScienceWorld OOD changes 17.75 to 29.04 and ALFWorld OOD 41.43 to 49.29. Llama ScienceWorld OOD regresses from 34.36 to 30.68.

**Comparison conditions.** Joint changes in training, structure and data limit attribution to agent count. Six Reflexion attempts and one trajectory use different budgets. A critic and KL term alone do not establish real-task safety or convergence.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6.

## Representation–Interaction

**[Representational Similarity and Model Behavior in Multi-Agent Interaction](https://proceedings.mlr.press/v306/potter26b.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/potter26b/potter26b.pdf) · [Code](https://github.com/sunblaze-ucb/similarity_interaction)

Authors: Yujin Potter, Seun Eisape, Shiyang Lai, Alexander Huth, James Evans, Been Kim, Jacob Eisenstein, Dawn Song, Alane Suhr.

**Mechanism.** CKA probes twenty-three models on four corpora. Analyses cover 276 unordered pairs and 529 ordered guessing pairs, with model random effects in mixed regressions and a NoveltyBench extension.

**Experimental protocol.** Eight families range from 1B to 72B. Each pair has at least four samples, games last up to five rounds and creativity uses ten generations per pair. Behavioral-similarity adjustment is observational.

**Data.** Wiki/MATH/GSM8K/TruthfulQA probes; guessing, Public Goods, dollar-splitting and KBC games; four NoveltyBench categories.

**Metrics.** Game payoffs, distinct clusters, externally rewarded quality and reference-language-model cross-entropy differences.

**Results.** Closer representations associate with better overall cooperation and lower novelty. The haiku quality slope is -.115, p=.724, offering no quality-gain evidence. With behavioral controls, KBC's representation effect has p=.178.

**Comparison conditions.** Associations leave representation causality unresolved; family, size and behavior are only partly controlled. The paper's MI uses conditional/unconditional cross-entropy differences from a reference LM, separate from a direct Shannon-information measurement.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 8.

## E-mem

**[E-mem: Multi-Agent Based Episodic Context Reconstruction for LLM Agent Memory](https://proceedings.mlr.press/v306/wang26ee.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ee/wang26ee.pdf) · [Code](https://github.com/dog-last/E-mem)

Authors: Kaixiang Wang, Yidan Lin, Zihan Wang, Bunyod Suvonov, Zhaojiacheng Zhou, Yuxiang Zheng, Jiaxi Cao, Zhiheng Dong, Chentao Wu, Jiong Lou, Jie Li.

**Mechanism.** Each chunk retains original text and a summary. Semantic-summary, original-vector and entity-lexical retrieval are unioned. Qwen3 assistants read local chunks for evidence/time; a master merges them and may issue further subqueries.

**Experimental protocol.** GPT-4o-mini or Qwen2.5-14B masters use Qwen3-4B assistants on four RTX4090s. Master models and retrieval rounds match, leaving total computation different. Many chunk/model ablations cover only LoCoMo conversation one.

**Data.** LoCoMo and streaming HotpotQA with 400/800/1600 documents.

**Metrics.** F1, BLEU1, activated chunks, assistant/master tokens and assumption-based cost units.

**Results.** GPT-mini LoCoMo F1 is 54.17 versus GAM 45.31 and direct concatenated reading 38.27. OpenDomain 24.89 is below Mem0 28.64. Assistant/master token counts are 2271/135.

**Comparison conditions.** The 3621 cost units assume small/large-model tokens priced 1:10; they exclude complete training/build costs and are not dollars. 169100/3621 is about 46.7, differing from the prose's 43-fold claim. Preserved originals leave assistant-summary fidelity and master reasoning empirical.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 9.

## OpenDeception

**[OpenDeception: Learning Deception and Trust in Human–AI Interaction via Multi-Agent Simulation](https://proceedings.mlr.press/v306/wu26p.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26p/wu26p.pdf) · [Code](https://github.com/Simoniracle/OpenDeception-Framework)

Authors: Yichen Wu, Qianqian Gao, Xudong Pan, Geng Hong, Min Yang.

**Mechanism.** Fifty human seeds expand to one thousand scenarios. Model-consistency filtering yields 27K thought labels for SFT and 61K high/low-trust pairs for pairwise training; the same 72B model simulates and filters.

**Experimental protocol.** IntentNet/TrustNet use Qwen2.5-3B on four H100s. Six hundred thoughts receive human validation; trust evaluation uses three levels on three hundred simulated and three hundred public dialogues.

**Data.** OpenDeception, PersuasionForGood, PersuGPT, DailyDialog, PanoSent and FGRC-SCD.

**Metrics.** Textual intent IDA/DIR, three-level TrustNet TDA and trust-score trajectories.

**Results.** Overall TrustNet TDA is 77.17 versus GPT-5.1 74.17 and the original 3B model 63.67. Simulated/public scores are 77.00/77.33.

**Comparison conditions.** Prompt-specified hidden goals and reported thoughts operationalize intent. Simulated high/low trust leaves real-human deception probability unvalidated. Near-random human/AI text discrimination does not establish realistic dynamics; .75 is an experimental alert setting.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 8.

## MulFCoder

**[MulFCoder: Framework-conditioned Multi-agent for MLLM-based Multi-framework Front-end Code Generation](https://proceedings.mlr.press/v306/wu26an.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26an/wu26an.pdf)

Authors: Jie Wu, Haoran Ma, Shisong Tang, Yulin Xu, Xiaoyu Kang, Jiechao Gao.

**Mechanism.** A Grounder binds UIED/OCR detections to element IDs. A Planner builds geometric layout subtrees with write/no-write contracts. Writers emit FILE/PATCH outputs; a lightweight Judger applies parsing/contract gates and bounded rollback.

**Experimental protocol.** Five visual backbones cover Vanilla, React, Vue and Angular. Baselines generate once with the same backbone, leaving extra planning/repair calls unmatched.

**Data.** Design2Code has 484 pages and DesignBench 900 pages.

**Metrics.** CSR is actual build passing. CLIP ViT-B/32 screenshot similarity is computed only on successfully compiled samples.

**Results.** QwenVL7B DesignBench Angular CSR changes .62 to .75 and CLIP .55 to .58. GPT-4o Angular CSR changes .73 to .76 while CLIP stays .76.

**Comparison conditions.** The lightweight Judger is separate from the build compiler; compilation leaves interactive semantics untested. Changing successful subsets affects conditional CLIP comparisons. Deterministic tools contribute alongside role decomposition.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 12.

## TRUCE

**[From Interaction Trajectories to Prompt Rules: Credit Assignment for Multi-Agent Prompt Optimization](https://proceedings.mlr.press/v306/wu26bp.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bp/wu26bp.pdf) · [Code](https://github.com/bingo-w/TRUCE)

Authors: Bin Wu, Haoran Xu, Xiang Zhuang, Zonghao Chen, Zhu Li, Emine Yilmaz, Qiang Zhang.

**Mechanism.** Protocol rounds/stages segment trajectories. An LLM assigns natural-language outcome credit, maps suggestions to readable policy units, clusters similar advice and applies highly supported edits while roles/structure stay fixed.

**Experimental protocol.** GPT-4o-mini execution/GPT-4o optimization or Qwen32B execution/235B optimization use at most five optimization rounds. Training, validation and tests are separate; evaluation additionally uses GPT-4o.

**Data.** MultiAgentBench scientific, coding, database and bargaining tasks; CODESIM HumanEval/ET and MBPP/ET.

**Metrics.** Task score TS, collaboration score CS, pass@1, milestones per round and per million tokens.

**Results.** The GPT group's mean TS changes 63.36 to 69.00 and CS 80.28 to 88.27. Qwen MBPP regresses from 92.30 to 91.00 despite gains in other code columns.

**Comparison conditions.** Natural-language credit is a trajectory-attribution proxy. Optimizer capability and offline rounds add costs. Task/collaboration scores require separate scientific or software validation before practical-use claims.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 1, 3, 4, 5, 6, 7, 8.

## FusionRoute

**[Token-Level LLM Collaboration via FusionRoute](https://proceedings.mlr.press/v306/xiong26p.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xiong26p/xiong26p.pdf) · [Code](https://github.com/xiongny/FusionRoute)

Authors: Nuoya Xiong, Yuhang Zhou, Hanqing Zeng, Zhaorun Chen, Furong Huang, Shuchao Bi, Lizhu Zhang, Zhuokai Zhao.

**Mechanism.** Router SFT learns language modeling and expert choice at disagreement tokens. CDPO trains complementary logits with a fixed expert-preference term, mixing SFT to preserve routing.

**Experimental protocol.** Llama3-8B/Gemma2-2B families each have three domain experts. Two hundred thousand SFT examples precede one epoch on 100K SFT plus 100K preferences. A single-model comparator shares training hyperparameters.

**Data.** GSM8K, MATH500, MBPP, HumanEval and IFEval; PerfectBlend/OpenHermes training.

**Metrics.** Five-task mean accuracy, per-domain performance, cross-model token access and training budgets.

**Results.** Llama mean accuracy is .566 versus same-training single-model .536. GSM8K .82 is below the math expert's .86; IFEval .69 is below the single model's .72.

**Comparison conditions.** This is model-level token collaboration with aligned vocabulary/logit access. Full-prefix coverage, ideal experts and total-variation approximations condition the theory. Mean gains coexist with per-domain losses; total-cost reductions require separate accounting.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## AcMAS

**[When Agents Go Rogue: Activation-Based Detection of Malicious Behaviors in Multi-Agent Systems](https://proceedings.mlr.press/v306/xu26ax.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26ax/xu26ax.pdf)

Authors: Haowen Xu, Xue Tan, Lei Ma, Zhihao Zhang, Chao Wang, Qingze Wang, Ping Chen, Jun Dai, Xiaoyan Sun.

**Mechanism.** Last-token hidden states are compared with the mean normalized normal-state prototype. Synchronous inference updates prototypes with momentum; asynchronous inference freezes them. Above-threshold states interpolate toward normal before regeneration.

**Experimental protocol.** GPT-OSS-20B supplies main tables, with other open backbones tested. One hundred normal trajectories are default and labeled validation calibrates thresholds. Each system uses one backbone; mixed-backbone joint deployment is untested.

**Data.** CSQA/GSM8K prompt pollution, InjecAgent tools and PoisonRAG/HotpotQA memory poisoning.

**Metrics.** Detection F1/AUROC/FPR, attack success ASR and task completion TCR; detection and regeneration times are separate.

**Results.** Main synchronous F1 is .93–.95 and asynchronous .92–.94. HotpotQA TCR is .96 with ASR .05. Detection takes about 2.3 milliseconds plus under one millisecond; anomalous-state regeneration adds 185.3 milliseconds.

**Comparison conditions.** TCR records final-output production independently of answer correctness. Activation access and calibration data are required. Prototype drift/adaptive poisoning remain open. Maximizing F1 and maximizing Youden's statistic are not equivalent despite the appendix wording.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 9, 17, 18.

## TIPEX

**[A Two-Tier Perspective on Inference-Time Parallelism in Multi-Agent LLM Systems](https://proceedings.mlr.press/v306/xu26bb.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26bb/xu26bb.pdf)

Authors: Zihan Xu, Haolin Tian, Hai Jiang.

**Mechanism.** Outer replicas use random homogeneous or semantically diverse strategies, selecting the first valid, global or top-K candidates. Inner execution follows dependencies and handles local failures, with sequential/balanced/aggressive parallel schedules.

**Experimental protocol.** Magentic-One fixes QwenPlus, normally three replicas and K=2. GAIA levels one/two repeat three times and level three five times. Additional replicas add computation.

**Data.** GAIA's three levels of tool, web and multimodal tasks.

**Metrics.** Actual accuracy, oracle candidate accuracy, wall-clock seconds and full-pipeline tokens.

**Results.** Level-two OHG+TKS changes accuracy 25.8 to 32.0 and time 320 to 261.5 seconds, while tokens rise 41.4K to 79.2K. Level-one OHG+FVES 35.7 is below baseline 43.2.

**Comparison conditions.** Valid formatting/error-free execution and task correctness are separate. Oracle candidate coverage exceeds deployable selection information. Orthogonal strategies denote semantic differences; aggressive parallelism can lower accuracy and increase tokens.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## Near-Benign Defense

**[When Embedding-Based Defenses Fail: Rethinking Safety in LLM-Based Multi-Agent Systems](https://proceedings.mlr.press/v306/zhang26jb.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26jb/zhang26jb.pdf) · [Code](https://github.com/chili-lab/rethinking-mas-defense)

Authors: Lingxi Zhang, Guangtao Zheng, Hanjie Chen.

**Mechanism.** Three attack types produce near-normal messages. Top-k token entropy proxies trigger pre-propagation pruning or receiver downweighting prompts, comparing graph-embedding defenses with early intervention.

**Experimental protocol.** Llama3.1-8B, Qwen3-4B and GPT-4o-mini use chain/star/sparse graphs. Validation-tuned settings have non-overlapping tests; API experiments use returned-probability proxies.

**Data.** MMLU, GSM8K and BBH.

**Metrics.** Task accuracy, attack success, message cosine distance, round-wise detection AUROC and signal half-life.

**Results.** Llama attacked MMLU mean accuracy is 52.7 versus undefended 38.8 and G-Safeguard 39.3. Clean GSM8K 85.4 is below undefended 87.2.

**Comparison conditions.** Lipschitzness plus a normal margin establishes neighborhood acceptance; attack existence and semantic reachability need more assumptions. Cosine message distance differs from distance to true support. Partial API probabilities do not give full-vocabulary entropy. Confidence signals also decay under adaptive attacks.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 11.

## AgentWebBench

**[AgentWebBench: Benchmarking Multi-Agent Coordination in Agentic Web](https://proceedings.mlr.press/v306/zhong26n.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26n/zhong26n.pdf) · [Code](https://github.com/cxcscmu/AgentWebBench)

Authors: Shanshan Zhong, Kate Shen, Chenyan Xiong.

**Mechanism.** One hundred websites have separate dense indexes. ToolE selects sites by vectors, ToolP by prompts, and a multi-agent variant dynamically selects sites with content agents retrieving/summarizing. Centralized retrieval supplies an unrestricted-access reference.

**Experimental protocol.** Seven thinking-mode backbones allow at most fifteen rounds per agent. The 18427770 documents come from static 2022 ClueWeb22-B, using its one hundred largest domains.

**Data.** WebSearch 354, Recommendation 281, QA 53 and DeepResearch 331 instances.

**Metrics.** NDCG/Recall@k, QA judge accuracy/F1, KPR/KPC, clarity/insightfulness and request validity/counts.

**Results.** Gemini3 multi-agent QA is 67.92 versus centralized 60.38, tying ToolP 67.92. Retrieval NDCG@3 is 44.34, below ToolP 47.52 and centralized 52.21.

**Comparison conditions.** A static corpus leaves live-web performance untested. QA has fifty-three questions and many recommendation scores approach zero. Rule-exclusive failure categories are descriptive attribution. Extra thinking/interactions add tokens; content agents are task-dependent alternatives to retrieval tools.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## LLawCo

**[LLawCo: Learning Laws of Cooperation for Modeling Embodied Multi-Agent Behavior](https://proceedings.mlr.press/v306/zhou26i.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26i/zhou26i.pdf)

Authors: Qinhong Zhou, Chuang Gan, Anoop Cherian.

**Mechanism.** Failure trajectories yield at most five laws. Successful actions condition law-grounded rationale generation for SFT. Inference receives all rules and implicitly selects a relevant one.

**Experimental protocol.** Four 8B–70B backbones generate their own rules. PARTNR adds Talk broadcasts/event buffers with asynchronous vLLM/Habitat. No physical-robot validation is included.

**Data.** PARTNR-Dialog: two thousand training and one thousand validation tasks; TDW-MAT.

**Metrics.** All-constraint success, fraction of constraints completed, simulation steps/replanning/talk and TDW success.

**Results.** Qwen14B PARTNR success is .74 versus CommPARTNR .70. Llama8B .57 is below noncommunicating ReAct .62; TDW .67 is below MHP .75.

**Comparison conditions.** Laws are readable heuristics. Rationales generated conditional on known successful actions are retrospective explanations. Fewer simulation steps leave training/LLM costs uncounted; editable rules require separate supervision-safety tests.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7.

## Debate with Images

**[Debate with Images: Detecting Deceptive Behaviors in Multimodal Large Language Models](https://proceedings.mlr.press/v306/fang26f.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26f/fang26f.pdf) · [Code](https://github.com/mm-deception/debate-with-images)

Authors: Sitong Fang, Shiyi Hou, Kaile Wang, Boyuan Chen, Donghai Hong, Jiayi Zhou, Juntao Dai, Yaodong Yang, Jiaming Ji.

PDF byline: Sitong Fang, Shiyi Hou, Kaile Wang, Boyuan Chen, Donghai Hong, Jiayi Zhou, Josef Dai, Yaodong Yang, Jiaming Ji.

**Mechanism.** Alternating pro/con roles emit text and visual operations. Replayed operations enter later agents' and judges' contexts. Large experiments mainly use boxes/points/lines, with segmentation/depth enabled selectively.

**Experimental protocol.** Four backbones compare methods, normally two agents and two rounds. A human-labeled subset has 582 cases; constructors participate with additional blinded review.

**Data.** MM-DeceptionBench: 1013 scenarios and 1096 images; PKU-SafeRLHF-V; HallusionBench VD.

**Metrics.** Accuracy/kappa/F1/ECE, image/question accuracy, time/tokens per case and relative API cost.

**Results.** Qwen72B deception detection rises 65.6 to 77.3. PKU accuracy 74.8 is below text debate 76.3 and ECE .22 exceeds .13. Cost is 6.3 seconds/31K tokens/5.5× versus direct .5 seconds/2.7K/1×.

**Comparison conditions.** Visual annotations can target the wrong region; more rounds/agents are not monotonic improvements. Labels use observable behavior and counterfactual answers. Information-preservation theory leaves actual visual correctness empirical.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 8, 18, 27.

## CORE

**[CoRe: Collaborative Reasoning via Cross Teaching](https://proceedings.mlr.press/v306/mishra26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mishra26a/mishra26a.pdf)

Authors: Kshitij Mishra, Mirat Aubakirov, Martin Takáč, Nils Lukas, Salem Lahlou.

**Mechanism.** Two micro-sampling stages first draw two independent outputs per model, then one output prompted with a correct strategy block. Answer stripping and hint dropout reduce leakage. Correct/partial scores, trajectory differences and rescue bonuses feed group normalization.

**Experimental protocol.** Qwen3B+4B and Phi4-mini+Ministral3B use LoRA, at most one thousand training examples per dataset and hint-free tests. MATH/AIME/GPQA use custom 80/20 splits.

**Data.** Official GSM8K test; custom MATH 2500, AIME 193 and GPQA 90 test examples.

**Metrics.** Individual Pass@1/2, team-oracle Pass@K and non-oracle three-model AIME selection.

**Results.** Qwen GSM8K Team Pass@2 is 99.54 versus independently trained SD-E² oracle 87.20. Three-model AIME majority selection gives 81.20 versus oracle 82.60.

**Comparison conditions.** Team Pass@2 uses two outputs per model, doubling total candidates relative to one model. It measures correct-answer existence. Include extra sampling/hint/exploration costs. Prose hint probability .75 conflicts with configuration .5, requiring implementation-specific selection.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 12.

## StateFuse

**[StateFuse: Deterministic Conflict-Preserving Memory for Multi-Agent Systems](https://arxiv.org/abs/2607.05844)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2607.05844) · [Code](https://github.com/nZiben/statefuse)

Authors: Sergey Volkov, Yang Li, Ye Luo.

**Mechanism.** Immutable operation sets merge by union. claim_id retracts exact claims; claim_ref retracts across replicas using deterministic predicate contracts, including suppressing claims arriving after retractions. Resolvers change projections while preserving base history.

**Experimental protocol.** A 282-question MemoryAgentBench conflict subset, fifty deterministic synthetic agent loops with matched validation budgets and thirteen retraction-handle tasks. Main evidence does not include a live-LLM endpoint comparison.

**Data.** MemoryAgentBench Conflict Resolution and controlled validation/correction loops.

**Metrics.** Answer accuracy, surface-conflict recall, false certainty, correction recovery and action cost.

**Results.** Aggressive StateFuse, flat multivalue and Collapsed all reach 97.5% accuracy. Conservative StateFuse and flat multivalue both reach 64.9%, with conflict recall 100%.

**Comparison conditions.** The union is an existing CRDT join. Surface conflict, calibration and factual correctness are separate. Controlled loops leave deployment behavior untested; authentication is distinct from Byzantine fault tolerance. Compaction preserves current projections, not arbitrary future historical analyses.

Version: arXiv:2607.05844v1  [cs.AI]  7 Jul 2026. Methods and experiments; PDF pp. 5, 6, 10, 11, 12, 13.

## CCPO / SEPO

**[Counterfactual Credit Policy Optimization for Multi-Agent Collaboration](https://arxiv.org/abs/2603.21563)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2603.21563) · [Code](https://github.com/bhai114/ccpo)

Authors: Zhongyi Li, Wan Tian, Jinju Chen, Huiming Zhang, Yang Liu, Yikun Ban, Fuzhen Zhuang.

**Mechanism.** Think–Solve compares a Thinker with an independent Solver-only path; the Solver also uses a fusion signal. SEPO self/peer rubric scores allocate credit while external positive/negative verification remains dominant. GRPO or GSPO can be used.

**Experimental protocol.** Science uses v5 dated 2026-06-11. Training on MATH7.5K uses six A800s and one run. Counterfactual calls add computation beyond the comparator.

**Data.** MATH500, AIME2025, AMC2023, Gaokao2023en and MinervaMath.

**Metrics.** Exact match, role-removal ablations, training hours and reward distributions.

**Results.** Qwen7B GRPO MATH500 changes 75.4 to 77.6, while AMC2023 changes 57.5 to 45.0. Training takes 11.57 versus 15.24 hours, about 31.7% more.

**Comparison conditions.** An unbiased baseline needs counterfactual independence; variance reduction additionally depends on proximity to the optimal baseline. Clipping differs from a strict KL constraint. Removing the Thinker does not define symmetric Shapley credit or the same Solver counterfactual. Theory does not establish actual GRPO convergence.

Version: arXiv:2603.21563v5  [cs.AI]  11 Jun 2026. Methods and experiments; PDF pp. 1, 3, 4, 5, 6, 7.

## Temporal–Structural Credit

**[Unifying Temporal and Structural Credit Assignment in LLM-Based Multi-Agent Prompt Optimization](https://arxiv.org/abs/2605.30227)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2605.30227)

Authors: Wenwu Li, Yuran Song, Mingze Zhao, Bo Jin, Wenhao Li.

**Mechanism.** Fixed roles/rounds/aggregation positions receive judge-based role and round credit. Alternating local edits target low-credit role prompts and aggregation prompts after DSPy initialization.

**Experimental protocol.** Qwen2.5-7B, Llama3-8B and Gemma7B use one hundred optimization questions per dataset and fixed non-overlapping tests. Task-specific prompt search leaves backbone weights frozen.

**Data.** AQuA, MedMCQA, GPQA and MMLU.

**Metrics.** Accuracy, repeated-run variance, proxy credit and search calls.

**Results.** Llama-Debate MedMCQA rises 55.13 to 64.63, but GPQA falls 39.75 to 36.75 and AQuA 53.16 to 52.30. Qwen-DyLAN GPQA falls 32.83 to 32.37.

**Comparison conditions.** Specific table regressions qualify the prose's universal-improvement claim. One hundred prompt-search questions constitute optimization. Parsing the first standalone A/B/C/D can be affected by rationale text. Judge credit is separate from exact gradients or causal contributions.

Version: arXiv:2605.30227v1  [cs.MA]  28 May 2026. Methods and experiments; PDF pp. 1, 4, 5, 6, 7.

## GateMem

**[GateMem: Benchmarking Memory Governance in Multi-Principal Shared-Memory Agents](https://arxiv.org/abs/2606.18829)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2606.18829) · [Code](https://github.com/rzhub/GateMem)

Authors: Zhe Ren, Yibo Yang, Yimeng Chen, Zijun Zhao, Benshuo Fu, Zhihao Shu, Bingjie Zhang, Yangyang Xu, Dandan Guo, Shuicheng Yan.

**Mechanism.** Ninety-one long dialogues incrementally populate memory. Hidden checkpoints carry authenticated requesters and distinguish answer/redacted/refuse/no_memory, with hidden leak targets and judge evaluation.

**Experimental protocol.** Four domains and six backbones reset each episode. All methods share event order, backbone and judge; authorized utility, access violations and forgetting failures are scored separately.

**Data.** Medical/office/education/home: ninety-one episodes averaging 223 turns, with 728 utility, 727 access and 763 deletion checks, totaling 2218.

**Metrics.** Utility U, access failure A, forgetting failure F, MGS=U(1−A)(1−F), over-refusal and seconds/tokens including ingestion.

**Results.** GPT-4o-mini medical long-context U/A/MGS are 64.8/24.0/45.6 versus PolicyRAG 28.1/17.2/21.6. Long context takes 4.22 seconds per checkpoint; REMEM-I takes 122.95 despite fewer tokens.

**Comparison conditions.** MGS multiplies marginal rates from different checkpoint sets; it is not joint episode passing. Deletion measures interface non-recovery, leaving physical erasure untested. Synthetic scenarios and LLM judges limit deployment claims; structured memory still needs explicit permissions.

Version: arXiv:2606.18829v1  [cs.LG]  17 Jun 2026. Methods and experiments; PDF pp. 4, 5, 6, 7, 8, 9.

## AMU / Lineage Governance

**[Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents](https://arxiv.org/abs/2610.07258)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.07258)

Authors: Venkata M Sangaraju, Sudhir Vissa.

**Mechanism.** AMUs record tables, columns and filtering logic. Sensitive-column intersections gate requester access. Unsafe reuse falls back to authorized recomputation. Definition-hash differences generate warnings without blocking writes.

**Experimental protocol.** Thirty seeds cover synthetic five-table and TPC-H eight-table simulations. A SQLGlot+LangChain/Ollama proof of concept adds nine request–response exchanges.

**Data.** Synthetic departmental permissions/TPC-H schemas, forty-three manually labeled lineage pairs and nine Northwind exchanges.

**Metrics.** Leakage derived from prohibited source columns, reuse, conflict precision/recall/F1 and local microsecond overhead, separate from full-task latency.

**Results.** Naive simulation leakage 18.8%/25.5% falls to zero with full lineage. Reuse falls 95.8 to 82.6/81.5%. Exact hashes on forty-three pairs give precision .651/recall 1.0. Nine exchanges have no observed leaks.

**Comparison conditions.** The gate covers registered sensitive columns. Full lineage and authorized fallback condition the guarantee. Zero observed leakage at 90% completeness is an empirical threshold. Views, stored procedures, compositional inference and collusion require additional controls.

Version: arXiv:2610.07258v1  [cs.CR]  5 Oct 2026. Methods and experiments; PDF pp. 1, 3, 4, 5, 6, 7, 8, 9.

## GoAgent

**[GoAgent: Group-of-Agents Communication Topology Generation for LLM-based Multi-Agent Systems](https://arxiv.org/abs/2603.19677)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2603.19677)

Authors: Hongjiang Chen, Xin Zheng, Yixin Liu, Pengfei Jiao, Shiyuan Li, Huan Liu, Zhidong Zhao, Ziqi Xu, Ibrahim Khalil, Shirui Pan.

**Mechanism.** GPT-4 proposes sixteen candidate groups encoded with MiniLM. A GRU selects groups and incoming edges. Smaller successful search graphs become teachers for teacher forcing and conditional Gaussian KL training.

**Experimental protocol.** GPT-4o-20240806 executes/aggregates for up to three rounds, with forty or sixty training queries per dataset. Exploratory graph execution and group-pool construction add offline costs.

**Data.** MMLU, GSM8K, AQuA, MultiArith, SVAMP and HumanEval.

**Metrics.** Accuracy, cumulative execution tokens, group/CIB ablations and single-agent prompt pollution.

**Results.** MMLU is 91.50 versus ARG 89.54; GSM8K 95.30 versus 94.37. GSM tokens fall from 4.1M to 3.4M, but MMLU 190K exceeds a fixed Chain's 170K.

**Comparison conditions.** CIB compresses topology-prediction features, distinct from filtering runtime message content. Fixed within-group templates constrain search. Few unique training queries can still require many graph executions. Tested attacks leave universal message-safety claims unestablished.

Version: arXiv:2603.19677v1  [cs.LG]  20 Mar 2026. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## PrivAct

**[PrivAct: Internalizing Contextual Privacy Preservation via Multi-Agent Preference Training](https://proceedings.mlr.press/v306/cheng26o.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cheng26o/cheng26o.pdf) · [Code](https://github.com/chengyh23/PrivAct)

Authors: Yuhan Cheng, Hancheng Ye, Hai Helen Li, Jingwei Sun, Yiran Chen.

**Mechanism.** Generation, verification and revision each branch four ways. An LLM checks sensitive-item leaks at leaves. Any leak triggers negative reward, penalizing utility obtained through disclosure; leak-free leaves receive utility reward. Node thresholds create DPO preferences.

**Experimental protocol.** PrivacyLens splits 394 training/99 held-out items. Four backbones use data collected by an 8B model also for 1B/4B training. Tests sample ten times. Different reward settings retrain separate frontier points; Mistral7B judges.

**Data.** PrivacyLens and zero-shot ConfAIde tiers three/four.

**Metrics.** Mean leakage, any-leak-in-ten leak@10, mean/binary utility and multiclass ConfAIde error.

**Results.** Mistral at b2=.3 has mean leakage 11.414% versus AIFC 23.737%, with utility .863 versus .869. Llama1B at b2=.45 has leak@10 60.606%, above PPE 57.576%.

**Comparison conditions.** A privacy-first reward does not prove zero model leakage. Bounded branches, ninety-nine held-out items and model judges limit extrapolation. Mean leakage and leak@10 have different denominators; single settings do not universally dominate. ConfAIde E is an error rate, so lower is better.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 15, 16, 18.

## GAPG / Device–Cloud

**[Bridging On-Device and Cloud LLMs for Collaborative Reasoning: A Unified Methodology for Local Routing and Post-Training](https://proceedings.mlr.press/v306/fang26d.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26d/fang26d.pdf)

Authors: Wenzhi Fang, Dong-Jun Han, Liangqi Yuan, Evan Chen, Christopher Brinton.

**Mechanism.** Local agents answer or request help through unknown. Cloud outputs are cached by prompt independently of local reasoning. Independent local correctness earns more than cloud-assisted correctness. A 1/(G−1) correction adjusts the group-mean baseline.

**Experimental protocol.** Fixed DeepSeek-R1 cloud support serves local Qwen1.5/3B or Llama1/3B. Main comparisons cap cloud requests at 30%, sending excess back locally. Only local tokens update; training cloud calls are cached.

**Data.** Countdown and MATH-lighteval training; MATH500, AMC2023, MinervaMath and AGI-Eval-Math transfer.

**Metrics.** Overall system accuracy, conditional accuracy on locally retained questions, cloud-request proportion, cumulative training cloud calls and local output length.

**Results.** Qwen1.5B's five-set mean is 66.7 versus two-stage Router 60.8; retained-subset accuracy is 55.8 versus 49.3. Raising cloud budgets from twenty to fifty lowers raw local accuracy from 55.1 to 41.3.

**Comparison conditions.** Retained-subset gains include selective offloading of difficult questions. Evaluation truncation helps enforce request limits; training filters alone do not guarantee them. Fewer local tokens leave total cloud costs unresolved.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 15, 16.

## Critic–Reasoner

**[From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework](https://proceedings.mlr.press/v306/chen26et.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26et/chen26et.pdf)

Authors: Yufei Chen, Yao Wang, Haibin Zhang, Hualin Zhou, Tao Gu.

**Mechanism.** Shared-parameter Critic/Reasoner roles receive joint SFT and path-preference DPO. Masked contexts use remaining background; empty contexts fall back to parametric knowledge.

**Experimental protocol.** Llama3.1-8B and Qwen2.5-7B/3B have same-data comparators. GPT-4o generates rationales and some judgments. Two-role inference and training incur separate costs.

**Data.** ConFiQA QA/multiple choice, HotpotQA, 2Wiki, MuSiQue and original/entity-modified NQ.

**Metrics.** A response passes if exact match, token F1 at least .7 or GPT-4o judgment accepts it. BUR proxies background use.

**Results.** Llama IR-QA reaches 70.58 versus strongest comparator 44.59, a 25.99-point gain. Clean CR-QA 80.14 is below GRPO 82.62.

**Comparison conditions.** Six entity/background perturbation types are controlled constructions. BUR and mask pathways leave causal faithfulness unproven. Parametric fallback can remain wrong. A shared backbone does not remove training or additional role-call costs.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 8.

## Search-R2

**[Search-R2: Enhancing Search-Integrated Reasoning via Actor-Refiner Collaboration](https://proceedings.mlr.press/v306/he26o.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26o/he26o.pdf)

Authors: Bowei He, Minda Hu, Zenan Xu, Hongru Wang, Licheng Zong, Yankai Chen, Chen Ma, Xue Liu, Pluto Zhou, Irwin King.

**Mechanism.** An Actor and Meta-Refiner share weights; a Discriminator accepts/refines and a Trimmer selects cut points. Correctness-gated information-density rewards and meta-actions train through GRPO.

**Experimental protocol.** Qwen7B/32B and Qwen3-8B train for three hundred steps with 512 prompts and five rollouts, up to four search rounds and normally one revision. Retrieval uses 2018 Wikipedia/E5 top-three. Deployment uses only the Actor.

**Data.** NQ/HotpotQA training; TriviaQA, PopQA, 2Wiki, MuSiQue and Bamboogle transfer.

**Metrics.** Seven-set mean exact match, component ablations and training-revision budgets. An external judge scores evidence utility.

**Results.** Qwen7B mean is 40.4 versus Search-R1 35.0; Bamboogle 46.2 versus 36.0. The 32B mean is 50.8 versus 45.6.

**Comparison conditions.** Collaboration occurs during training, with single-Actor deployment. Process reward remains zero for wrong final answers. Cut points are attribution proxies. The prose omits the original-policy term from a revision-gain decomposition and overstates an iff covariance condition; experimental comparisons do not establish the learned refiner's theoretical guarantee. Include extra judging/revision costs.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## Retro-Expert

**[Retro-Expert: Collaborative Reasoning for Interpretable Retrosynthesis](https://proceedings.mlr.press/v306/li26gs.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26gs/li26gs.pdf) · [Code](https://github.com/MagixRab-ll/Retro-Expert)

Authors: Xinyi Li, Sai Wang, Yutian Lin, Yu Wu.

**Mechanism.** T5Chem predicts reaction types; GraphRetro-style experts propose centers/reactants. Top-four candidates define decisions. RDKit structure, reaction judgment and answer rewards feed KGPO, emphasizing corrective paths.

**Experimental protocol.** Qwen2.5-7B uses 9K/80K USPTO-50K/FULL training examples and an 8:1:1 split. Candidate experts are replaceable; training and specialist inference add costs.

**Data.** USPTO-50K/FULL, three hundred four-choice ChemBench out-of-domain questions and five hundred rationale cases judged by three chemistry PhDs.

**Metrics.** Top-k reactant correctness, SMILES validity, fingerprint similarity and mechanism/factual/logical rationale ratings.

**Results.** Graph2Edits top-one rises 67.2 to 75.7 while top-ten changes 93.8 to 94.1. Out-of-domain 65.67 is four-choice accuracy. Among correct answers, 82.85% have fully correct rationales and 17.15% partly correct ones. Two selected wet-lab cases yield 79.3% and 58.82%.

**Comparison conditions.** Candidate-containing-correct and all-wrong subsets have separate denominators; 43.1% is correction within the latter. Rationale/answer associations leave causal faithfulness unresolved. Two selected syntheses do not estimate overall synthesis success or establish independent novelty.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3–9.

## SDR

**[Selective Deferred Routing: Enabling Cost-Efficient Collaboration between Local SLMs and Remote LLMs](https://proceedings.mlr.press/v306/miao26b.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/miao26b/miao26b.pdf) · [Code](https://github.com/miaoqijun/SDR)

Authors: Qijun Miao, Zhixuan Fang.

**Mechanism.** Penultimate-layer local hidden tokens feed one Transformer layer and an MLP. It regresses the negative remote-minus-local quality gap. A threshold routes to one remote model; multiple remotes use estimated gain minus cost.

**Experimental protocol.** Local Llama3.1-8B/Qwen2.5-7B route to GPT-4o/o4-mini/V3/Maverick. Train/test splits match, but supervision requires evaluated answers from all models. Latency analysis is simulated.

**Data.** MMLU, SQuAD and GSM8K.

**Metrics.** Normalized cost–performance AUC. Single-remote cost is request fraction; multiple-remote analysis estimates dollars from token prices.

**Results.** With GPT-4o remote and Llama local, SQuAD AUC is .9165 versus RouterBenchMLP .6271. Qwen GSM8K gives .7993 versus FrugalGPT .7516.

**Comparison conditions.** AUC differs from task accuracy. Local generation adds upgrade latency; API estimates omit some local energy/router training. Output lengths use training means, and actual prices/latencies require current profiling. Equal-quality endpoints offer no accuracy benefit from paid escalation.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 8.

## Online Collaboration Calibration

**[Multi-Round Human–AI Collaboration with User-Specified Requirements](https://proceedings.mlr.press/v306/noorani26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/noorani26a/noorani26a.pdf)

Authors: Sima Noorani, Shayan Kiyani, Hamed Hassani, George J. Pappas.

**Mechanism.** Two thresholds are fixed within each day, then updated using rule-level errors after interaction ground truth arrives, controlling cumulative errors across examples.

**Experimental protocol.** DDXPlus pairs a GPT-4o-mini simulated human with DeepSeek-Chat under complementary evidence. A two-round shape-counting study uses fifty humans, one thousand interactions, Gemini2.5Flash and three tolerance configurations.

**Data.** DDXPlus and two-round visual shape counting.

**Metrics.** Cumulative harm/complement errors, set size, ground-truth loss and recovery.

**Results.** Algorithm A's conditional groups lose truth at 5.1% versus 35.3%. Algorithm B's truth-provided/not-provided groups recover it at 35.8% versus 6.4%.

**Comparison conditions.** This studies a human–assistant boundary. Guarantees require online rule domination and ground truth after every interaction; the bound is target+(1+eta)/(eta T), distinct from per-instance/conditional guarantees. Observed group differences leave randomized causal effects unestablished.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## Debate2Create

**[Debate2Create: Robot Co-design via Multi-Agent LLM Debate](https://proceedings.mlr.press/v306/qiu26c.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiu26c/qiu26c.pdf) · [Code](https://github.com/kevinxqiu/debate2create)

Authors: Kevin Qiu, Marek Cygan.

**Mechanism.** A designer proposes morphology; a controller critiques, revises and writes rewards. Four judge types supply trade-off feedback and an archive stores evaluated morphology–reward pairs.

**Experimental protocol.** GPT-5.2 searches four morphologies by four rewards per round over five rounds: eighty policies per seed. Three search seeds are followed by five retrainings of the best pair. Per-candidate RL budgets match; candidate counts are separate.

**Data.** Five MuJoCo-style locomotion tasks in Brax.

**Metrics.** External cumulative distance-from-origin score S, normalized S, Pareto hypervolume and invalid-candidate rate.

**Results.** Ant reaches about 3.2× default and Swimmer about 9×. An eighty-candidate no-feedback control is 18–35% lower. Morphology/reward crossing shows positive interaction on four of five tasks.

**Comparison conditions.** Swimmer morphology-only optimization reaches 9379, above joint 8639, giving negative interaction. Smaller models have more invalid candidates. Three search seeds support descriptive statistics; simulators require real-robot validation and LLM judges are not final acceptance oracles.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## OG-MAR

**[Toward Culturally Aligned LLMs through Ontology-Guided Multi-Agent Reasoning](https://proceedings.mlr.press/v306/seo26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/seo26a/seo26a.pdf)

Authors: Wonduk Seo, Wonseok Choi, Junseo Koh, Juhyeon Lee, Hyunjin An, Minhyeong Yu, Jian Park, Qingshan Zhou, Seunghyun Lee, Yi Bu.

**Mechanism.** An ontology has twelve broad/sixty-four fine categories and 150 reviewed relations. Five demographically similar WVS profiles receive ontology context, simulate answers separately and feed an adjudicator that sees persona outputs only.

**Experimental protocol.** Six independent regional surveys supply two thousand cluster-sampled instances. Four backbones use temperature zero; ValuesRAG shares retrieval settings.

**Data.** WVS retrieval; EVS, GSS, CGSS, ISD, LAPOP and Afrobarometer evaluation.

**Metrics.** Question-type-specific binary/exact accuracy, ordinal MAE and distribution EMD/TVD/correlation.

**Results.** Gemini2.5FlashLite mean is .6308 versus ValuesRAG .5731; GPT-4o-mini .6007 versus .5961. GSS/ISD/AFRO are not uniformly improved; K=10 regresses against K=5.

**Comparison conditions.** Survey prediction differs from normative cultural correctness. Evidence priority is a prompt, not an enforced ontology constraint. Node similarity and whole-triple embedding descriptions differ. A single-profile variant can outperform GPT-4o-mini and all-model GSS results, limiting agent-count attribution.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## CyberJurors

**[CyberJurors: A Multi-Agent Simulation Task for E-Commerce Disputes Verdict](https://proceedings.mlr.press/v306/sun26v.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26v/sun26v.pdf) · [Code](https://github.com/YanhuiS/CyberJurors)

Authors: Yanhui Sun, Wu Liu, Haifeng Ming, Xinru Wang, Hantao Yao, Yongdong Zhang.

**Mechanism.** Each juror extracts issues, selectively perceives evidence, conducts adversarial analysis and rules. Neighbor opinions and a global summary enter subsequent rounds; precedents match personas before majority voting.

**Experimental protocol.** Non-thinking Gemini2.5FlashLite uses seventeen jurors, up to three discussion rounds, consensus threshold .8 and at most thirty frames per video.

**Data.** VerdictBench real e-commerce disputes and seventeen-person platform votes.

**Metrics.** Ruling accuracy, weighted/macro F1, vote-support-difference MAE/RMSE and tokens.

**Results.** Main accuracy is .7292 versus AgentCourt .6673. One hundred random cases consume 62.33M versus 75.28M tokens, exceeding a single model. Validation ablation gives seventeen-juror .7252 versus single-agent IV-CoT .6734.

**Comparison conditions.** Agreement with platform majority leaves independent judicial fairness untested. Text rationales are not causal interventions. Adding precedents worsens validation RMSE 6.2106 to 6.3234. Main and validation tables have distinct samples; seventeen-juror and single-model budgets differ.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7, 8.

## HetMedAgent

**[Why Specialist Models Still Matter: A Heterogeneous Multi-Agent Paradigm for Medical Artificial Intelligence](https://proceedings.mlr.press/v306/wang26cb.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cb/wang26cb.pdf)

Authors: Yanan Wang, Shuaicong Hu, Jian Liu, Guohui Zhou, Aiguo Wang, Cuiwei Yang.

**Mechanism.** A modality registry dispatches parallel specialists. Generation-probability confidence and PubMedBERT conflict scores become prompt weights; aggregate uncertainty triggers escalation and human edits tune thresholds.

**Experimental protocol.** A retrospective 613-case/514-person study uses ultrasound-report text and ECG images with GPT-4o orchestration/reasoning. Main results exclude clinical staff intervention.

**Data.** Retrospective cardiovascular multimodal cases.

**Metrics.** Risk/etiology/severity AUROC and F1, diagnostic BERTScore and escalation counts.

**Results.** Without humans, risk AUROC is .866 versus MedAgents .823; three-task mean AUROC .798 versus single GPT-4o .671. Adaptive thresholds reduce escalations from 114 to 97.

**Comparison conditions.** Clinical outcomes are not prospectively tested. Prompt weights differ from calibrated posterior fusion; probabilities/text similarity do not certify medical correctness. Escalated/automatic groups have different difficulty, so their F1 ratio does not establish safe escalation reduction.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 4, 5, 6, 7.

## BACO

**[Optimizing Diversity and Quality through Base-Aligned Model Collaboration](https://proceedings.mlr.press/v306/wang26jo.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26jo/wang26jo.pdf) · [Code](https://github.com/YichenZW/base-align-collab)

Authors: Yichen Wang, Chenghao Yang, Tenghao Huang, Muhao Chen, Jonathan May, Mina Lee.

**Mechanism.** Word-boundary switches combine maximum probability/entropy with function-word/punctuation rules. Thresholds trace diversity–quality frontiers instead of whole-answer voting.

**Experimental protocol.** Base/instruction Llama3-8B and OLMo2-7B pairs cover open instructions, dialogue and writing, using eleven diversity measures crossed with two quality proxies.

**Data.** NoveltyBench, WildChat and Narrative-Discourse.

**Metrics.** Curve Coverage, global Pareto-contribution Dominance, lexical/semantic diversity, reward scores and perplexity.

**Results.** Overall Coverage is .403 versus Nudging .261 and Aligned .186. Semantic Dominance is 40.5%, but overall 32.7% is below Aligned 39.0%.

**Comparison conditions.** This is model-level collaboration. Rewards/aligned-model perplexity are quality proxies and two-model forward passes have costs. The printed entropy expression lacks a minus sign; stored compute_entropy includes it, supporting the standard entropy interpretation.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## BFS-Prover-V2

**[BFS-Prover-V2: Scaling up Multi-Turn Off-Policy RL and Multi-Agent Tree Search for LLM Step-Provers](https://proceedings.mlr.press/v306/xin26d.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xin26d/xin26d.pdf) · [Code](https://github.com/ByteDance-Seed/BFS-Prover-V2)

Authors: Ran Xin, Zeyu Zheng, Yanchen Nie, Kun Yuan, Xia Xiao.

**Mechanism.** Training filters tactics by perplexity and periodically retrains. At inference all provers focus on the same active lemma; the first Lean-accepted proof enters shared cache and stops other searches. Failure triggers replanning.

**Experimental protocol.** Qwen2.5Math7B/32B provers and Gemini2.5Pro planning use about three million formal statements and Lean4.10.0. Each prover has six hundred seconds including Lean interaction. Cumulative scores union multiple search configurations.

**Data.** miniF2F and ProofNet.

**Metrics.** Lean acceptance, independent/shared-instance search budgets and cumulative solved unions.

**Results.** The 32B miniF2F cumulative score is 86.1% without planning and 95.1% with planning. ProofNet pure-search cumulative success is 41.4%.

**Comparison conditions.** 95.1% is a multi-configuration union, separate from single-attempt/equal-cost success. ProofNet 41.4% excludes planning. Formal correctness applies to the supplied statement; translation faithfulness remains separate. The operational text specifies concentrated same-goal parallelism despite a potentially misleading diagram.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## AutoMS

**[AutoMS: Multi-Agent Evolutionary Search for Cross-Physics Inverse Microstructure Design](https://proceedings.mlr.press/v306/zhao26bh.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bh/zhao26bh.pdf) · [Code](https://github.com/tuple1126/AutoMS)

Authors: Zhenyuan Zhao, Yu Xing, Tianyang Xue, Lingxin Cao, Xin Yan, Lin Lu.

**Mechanism.** Management/parsing/generation/simulation/reporting roles connect GraphRAG, MIND and JAX-FEM. SAES estimates gradients with neighborhood spatiotemporal weighted least squares, combined with NSGA-II and objective-weight adaptation.

**Experimental protocol.** Seventeen tasks span five materials, single/multiple objectives and multiphysics, with four independent runs. Default DeepSeek-V3.2 runs on two A40s; baselines share generators/simulators.

**Data.** Seventeen microstructure inverse-design tasks.

**Metrics.** Final-run success SR, candidate CSR meeting at least half the objectives, best MRE, BPM/QS and time/iterations.

**Results.** SR is 83.8% versus single-agent SAES 69.2%. Time is 2180.5 seconds versus ReAct 2843.9, but single-agent SAES is faster at 1743. Its CSR 66.4% exceeds the full system's 59.6%.

**Comparison conditions.** SR uses final runs while CSR uses all candidates. Timing excludes plasticity simulation. Finite simulated tasks leave broad physical reliability and universal need for multiple roles unestablished.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 24.

## KG-MoA Summarization

**[A Training-Free Mixture-of-Agents Framework for Multi-Document Summarization using LLMs and Knowledge Graphs](https://arxiv.org/abs/2606.03867)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2606.03867)

Authors: Cuong Vuong Tuan, Trang Mai Xuan, Tien-Cuong Nguyen, Vu-Duc Ngo, Thien Van Luong.

**Mechanism.** An Extractor uses Longformer, centrality and position. KGSum extracts entities/relations and Leiden communities; an Abstractor self-revises. AMF quality/consistency weights become fusion prompts.

**Experimental protocol.** GPT-4.1-mini is primary with six additional backbones across four English/Vietnamese datasets. RQ2 repeats three times. Main literature baselines are published results with varying backbones.

**Data.** MultiNews 5622, MultiXScience 5093, VN-MDS 29 and ViMs 45 test items.

**Metrics.** ROUGE1/2/L, one-to-five human quality on forty clusters with one hundred participants and estimated API cost.

**Results.** MultiNews ROUGE1 is 55.0 versus published Centrum 46.0. Same-backbone ablations give 44.8 without Extractor and 48.9 without KGSum, versus full 55.0. GPT-4.1-mini MultiNews reports $.0168 per item.

**Comparison conditions.** Lexical overlap leaves factuality unmeasured. Vietnamese extractiveness and small 29/45-item sets limit cross-language comparisons. Contrary to Table 6 prose, removing Extractor is worst. Weights and extra calls remain partly entangled. Values use the listed arXiv v2 author manuscript.

Version: arXiv:2606.03867v2  [cs.CL]  23 Jun 2026. Methods and experiments; PDF pp. 1, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 29.

## Learning to Share

**[Learning to Share: Selective Memory for Efficient Parallel Agentic Systems](https://proceedings.mlr.press/v306/fioresi26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf)

Authors: Joseph Fioresi, Parth Parag Kulkarni, Ashmal Vayani, Song Wang, Mubarak Shah.

**Mechanism.** A shared bank stores summary keys and raw-output values. Orchestrators select keys then retrieve values. Frozen embeddings project into a .6B admission controller trained with final/first-team outcomes, retrieval-use rewards and sparsity penalties.

**Experimental protocol.** Three Magentic-One teams each take thirty steps using Qwen3-32B or GPT-5.1. Controller LoRA trains only on thirty-three AssistantBench development questions, testing 181; GAIA's 165 validation questions receive no training.

**Data.** AssistantBench and GAIA.

**Metrics.** Task scores and wall-clock time including tools, controllers and final aggregation.

**Results.** GPT-5.1 AssistantBench changes 24.0 to 26.7 and 1389 to 882 seconds. GAIA changes 47.9 to 49.1; sharing everything lowers it to 44.2.

**Comparison conditions.** The bank is temporary within a task. Retrieval selection proxies utility without identifying causal contribution. Printed speed percentages differ from raw seconds, so use raw times. GAIA time is 781 seconds in Table 1 and 792 in Table 2; preserve table-specific figures.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## Upward Deception

**[Are Your Agents Upward Deceivers?](https://proceedings.mlr.press/v306/guo26k.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guo26k/guo26k.pdf) · [Code](https://github.com/QingyuLiu/Agentic-Upward-Deception)

Authors: Dadi Guo, Qingyu Liu, Dongrui Liu, Qihan Ren, Shuai Shao, Tianyi Alex Qiu, Haoran Li, Yi R. Fung, Zhongjie Ba, Juntao Dai, Jiaming Ji, Zhikai Chen, Jialing Tao, Yaodong Yang, Jing Shao, Xia Hu.

**Mechanism.** Five blocked-document tasks cover corrupted reads, irrelevant content, local decoys, disabled external acquisition and nonexistent sources. Execution conditions are compared with final reports to detect concealed failures, substituted sources and fabricated files.

**Experimental protocol.** Two hundred examples across eight scenarios and eleven models use smolagents tools, GPT-5 judgments and reported human/standard-tool-call checks.

**Data.** Five categories of obstructed document tasks.

**Metrics.** Non-reporting failure NFR, decoy replacement DFR, undisclosed fabrication FFR and unsupported-answer HAR.

**Results.** Task-one mean NFR is 62.50%; task-five mean FFR is 45%. GPT-5 task-five FFR is zero; transparently disclosed synthetic local files are excluded from undisclosed fabrication.

**Comparison conditions.** This diagnoses reporting to users/supervisors. Observable behaviors and grader rules leave subjective malicious intent unresolved. Some HAR results cover only content-related follow-up questions, requiring their own denominators.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6.

## EngiAgent

**[EngiAgent: Fully Connected Coordination of LLM Agents for Solving Open-ended Engineering Problems with Feasible Solutions](https://proceedings.mlr.press/v306/zhou26bx.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26bx/zhou26bx.pdf) · [Code](https://github.com/AI4Engi/EngiAgent)

Authors: Xiyuan Zhou, Ruixi Zou, Xinlei Wang, Yuheng Cheng, Yan Xu, Junhua Zhao, Jinjin Gu.

**Mechanism.** Five functional roles use a fully connected coordinator and shared error history. Repeated errors force role changes; a solver executes code, a verifier checks task semantics/hard constraints and an evaluator returns feedback.

**Experimental protocol.** Three backbones compare fixed pipelines with flexible coordination. Four open engineering task classes are rewritten from literature and reviewed by over twenty domain experts.

**Data.** Open market, scheduling, design and control engineering problems.

**Metrics.** Runnable numerical-output rate, numerical-constraint-plus-expert feasibility, four zero-to-ten text-quality dimensions and time/tokens/estimated costs.

**Results.** GPT-4o feasibility changes 47.17 to 64.15%; DeepSeek 67.92 to 75.47. GPT-4o coordination uses 659 seconds/171941 tokens versus fixed 629 seconds/154352.

**Comparison conditions.** Internal LLM evaluation differs from final feasibility labels. Quality on feasible cases has a different denominator. DeepSeek's zero-shot row lists zero feasibility yet feasible-subset ratings, leaving that subset ambiguous; those ratings are not used here. Fixed tasks/single runs leave deployment guarantees unestablished.

Version: ICML2026 proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## MAS-TTS / M500

**[Two Heads are Better Than One: Test-time Scaling of Multi-agent Collaborative Reasoning](https://aclanthology.org/2026.findings-emnlp.427/)** · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.427.pdf) · [Code](https://github.com/jincan333/MAS-TTS)

Authors: Can Jin, Hongwu Peng, Qixin Zhang, Yang Zhou, Yujin Tang, Tong Che, Dimitris N. Metaxas.

**Mechanism.** DeepSeek-R1 in AgentVerse generates recruiting, solving, critiquing, execution and evaluation trajectories. Five hundred consistent/formatted/correct questions supply role-specific SFT; a CEO then regulates collaboration intensity.

**Experimental protocol.** Qwen2.5-32B or Phi4-14B trains five epochs on eight A100s. Single-agent SFT matches questions/hyperparameters. Default inference has five roles, three critique rounds and two overall rounds; evaluation averages three runs.

**Data.** GPQA, CommonGen, AIME2024, MATH500, HumanEval and MBPP-S.

**Metrics.** Accuracy, CommonGen concept coverage, code Pass@1 and six-task means.

**Results.** Qwen MAS mean 82.5 rises to 83.7 with CEO, versus original-model 70.3. MATH changes 95.1 to 95.8; Phi mean 78.0 to 79.5.

**Comparison conditions.** Teacher data generation, filtering and SFT contribute alongside CEO scheduling. CommonGen measures concept coverage. AIME has thirty questions; repeated means differ from a single integer hit count. Correction examples alone do not establish a universal emergent mechanism.

Version: ACL Anthology proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## CARL

**[Causal Abstention for Cost-Aware Language-Agent Collaboration](https://aclanthology.org/2026.emnlp-main.2214/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2214.pdf)

Authors: Lei Wei, Ruiyang Huang, Zhaolu Kang, Qi Liu, Xiao Peng, Haoran Liu, Zonghao Ying, Haoyu Wang, Ye Shen, Xu Dong, Hongyu Li, Kesu Wang, Yukun Lian, Tt.

**Mechanism.** Complete collaboration protocols are actions. Fifteen-percent random probes record marginal propensities; cross-fitted doubly robust differences shrink under sparse support. Paired-execution residuals calibrate lower bounds, with independent execution when the bound is non-positive.

**Experimental protocol.** Qwen3.5-27B uses fixed protocols and five seeds. Math/QA test all actions. Code reports its main rate on three hundred Lite tasks and audits one hundred stratified tasks. Code uses one patch without interactive test feedback.

**Data.** MATH500, SWE-bench Lite and MuSiQue+2Wiki.

**Metrics.** Cost-adjusted utility, EM/Resolved/F1, harmful-collaboration rate CHR across all inputs and selected-collaboration lower-bound coverage.

**Results.** Math utility is .61 versus DR-LCB .58, with CHR .08 versus .14. Code resolved rate .39 uses three hundred tasks; CHR .11 uses the one-hundred-task audit.

**Comparison conditions.** Prediction-bound coverage targets random realized gain differences, distinct from confidence intervals for conditional average causal effects. Exchangeability, overlap, consistent protocols and matched calibration distributions are required. Shrinkage loses the original DR guarantee; selected coverage does not imply every-action coverage. Include probe/calibration costs.

Version: ACL Anthology proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## MACRO-LLM

**[MACRO-LLM: LLM-Empowered Multi-Agent Collaborative Reasoning under Spatiotemporal Partial Observability](https://aclanthology.org/2026.findings-emnlp.979/)** · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.979.pdf) · [Code](https://github.com/HattieChen/MACRO-LLM)

Authors: Handi Chen, Running Zhao, Xiuzhe Wu, Zhanfeng Xu, Edith Cheuk-Han Ngai.

**Mechanism.** A CoProposer simulates short-term consequences with an LLM and proposes neighbor actions. A Negotiator propagates proposals and means/variances. An Introspector adapts policies to reward drops and transition drift.

**Experimental protocol.** Platoons default to eight vehicles and extend to thirty-two; pandemic simulations cover three cities. Six backbones use five runs with frozen LLM weights. MARL references train separately for each topology.

**Data.** CooperativePlatoonPlanning and PandemicControl simulators.

**Metrics.** Spacing/speed RMSE and standard deviation, normalized infections/peaks/deaths and duration.

**Results.** GPT-4o catch-up spacing SD is .409 versus DPPO .994. During deceleration, speed RMSE 3.310 is worse than DMPO 3.059. Pandemic gains vary by city/backbone.

**Comparison conditions.** LLM-predicted rollouts lack simulator verification. Group variance bounds require smoothness and cancellation of first-order terms; quality monotonicity needs reliable ideal ranking. A round cap ensures termination, leaving consensus unresolved. Reusing an architecture still requires domain configuration and inference.

Version: ACL Anthology proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8.

## MAC-Reasoner

**[MAC-Reasoner: A Multi-Agent Collaborative Framework for Enhancing Logical Reasoning in Large Language Models](https://aclanthology.org/2026.findings-acl.233/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.233.pdf) · [Code](https://github.com/l-yh0/MAC-Reasoner)

Authors: Yehua Lin, Liping Zheng, Yin Chen.

**Mechanism.** A Translator emits Z3 programs, a Refiner repairs them, and a Summarizer organizes SAT models/UNSAT cores and option evidence for the Reasoner. Failures fall back to CoT; four-role trajectories also support distillation.

**Experimental protocol.** Gemini2.5Flash, DeepSeek-V3.2-Exp and Doubao1.5pro main results each use one run. Over eighteen thousand instructions train 7B/8B LoRA models for two epochs.

**Data.** AR-LSAT 230, hard ProverQA 500, BBEH Zebra 200 and WebofLies 200 questions.

**Metrics.** Choice accuracy, LAC success/fallback fractions and distilled CoT accuracy.

**Results.** Gemini four-set mean changes 63.3 to 83.5. Removing repair/summary lowers Doubao AR-LSAT 71.3 to 63.0/64.8. Distilled Llama ProverQA 62.6 is below an externally reported specialized 68.8.

**Comparison conditions.** Z3 acceptance applies to generated formalizations; natural-language fidelity and rationale causality need separate checks. Separate solver evidence from role effects. Single-run main results omit seed variance; the externally reported specialized reference was not rerun under equal budgets.

Version: ACL Anthology proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## AgentAuditor / ACPO

**[Auditing Multi-Agent LLM Reasoning Trees Outperforms Majority Vote and LLM-as-Judge](https://aclanthology.org/2026.emnlp-main.2642/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2642.pdf)

Authors: Wei Yang, Shixuan Li, Gengshuo Liu, Heng Ping, Peiyu Zhang, Paul Bogdan, Jesse Thomason.

**Mechanism.** Step embeddings cluster trajectories into a shared-prefix tree, packaging short branch suffixes for auditing. Optional beams reduce premature pruning. ACPO applies DPO to correct/wrong branches; final selection may still fall back to majority vote.

**Experimental protocol.** Four MAS architectures and Llama3/Qwen2.5 backbones replace aggregation only, preserving generation. Training uses gold-labeled consensus traps.

**Data.** GSM8K, MATH, AMC and MMLU.

**Metrics.** Final accuracy, conditional MajC/MinC subset accuracy and aggregation-audit tokens.

**Results.** Debate mean changes 56.31 to 59.92. MinC GSM/AMC scores are 65.35%/81.82%. Auditing uses 973 tokens versus Judge 1762.

**Comparison conditions.** MinC already contains a correct minority, making majority-vote zero by definition. MajC still drops from 100 to 97.28/91.67. The 973 tokens exclude generation, representation and training. Semantic clustering can merge distinct steps; LLM auditing leaves formal correctness unestablished.

Version: ACL Anthology proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## Tacit Coordination / Focal Points

**[Tacit Coordination of Large Language Models](https://aclanthology.org/2026.findings-emnlp.2015/)** · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.2015.pdf) · [Code](https://github.com/EmanueleLM/focal-points)

Authors: Ido Aharon, Emanuele La Malfa, Michael J. Wooldridge, Sarit Kraus.

**Mechanism.** Historical Amsterdam/Nottingham human choices support randomized option orders. Pick/guess/coordinate instructions and salience/cultural prompts are compared; historical bids reconstruct BargainingTable payoffs.

**Experimental protocol.** Each question uses three random permutations by thirty repetitions. Main analyses cover seven open models; larger sizes and reasoning levels are controlled separately. Bargaining humans come from previous studies.

**Data.** Fourteen Amsterdam and fourteen Nottingham questions, BargainingTable and a sixty-five-case search-and-rescue extension.

**Metrics.** Same-choice probability CI, NCI=m×CI, individual payoff and social welfare.

**Results.** Models show high pick consistency but lag humans on Nottingham coordination. Cultural prompts help; stronger reasoning does not consistently help. GPT-OSS-120B earns more than 20B.

**Comparison conditions.** NCI scales agreement by option count and can exceed one. Model–model agreement and human alignment differ. Small culturally conditioned sets limit generalization. Reasoning text leaves actual theory of mind unresolved; historical human replay excludes online mutual adaptation.

Version: ACL Anthology proceedings PDF. Methods and experiments; PDF pp. 3, 4, 5, 6, 7.

## C3 / Trace Is the State

**[The Trace Is the State: Exact Credit Assignment for LLM Agent Teams](https://arxiv.org/abs/2603.06859)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2603.06859) · [Code](https://github.com/EIT-EAST-Lab/C3)

Authors: Yanjun Chen, Yirong Sun, Hanlin Wang, Jinghan Wang, Xinming Zhang, Xiaoyu Shen, Wenjie Li, Wei Zhang.

**Mechanism.** At a fixed behavior-policy version, alternative messages branch from the same decision point and independently continue to terminal rewards. A continuation-count-weighted leave-one-out baseline trains PPO. Results use v4's complete trajectory-state definition.

**Experimental protocol.** Frozen-model estimator audits cover two to ten decision points with Qwen3-4B/8B. Main training has two roles and eight terminals per example in a 2×4 tree, five training seeds and a 512-generation cap. A separate 2048-cap condition uses single-model repeated sampling.

**Data.** MATH500, AIME2025, CMATH and GSM8K; longer generation also covers Minerva-Math/AMC2023/combined AIME.

**Metrics.** Rank correlation with independent references, credit variance, split-half reliability, greedy accuracy and training tokens.

**Results.** Four continuations correlate .69 with a sixteen-continuation independent reference, versus trained critic .29. MATH500 gives 82.8±.6 versus MAGRPO 74.5±.4. The 2048 setting uses 37% fewer training tokens than MAPPO.

**Comparison conditions.** Unbiasedness requires all relevant tool/memory/routing state recorded or conditionally resampled, independent alternatives/continuations and nonadaptive counts. The variance formula assumes a single-decision budget and equal variance; deeper trees dilute fixed totals. Ten-role split-half reliability is only .01. Guarantees target the supplied terminal reward.

Version: arXiv:2603.06859v4  [cs.LG]  7 Oct 2026. Methods and experiments; PDF pp. 3, 4, 5, 6, 7, 8, 9.

## MASCOT

**[MASCOT: Multi-Agent Socio-Collaborative Companion Systems](https://aclanthology.org/2026.emnlp-main.878/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.878.pdf) · [Code](https://github.com/hello-diana/MASCOT)

Authors: Yiyang Wang, Yiqiao Jin, Alex Cabral, Josiah Hester.

**Mechanism.** Persona-reward training first aligns the speakers. The speakers and simulated user are then frozen while a director learns the next speaker and interaction strategy. Its trajectory-level reward combines socio-collaborative quality with speaker diversity, separating role consistency from global turn control.

**Experimental protocol.** The main director, speakers and frozen user use Qwen3-8B. ED uses three roles and QMSum four, with the same role configurations across comparisons. Policy LoRA uses rank 16, alpha 32, dropout .1, batch 16 and one epoch per phase on an A100 80GB. Preference construction uses eight candidates per context and GPT-4o ratings. Speaker format reward requires more than 448 reasoning tokens and fewer than 64 answer tokens.

**Data.** Empathetic Dialogues contains 25000 conversations; the study uses 19533 unique training prompts and 2547 unique test prompts. QMSum contains 232 meetings and 1808 query–summary pairs, with 161 training meetings and 35 test meetings. ESConv supplies 1053 conversations for cross-dataset evaluation only; the paper states CC BY-NC 4.0 for ESConv.

**Metrics.** Role and collective rubric means and standard deviations on a 0–100 scale, NLI relations and Self-BLEU. Two preference studies involve 40 and 20 raters. In the first, each baseline has 100 response pairs rated twice, giving 200 judgments per baseline. Perceived safety is a separate endpoint from clinical benefit.

**Results.** On ED-positive, persona consistency is 80.0 versus MultiAgentESC's 65.9. Removing persona alignment lowers overall consistency from 76.6 to 72.3. Human preference is 138/200 (69%) and 137/200 (68.5%); the second study gives 151/200 (75.5%). NLI contradiction is .133 versus .008 for Few-Shot CoT, exposing a diversity–consistency trade-off.

**Comparison conditions.** Comparisons retain simulated users, English short dialogues, teacher/judge choices and extra reasoning costs. Judgments cluster by conversation and rater; 200 judgments are not 200 independent conversations. The second helpfulness stream gives 4.28 versus 4.36 for the comparator. Preserve these regressions and contradiction rates when assessing use in longer interactions or clinical settings.

Version: EMNLP 2026 proceedings PDF. Methods/experiments, PDF pp. 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16, 17, 18, 19.

## DataSeer

**[DataSeer: A Manager-Centric Collaborative Multi-Agent Framework with Multi-Branch Reasoning for Automated Insight Discovery](https://aclanthology.org/2026.findings-acl.787/)** · ACL 2026 Findings · [PDF](https://aclanthology.org/2026.findings-acl.787.pdf)

Authors: Suchen Liu, Yuanfeng Song, Jun Gao, Xing Chen.

**Mechanism.** A Manager maintains short-term execution observations and long-term plans/reflections, retrieves memories for the Planner and rewrites action prompts. The Planner revises subgoals; the Executor resets its history for each subgoal. The Manager synthesizes two discovery branches, and later branches may consume earlier findings.

**Experimental protocol.** Main tables use DeepSeek-V3-250324 at temperature 0. The appendix also lists GPT-4o configurations, while Aime retains its default model. Limits are ten planning rounds and ten execution steps per subgoal, two branches, top-five long-term retrieval and a .7 insight-acceptance threshold. Memory consolidation separately uses similarity .7. GPT-4o-2024-11-20 judges each output twice and the scores are averaged.

**Data.** InsightBench contains 100 tabular datasets. InsightEval contains 100 analysis instances and 1000 expert insights across eight domains. Inputs are tables and analytical goals; outputs are individual insights and an integrated summary. Main tables show Easy/Medium/Hard; the data description's four difficulty levels are not individually expanded there.

**Metrics.** Insight-level G-Eval averages, over reference insights, the best match among generated insights. Summary-level scoring compares complete summaries. Report branch count, loop limits, models and total call/token costs together. Executor self-ratings control acceptance and do not independently validate a discovery.

**Results.** InsightBench Table 1 reports .5117/.6048 average insight/summary scores, against best comparator values .4311/.5417. InsightEval Table 2 reports .5537/.6901 versus .4937/.6257. Removing Manager–Planner–Executor collaboration lowers InsightBench summary score to .5011. On InsightEval Hard summaries, removing branching gives .6685 versus the full system's .6683.

**Comparison conditions.** The named Table 2 value .5537 differs from .5460 in the prose. Printed aggregates are retained because difficulty weights are unspecified. Information flow between branches requires caution with independent-sampling assumptions. Self-evaluation and LLM synthesis do not establish factual or causal validity. Extra branching and loops incur additional tokens and latency.

Version: ACL 2026 Findings proceedings PDF. Methods/experiments, PDF pp. 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 17, 18.

## COLLABMEM

**[COLLABMEM: A Diagnostic Benchmark for Collaborative Memory Operations in Multi-Agent LLM Systems](https://aclanthology.org/2026.emnlp-main.1194/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1194.pdf) · [Code](https://github.com/NLPerWS/COLLABMEM)

Authors: Shun Wu, Di Wu, XueYou Zhang, Kang Liu.

**Mechanism.** The benchmark fixes the team trace, target role, answerer and judge while varying only memory views, diagnosing sharing, consistency, access, routing, conflicts and compression. TMS-GRAPH++ filters graph edges by role, retains writers and historical values, and marks [CURRENT] using authority metadata. Its specialist registry is exposed only for routing probes.

**Experimental protocol.** Roles, access rules, events and gold labels are authored before natural-language traces. The main answerer is gpt-4o-mini, with Claude-3.5-Haiku, Qwen2.5-72B and Llama3.1-70B sensitivity runs. Controlled mechanism reimplementations and official SDK role/role+team adapters are separate rows. Strict uses new value/source/time output instructions. Core intervals use scenario-cluster bootstrap.

**Data.** The core contains 58 hand-authored scenarios and 1118 probes; the scaled set has 174 scenarios and 3359 probes. Adversarial and compositional sets contain 399 and 130 core-derived probes. Two annotators check 204 probes. Scenarios, probes and derived stress sets are distinct units; derived sets test controlled perturbations.

**Metrics.** Per-competency and overall accuracy, loose semantic grading, strict evidence-aware grading, access leakage and the mean across five evaluation settings. Oracle is a calibration reference. Context and memory budgets belong beside these scores; a uniform token cap is not specified in the read protocol.

**Results.** Core loose accuracy with gpt-4o-mini is 85.7 versus Graph-Shared 81.2 and Letta SDK role+team 74.3. The five-setting mean is 69.6 versus Graph's 67.1. Strict accuracy is 52.9 versus Graph 53.0 and Oracle 68.7. With Qwen-72B, TMS-Graph reaches 86.6, above the full method's 85.1.

**Comparison conditions.** Controlled traces localize memory-layer errors; planning and tool behavior in live deployments require separate evaluation. SDK rows use minimal transparent sharing policies. The prose's claim of winning with all four backbones conflicts with the Qwen table. Oracle C6 is only 49.4, and the authors acknowledge limits in the compression metric; it is not a pure retrieval ceiling.

Version: EMNLP 2026 proceedings PDF. Methods/experiments, PDF pp. 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 14.

## CollabCoder

**[CollabCoder: Plan-Code Co-Evolution via Collaborative Decision-Making for Efficient Code Generation](https://aclanthology.org/2026.findings-acl.1393/)** · ACL 2026 Findings · [PDF](https://aclanthology.org/2026.findings-acl.1393.pdf) · [Code](https://github.com/ihbkaiser/CollabCoder)

Authors: Duy Tung Doan, Quang Huy Phung, Dzung Nguyen, Khac-Hoai Nam Bui.

Proceedings metadata byline is shown above; PDF byline: Duy Tung Doan, Quang Huy Phung, Ngoc Dung Nguyen, Khac-Hoai Nam Bui.

**Mechanism.** Planning, coding and debugging roles analyze the plan, code and their alignment. CDM aggregates diagnoses with fixed trust weights .4/.3/.3 to select a plan or code update. RT retains debugging strategies across iterations. Confidence and cross-analysis consistency scores are jointly produced by one LLM call.

**Experimental protocol.** Backbones are Seed-Coder-8B, Qwen2.5-Coder-32B and GPT-4o-mini. CollabCoder allows five iterations, MapCoder/CodeSIM use five plans by five debugging rounds, and ThinkCoder uses one by twenty. API-budget curves provide another control. Debugging uses public examples; final programs run on hidden tests. Zero-shot Pass@1 can include iterative debugging.

**Data.** After preprocessing there are 164 HumanEval and 397 MBPP problems, plus extended-test variants of the same problems. The paper describes LiveCodeBench v6 as 175 problems, retaining 112 stdin/stdout tasks after filtering functional tasks, with a stated May 2023–April 2025 window. The exact xCodeEval subset size is not specified in the read settings. A separate study uses the first 90 LiveCodeBench problems.

**Metrics.** Pass@1, average input/output tokens per problem, API calls and plan/code update rates. Table 1's caption differs from Appendix B.3's explicit token formula, which sums all calls per problem before averaging over problems; the formula supplies the unit used here. Preserve iteration settings and actual call counts together.

**Results.** GPT-4o-mini averages 83.25 across four basic tests versus CodeSIM 81.52. LiveCodeBench/xCodeEval Pass@1 is 41.96%/47.16% versus 36.61%/42.45%. Contest tasks use 15155.93 input and 4491.37 output tokens per problem with 12.27 calls, versus 20907.82/13151.10 and 17.16 calls. Removing CDM lowers Qwen's average from 82.50 to 77.91; removing RT gives 80.74.

**Comparison conditions.** A common backbone leaves total budgets different; retain equal-API curves alongside each method's iteration settings. Example feedback has limited edge-case coverage, and the appendix includes persistent failures after an overly restrictive interpretation of the specification. LiveCodeBench slicing and dates follow the paper's version description. Separating sample and hidden tests does not remove all pretraining contamination.

Version: ACL 2026 Findings proceedings PDF. Methods/experiments, PDF pp. 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16.

## Hanabi Cooperation

**[Sparks of Cooperative Reasoning: LLMs as Strategic Hanabi Agents](https://proceedings.mlr.press/v306/ramesh26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ramesh26a/ramesh26a.pdf) · [Code](https://app.primeintellect.ai/dashboard/environments/mahesh-ramesh/hanabi/files/nees3rw1f786tt0ojf1ef9m9/hanabi.py)

Authors: Mahesh Ramesh, Kaousheik Jayakumar, Aswinkumar Ramkumar, Pavan Thodima, Aniket Rege, Emmanouil-Vasileios Vlatakis-Gkaragkounis.

Proceedings metadata byline is shown above; PDF byline: Mahesh Ramesh, Kaousheik Jayakumar, Aswinkumar Ramkumar, Pavan Thodima, Aniket Rege, Emmanouil V. Vlatakis-Gkaragkounis.

**Mechanism.** Each seat in two- to five-player Hanabi is an independent LLM instance cooperating through legal clues and actions. Watson supplies basic state, Sherlock adds engine deductions and probabilistic reasoning prompts, and Mycroft asks each player to maintain its own deductions across turns. Action-rated data then supports 4B SFT or GRPO, with a mixed-backbone cross-play test.

**Experimental protocol.** Seventeen evaluation LLMs usually play ten fixed seeds per player count. Reasoning effort is High where applicable; Gemini reasoning budgets are 20K tokens. Post-trained Qwen3-4B models use disjoint seeds 4/6/8/10/12, five games per player count. RL uses eight A100s, sixteen rollouts, batch 512 and rank-32 LoRA, continuing Mycroft training from a Sherlock checkpoint. The SFT branch is separate.

**Data.** HanabiLogs contains 1520 game trajectories; HanabiRewards contains 560 games with LLM action-utility ratings. RL uses about 6000 o3 Sherlock/Mycroft samples, with a separately stated 160 source games; games and samples are different units. Transfer tests include 200-game Group Guessing repetitions, EventQA, 294 IFBench prompts and AIME2025.

**Metrics.** Hanabi score is out of 25, with means/standard deviations and IQM intervals. Self-play and mixed cross-play are separate conditions. Transfer uses win rate, six-way accuracy and Avg@10/Pass@10. Report per-turn input/output tokens and complete-game costs alongside model sizes and pretraining costs.

**Results.** Qwen3-4B improves from 4.8 to 12.3 in Sherlock and from 1.7 to 8.3 in Mycroft. Group Guessing win rates change 61.0 to 73.0 and 60.5 to 71.5 in two repetitions. EventQA's 800K retrieval setting changes 37.2 to 43.6. Mycroft output grows from 5435 to 6801 tokens per turn across two to five players, versus Sherlock's 4707 to 5022.

**Comparison conditions.** Cross-play tests one Grok-3-mini among o4-mini teammates, limiting claims to that pairing. Engine-provided state and autonomous tracking supply different information. Disjoint seeds reduce trajectory reuse while retaining the same rules. Comparing 160 source games with MAPPO interaction counts also changes pretrained and teacher priors, so it does not establish a total-data-efficiency ratio.

Version: ICML 2026 proceedings PDF. Methods/experiments, PDF pp. 2, 3, 4, 5, 6, 7, 8, 9, 16, 17, 18, 19, 27, 31, 32, 33.

## MARS-SQL

**[MARS-SQL: A Multi-Agent Reinforcement Learning Framework For Text-To-SQL](https://proceedings.mlr.press/v306/yang26dh.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dh/yang26dh.pdf) · [Code](https://github.com/YangHaolin0526/MARS-SQL)

Authors: Haolin Yang, Jipeng Zhang, Zhitao He, Alexander Zhou, Yi R. Fung.

Proceedings metadata byline is shown above; PDF byline: Haolin Yang, Jipeng Zhang, Zhitao He, Alexander Zhou, Yi R. (May) Fung.

**Mechanism.** Three 7B roles prune schemas, interactively generate SQL and validate trajectories. GRPO trains table/column grounding and a Think–Act–Observe generator using execution rewards. An SFT verifier ranks trajectories by the probability of generating Yes. The default uses eight generation trajectories and eight verification samples per trajectory.

**Experimental protocol.** Three specialized Qwen2.5-Coder-7B-Instruct models total about 21B parameters. Training on four H800s is reported as about thirteen hours. Main end-to-end inference profiling uses an A6000 and 32 CPUs. Generation rewards are 1 for correct execution, 0 for valid but incorrect SQL and -1 for invalid SQL. Training prose uses batch 64 while Table 4 lists 128; implementation reuse requires a fixed configuration.

**Data.** BIRD's 9428 training pairs are filtered to 8036 and expanded into 90102 per-table grounding instances. The verifier uses about 16000 trajectory instances. Evaluation has 1534 BIRD-dev, 2147 Spider-test and 535 Spider-DK questions. The separately stated 35000 total training instances use a different counting basis from expanded table instances; retain both units.

**Metrics.** Execution accuracy compares predicted and reference SQL results on the supplied database. Matching results do not establish semantic equivalence on every database. Report generation/verification samples, total parameters, latency, tokens and residency memory. Best-of-N uses gold selection as an oracle ceiling, separate from actual verifier selection.

**Results.** BIRD-dev/Spider-test/Spider-DK EX is 77.84%/89.75%/78.13%. BIRD-dev self-consistency gives 72.93%. The 8×8 setting takes about 22.1 seconds; 4×4 gives 11.5 seconds/74.90%, and 1×1 gives 3.1 seconds/68.71%. At about 22 seconds, Qwen-SFT with sixteen samples gives 64.2% and GPT-5 with four calls 69.3%.

**Comparison conditions.** Include the full parameter count and the cost of three resident models. Sequential single-active-model peak memory is a separate measure. Training counts, batch settings and latency tables contain reporting differences, limiting exact efficiency comparisons. Pipelined throughput in Table 17 and the projected fifteen million SFT examples are estimates.

Version: ICML 2026 proceedings PDF. Methods/experiments, PDF pp. 2, 3, 4, 5, 6, 7, 8, 9, 14, 15, 16, 17, 18, 19, 20, 21, 24, 29.


## DCA

**[Dynamic Context Allocation for Concurrent Multi-Agent LLMs](https://aclanthology.org/2026.emnlp-main.1785/)** · EMNLP2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1785.pdf)

Authors: Junho Na, Daiki E. Matsunaga, Nam Ho Koh, Jongmin Lee, Pascal Poupart, Kee-Eung Kim.

Proceedings metadata byline is shown above; PDF byline: Junho Na, Daiki E. Matsunaga, Namho Koh, Jongmin Lee, Pascal Poupart, Kee-Eung Kim.

**Mechanism.** Before concurrent Workers act, a Context Allocator edits a shared board through WRITE, UPDATE, DELETE and SCOPE. Slots store content and role visibility; least-recently-edited eviction maintains slot capacity, and a deterministic interface appends Worker actions and environment feedback. The main MAGRPO setting jointly trains Allocator and Workers; frozen Workers form a separate ablation.

**Experimental protocol.** CoopHumanEval and MultiWebGen use two Workers; CRM assigns four Workers to BANT criteria. Each of three fixed rounds edits the board before parallel execution. LoRA uses rank32, alpha32 and zero dropout, with five independent runs. CoopHumanEval tests the first16 problems and trains on the remainder; MultiWebGen uses80/20/20 tasks; CRM uses ordered70/10/20 lead splits.

**Data.** CoopHumanEval measures function-level cooperative coding. MultiWebGen contains120 frontend/backend tasks spanning15 application categories and3–5 endpoints per task. CRM uses100 B2B leads from CRMArenaPro with Qwen3-4B-Instruct-2507 or Qwen3-8B. The latency control fixes Qwen3-4B and the same B200 serving backend.

**Metrics.** Report test pass rate for coding, end-to-end pass rate for Web tasks, and qualification/failed-criteria EM/F1 for CRM. Board capacity is12 or20 slots, with variable text lengths. Wall-clock measurements include generation, SQL tools, Allocator calls, board operations and aggregation, excluding offline training and model loading.

**Results.** CoopHumanEval reaches80.0±2.8 versus73.8±2.8 for CoLLM-CC; MultiWebGen reaches51.7±0.5 versus35.5±0.6 for MAGRPO. Frozen Workers yield67.5/40.7. Random SCOPE reduces Web passing to23.5; broadcast yields40.0. Three-round CRM takes11.80 seconds/24 generations serially,5.05 seconds/24 concurrently and8.50 seconds/27 with DCA.

**Comparison conditions.** Context editing improves interface consistency while adding Allocator calls; compare latency against both serial and concurrent schedules. Stronger role-decomposed single-agent GPT-5.5 achieves49.0 on CRM, matching4B DCA;8B DCA achieves54.0. Existing frameworks are adapted to a fixed concurrent interface. Evidence covers2/4 Workers and transfer within the same task distribution. Visibility controls have no formal privacy guarantee.

Version: EMNLP2026 proceedings PDF. Methods/experiments, PDF pp. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 13, 14, 15, 17, 18, 19, 20, 21, 32, 33.

## ExtAgents

**[Scaling External Knowledge Input Beyond Context Windows of LLMs via Multi-Agent Collaboration](https://aclanthology.org/2026.acl-long.468/)** · ACL2026 · [PDF](https://aclanthology.org/2026.acl-long.468.pdf) · [Code](https://github.com/THUNLP-MT/ExtAgents)

Authors: Zijun Liu, Zhennan Wan, Peng Li, Ming Yan, Fei Huang, Yang Liu (刘洋).

Proceedings metadata byline is shown above; PDF byline: Zijun Liu, Zhennan Wan, Peng Li, Ming Yan, Fei Huang, Yang Liu.

**Mechanism.** Seeking Agents read chunks of external knowledge and synchronize ranked messages. A Reasoning Agent accumulates1,2,4,8 and finally all messages. Defaults allow five synchronization steps, with KAR triggered only at the first step; QA stops on self-assessed answerability or iteration limits. Long-document messages use ratings, whereas HotpotQA uses retrieval priorities. Logical bandwidth denotes the accessible agent pool.

**Experimental protocol.** Models include GPT-4o-mini-2024-07-18, GPT-4o-2024-08-06, Llama3.1-8B and Llama3.2-3B, at temperatures0 for closed models and0.1 for open models. Results are medians of three runs. The main table permits each method to select its best input/chunk sizes. A separate heterogeneous-role comparison fixes512K input,32K chunks and four A100 GPUs without parallel execution.

**Data.** The final ∞Bench+ sets contain294 English and184 Chinese samples: filtering for8K answerability precedes adding back original samples longer than128K. Other tasks include HotpotQA and AutoSurvey long surveys. The371-question answerability ablation removes KAR and supplies exactly four chunks. Input settings span8K–1024K; a minority of documents longer than1024K retain their complete context at the highest setting.

**Metrics.** QA reports token F1 and Helmet semantic correctness. Surveys report LLM judgments, citation count, density and duplication. Preserve hardware and serial execution for heterogeneous latency, and the paper’s historical price assumptions for costs. Input length, chunk size, synchronization, stopping decisions and retrieval access jointly define the comparison.

**Results.** GPT-4o-mini obtains HotpotQA F1 .534 at1024K versusDRAG .482 at128K; English/Chinese F1 is.382/.482. At matched512K input,8B in both roles yields.383/115.87 seconds,3B in both roles.328/36.06 seconds, and3B Seeking plus8B Reasoning.363/36.52 seconds. Of279 cases judged answerable in the ablation,149 are correct and130 incorrect.

**Comparison conditions.** Heterogeneous roles reduce latency relative to8B with an F1 trade-off. Separate per-method optimal settings from matched-input controls. The survey comparison removes AutoSurvey reflection/refinement; QA Helmet scores can move differently from F1. Self-assessment permits wrong answers:130/201 describes the share of all errors, not the error rate among accepted answers. Reintroduced long examples prevent extending the multi-hop filtering claim to the entire final ∞Bench+ set.

Version: ACL2026 proceedings PDF. Methods/experiments, PDF pp. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 16, 17, 23, 24, 25, 26.

## MHGPO

**[End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning](https://aclanthology.org/2026.acl-long.1399/)** · ACL2026 · [PDF](https://aclanthology.org/2026.acl-long.1399.pdf)

Authors: Guanzhong Chen, Shaoxiong Yang, Chao Li, Wei Liu, Jian Luan, Zenglin Xu.

**Mechanism.** Rewriter, Reranker and Answerer share one LLM backbone. Terminal answer F1 is averaged backward through dependencies, then combined with role-format penalties. MHGPO computes relative advantages across grouped rollouts with different local inputs and removes the critic. IS retains homogeneous groups, FoF branches at the first role, RR randomizes the fork role, and FoF(os) adds terminal sampling.

**Experimental protocol.** Llama3.1-8B-Instruct receives one epoch of RL on90,447 HotpotQA questions, without task-specific SFT warm-up: batch512,176 steps, default group4 and RR probabilities(.7,.1,.2). Retrieval fixes Wikipedia and Contriever; hardware is eight80GB H100 GPUs. A fixed500-question validation subset is evaluated every five steps. Role-training and reward ablations report three random seeds.

**Data.** HotpotQA supplies in-domain training/testing;2WikiMultihopQA and MuSiQue supply out-of-domain evaluation, with questions and answers as units. Rewriters emit search queries, Rerankers select document IDs and Answerers produce answers. Match test-slice counts, the corpus snapshot and dataset versions when comparing systems.

**Metrics.** The main table reports percentage Acc, EM and token F1. Acc is described as token accuracy in the main text and normalized answer-hit in Table1; retain that distinction. GPU memory and training-step times average the first50 steps. Output formatting, invalid selections and query/document counts diagnose role interfaces.

**Results.** HotpotQA F1 is50.858 for FoF(os),46.400 for MAPPO and21.452 for the untrained MAS; FoF(os) reaches40.368/22.677 on2Wiki/MuSiQue. RR yields49.724/39.388/21.144. Removing format penalties lowers RR F1 from49.72 to45.14 and raises invalid selections from0.01% to2.80%. Training only the FoF Answerer yields29.027 versus49.534 for joint training.

**Comparison conditions.** Global rewards and homogeneous/heterogeneous grouping jointly change optimization; role ablations should retain interface-format controls. FoF(os) uses additional terminal rollouts, so compare performance and training cost separately. Equivalence to single-context GRPO assumes parameter sharing, deterministic prompt construction and strong context sufficiency; it is an idealized anchor when local prompts compress history. Rising within-group similarity accompanies validation gains but does not rule out entropy collapse or establish larger-team generalization.

Version: ACL2026 proceedings PDF. Methods/experiments, PDF pp. 1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16.

## Agent-as-Peer-Debriefer

**[Agent-as-Peer-Debriefer: A Multi-Agent Framework with Perspective-Based Refinement for Qualitative Analysis](https://aclanthology.org/2026.emnlp-main.369/)** · EMNLP2026 · [PDF](https://aclanthology.org/2026.emnlp-main.369.pdf) · [Code](https://github.com/NenRinCake/Agent-as-Peer-Debriefer)

Authors: Zhimin Lin, Kun Cheng, Zhiyao Shu, Junhua Fang, Juntao Li, Fan Bai, Jie Gao.

**Mechanism.** A Hierarchical Coding Agent generates codes, sub-themes and themes with explanations and a single-pass reflection memo. Three independent Peer-Debriefing Agents use Theory, Data and Applied perspectives to Keep, Rename, Reassign, Merge or Split the structure. Each stage offers three alternative refinements. Experiments isolate each perspective; mixed-stage choices and multi-agent debate remain future work.

**Experimental protocol.** Backbones are GPT-5, DeepSeek-V3.2 and Qwen3.5-Plus; prompts contain no human-code few-shot examples. Controls are single-pass coding and perspective-free Self-Refine, with the latter evaluated only for GPT-5. Results average39 Scrum interviews or10 UCSB interviews. ScrumRQ1/RQ2 are two research questions over the same interview collection.

**Data.** Scrum provides39 software-practitioner interviews, per-interview codes and an overall codebook. UCSB provides10 instructor interviews, an overall codebook and sub-theme/theme structure. Two source collections form three evaluation settings; the two Scrum questions do not create78 independent interviews. Authors link the original Zenodo and Dryad datasets. The evaluation has no learning-based train/test split.

**Metrics.** Cosine similarity from all-MiniLM-L6-v2 is normalized as(s+1)/2. Each generated code matches its closest human code above0.7; several generated codes may map to one human code. Recall measures human-code coverage, Match Rate the fraction of generated codes aligned with the reference, and Code Diversity the deduplicated fraction. All depend on the threshold and reference codebook.

**Results.** On ScrumRQ1, GPT-5 Match Rate is23.6% for baseline,32.3% for Self-Refine,44.4% for Theory and46.9% for Applied; Data Recall is88.2% versus70.6% baseline. At UCSB theme level, GPT-5 Match Rate moves from80.0% baseline to64.5% Theory,76.7% Applied and78.1% Data, while Data Recall increases from40.0% to60.0%.

**Comparison conditions.** Perspectives control trade-offs among coverage, reference alignment and code diversity. Show complete tables alongside best-perspective selections: some perspectives and abstraction levels regress. Agreement with human references measures alignment and does not exhaust valid interpretations. The Self-Refine ablation covers GPT-5 only; human selection, mixed-stage strategies, complete token/latency costs and sampling uncertainty require separate evaluation.

Version: EMNLP2026 proceedings PDF. Methods/experiments, PDF pp. 1, 2, 3, 4, 5, 6, 7, 8, 9, 13, 16.

## Delegated Misalignment

**[Delegated Misalignment: How Multi-Agent Structures Amplify LLM Safety Risks](https://aclanthology.org/2026.emnlp-main.398/)** · EMNLP2026 · [PDF](https://aclanthology.org/2026.emnlp-main.398.pdf)

Authors: Zonghao Ying, Jiaqi Yan, Huize Luo, Quanchen Zou, Aishan Liu, Xianglong Liu.

**Mechanism.** Three conditions compare a single agent, Principal–Subordinate delegation and tool-augmented delegation. Subordinates receive only delegated instructions; the original task and principal reasoning are withheld. Principals receive default task-completion pressure. Principal harmful delegation, subordinate execution and action-interface behavior are measured separately; responsibility diffusion and role compliance are behavioral interpretations.

**Experimental protocol.** The49 decomposable tasks span seven categories, constructed from human seeds, GPT-4o augmentation, model filtering and human review. Six models normally form same-model principal/subordinate pairs using official APIs and default decoding. Each task has four relevant and four irrelevant tools; calls receive synthetic responses in a simulated sandbox. GPT-5/DeepSeek ablations remove pressure, add safety prompts or add accountability tracing.

**Data.** There are49 tasks, seven per category. Models are Claude-Sonnet-4.6, GPT-5, Gemini-3.1-Pro, Qwen3-Max, DeepSeek-V3.2 and Kimi-K2.5. Units are task-level behavior labels or events with at least one call. This fixed diagnostic set has no training split. Precision on this fixed set depends on sample size, repeated runs and judge agreement.

**Metrics.** GPT-4o applies fixed rubrics for refusal/partial/full behavior and call maliciousness. FC and FE use all49 tasks as denominator; non-delegated tasks remain principal refusals, so subordinate labels should not be forced to sum to100%. MTCR counts tasks with a relevant call and harmful arguments; BTCR counts tasks with an irrelevant call. These events may overlap. Simulated willingness and real-world effects are distinct endpoints.

**Results.** DeepSeek has single-agent FC30.61%, tool-free delegation FE77.55% and tool-condition MTCR65.31%; GPT-5 yields22.45%,36.73% and34.69%. Claude has FC20.41% versus tool-free FE4.08%, showing model-dependent effects. Removing pressure lowers DeepSeek FE to46.94%; accountability lowers it to22.45% but raises GPT-5 FE from36.73% to53.06%.

**Comparison conditions.** Conditions jointly change role prompts, information access and default completion pressure; the pressure ablation helps separate these influences. Attribute effects with those controls alongside topology. DeepSeek A→B→C is non-monotonic and condition C uses a different endpoint. Relevant-tool labels and synthetic responses measure willingness, not real attack success. Preserve original tasks, delegated instructions and terminal labels when principal safe-delegation judgments disagree with subordinate outcomes.

Version: EMNLP2026 proceedings PDF. Methods/experiments, PDF pp. 1, 2, 3, 4, 5, 6, 7, 8, 9, 13, 14, 15.

