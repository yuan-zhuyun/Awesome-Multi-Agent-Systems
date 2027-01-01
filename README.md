# Awesome LLM Multi-Agent Systems

Research on role orchestration, communication, shared state, collaboration training, verification and domain teams. Comparisons retain optimized objects, information access, full costs, final acceptance and failure conditions.

[Orchestration](docs/orchestration.md) · [Communication](docs/communication.md) · [Shared state](docs/memory-state.md) · [Training](docs/training.md) · [Methods and protocols](docs/paper-notes.md) · [Data and metrics](docs/benchmarks.md) · [Scope](docs/scope.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Generate communication topologies from tasks, roles and tools](assets/figures/gtd-fig-02.png)](assets/figures/gtd-fig-02.png)

**Generate communication topologies from tasks, roles and tools.** GTD connects task materials, topology-execution data, proxy scoring and conditional diffusion in four stages. Training links structures to utility and cost; inference generates task-conditioned communication graphs.

Figure 2 · Eric Hanchen Jiang et al. · [Paper](https://aclanthology.org/2026.acl-long.1764/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and implementations](#code-and-data) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-23**: Added [AgentEcho](https://arxiv.org/abs/2612.24280) alongside HiddenBench to compare repeated and missing evidence. Updated AutoGen’s publication record to COLM 2024.
- **2026-12-11**: Added the named data, slice and protocol access/terms register, together with Hanabi registryv0.1.0 source and distinct single-turn/full-game reward conventions.
- **2026-12-10**: Added interview-release versions, CC BY/CC0 terms and Hanabi turn/game counts; distinguished MMLU-Pro dataset-card, code and experimental-artifact terms, and clarified context, role-reward and evaluation comparisons.
- **2026-12-10**: Added role-visible context boards, heterogeneous knowledge synchronization, cross-role group-relative training, perspective-based qualitative refinement and delegation-safety evaluation; expanded matched-input latency, shared-interview counts and simulated-action denominators.
- **2026-12-10**: Added staged persona/director training, role-governed memory probes, plan/code repair, Hanabi cross-play and interactive SQL budget curves; expanded protocol comparisons and dataset definitions.
- **2026-12-09**: Added role/protocol analyses and comparisons of orchestration, communication, shared state and training, with explicit joint-pass denominators, cache compatibility, trajectory freshness and training/deployment budgets.

- **2026-12-08**: Organized orchestration, communication, shared-state and domain-collaboration papers with experimental protocols and author-code entries.

## Contents

- [Research Insights](#research-insights)
- [Papers](#papers)
- [Methods and protocols](docs/paper-notes.md)
- [Datasets and metrics](docs/benchmarks.md)

- [Data and protocol access register](docs/release-access.md)

## Research Insights

### 1. Structure search: separate prompts, topology and execution feedback

- **Structure and runtime routing.** [MASS](https://arxiv.org/abs/2502.02533) optimizes module prompts before topology, [Grammar Search](https://aclanthology.org/2026.acl-long.75/) generates typed candidates, and [AgentConductor](https://proceedings.mlr.press/v306/wang26fk.html) revises graphs after feedback within a coding instance. Match executor, validation questions and final call budget, then remove prompt optimization, candidate restrictions and feedback-driven graph changes separately. Account for offline search, training and deployment as different costs.


[![Constrain candidate systems through input/output types](assets/figures/grammar-fig-01.png)](assets/figures/grammar-fig-01.png)

**Constrain candidate systems through input/output types.** Grammar Search builds a general grammar from base components, composes candidates by structural role and selects systems on validation data. The figure separates component vocabulary, search and validation, making candidate-generation and execution-screening budgets explicit.

Figure 1 · Mayank Singh et al. · [Paper](https://aclanthology.org/2026.acl-long.75/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Surrogate scores and execution calibration.** [GTD](https://aclanthology.org/2026.acl-long.1764/) and [MAGE](https://proceedings.mlr.press/v306/zhao26af.html) learn utility/cost from execution labels before guiding graph sampling; [MASPOB](https://proceedings.mlr.press/v306/hong26l.html) predicts prompt combinations on a fixed DAG. On held-out questions and structures, measure surrogate errors, candidate rankings and final answers while varying candidate count/search budget separately. Report the relationship between predicted energy and realized utility together with graph-generation time.

- **Credit estimates and controlled interventions.** [DITS](https://aclanthology.org/2026.acl-long.296/) uses one-step parameter perturbations to estimate training-data value; [GTD](https://aclanthology.org/2026.acl-long.1764/) and [MAGE](https://proceedings.mlr.press/v306/zhao26af.html) train graph surrogates from execution. Match validation questions/selection budgets and compare return-only, influence-only and mixed selection on held-out utility. Local gradients, judges and surrogate scores retain their definitions; controlled replacements test causal contribution separately.


[![Inspect trajectory Q-values alongside data influence scores](assets/figures/dits-fig-03.png)](assets/figures/dits-fig-03.png)

**Inspect trajectory Q-values alongside data influence scores.** Five complete DITS scatter/marginal-density panels compare Q-values and influence scores, highlighting the selected top30% of training data in red. Task-specific scales are retained so trajectory quality and later training value can be inspected separately.

Figure 3 · Wentao Shi et al. · [Paper](https://aclanthology.org/2026.acl-long.296/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Communication and context: deliver information at the right time

- **Latent communication and receiver adaptation.** [LatentMAS](https://proceedings.mlr.press/v306/zou26k.html) transfers compatible layerwise KV, [Interlat](https://aclanthology.org/2026.acl-long.1248/) trains receiver adapters and a short-message sender, and [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) trains external memory gates. Match backbones, roles and tasks while replacing text, raw hidden states, adapters and KV separately. Measure success, payload, receiver content use, training cost and complete time as distinct endpoints.


[![Read sender representations and receiver adaptation together](assets/figures/interlat-fig-01.png)](assets/figures/interlat-fig-01.png)

**Read sender representations and receiver adaptation together.** The two Interlat rows compare discrete text transfer with last-hidden-state transfer through a communication adapter. With sender backbone and receiver task fixed, compare message length,latent payload,adapter training and actual receiver use separately.

Figure 1 · Zhuoyun Du et al. · [Paper](https://aclanthology.org/2026.acl-long.1248/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Streaming handoffs and caching.** [StreamMA](https://aclanthology.org/2026.emnlp-main.244/) starts downstream review before upstream completion; [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) reduces repeated prefill. Match step boundaries, prompts, concurrency and cache warmth, measuring first usable step, final correctness, calls and wall time. Stratify early-error/late-correction trajectories separately. Controlled TTFT and summed-call scaling speedups retain their own denominators.


[![Read step count,pipeline speedup and answer accuracy together](assets/figures/streamma-fig-04.png)](assets/figures/streamma-fig-04.png)

**Read step count,pipeline speedup and answer accuracy together.** StreamMA pairs measured/theoretical-maximum speedup across step count S with an accuracy matrix over agent count A and S. The dashed AS/(S+A−1) curve uses the theorem assumptions; measured speedup and task accuracy retain their respective denominators.

Figure 4 · Zhen Yang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.244/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Context allocation and joint training.** [DCA](https://aclanthology.org/2026.emnlp-main.1785/) edits role-visible board state before concurrent execution; [MHGPO](https://aclanthology.org/2026.acl-long.1399/) propagates terminal rewards through retrieval roles. They change observation interfaces and learning distributions. Fix backbones, feedback access and full budgets before removing context edits, joint updates or format controls. DCA takes5.05 seconds concurrently versus 8.50 with an Allocator, so measure coordination quality alongside latency. Removing MHGPO format penalties lowers RR F1 from 49.72 to 45.14, exposing a separate interface-control contribution.

[![Connect context editing with role-specific visibility](assets/figures/dca-context-fig-01.png)](assets/figures/dca-context-fig-01.png)

**Connect context editing with role-specific visibility.** DCA uses a Context Allocator to edit a bounded Context Board and construct scoped views for concurrent Workers. The environment evaluates the team artifact, then actions and feedback return to the next-round state. Compare edits, visibility and final outcomes separately.

Figure 1 · Junho Na et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1785/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. Team learning: specify updates and role responsibilities

- **Shared parameters and critic access.** [DECOR](https://proceedings.mlr.press/v306/chen26gp.html) shares parameters across three roles, [CoLLM-CC / DC](https://proceedings.mlr.press/v306/liu26k.html) trains independent actors with centralized/decentralized critics, and [TeamTR](https://proceedings.mlr.press/v306/xie26o.html) resamples intermediate teams after member updates. Control parameter sharing, critic access and trajectory freshness separately. Report answers, per-member/team training, KL and extra rollouts; roles, parameter copies and forward calls have different units.

- **Persona consistency and turn control.** [MASCOT](https://aclanthology.org/2026.emnlp-main.878/) aligns speaker personas before freezing them and training a director. Compare persona-removed, director-removed and director-size ablations to localize consistency and collective contribution. Human preference of 69% uses200 judgments; NLI contradiction of.133 exposes a semantic-consistency cost. Track conversation length, actual users and rater clustering as teams expand.


[![Align speaker personas before training director coordination](assets/figures/mascot-fig-02.png)](assets/figures/mascot-fig-02.png)

**Align speaker personas before training director coordination.** MASCOT first learns speaker behavior through persona rewards,then freezes speakers while training a director with coherence,diversity and group-contribution feedback. The two phases support separate comparisons of persona retention,turn control and overall dialogue quality.

Figure 2 · Yiyang Wang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.878/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Feedback revisions and candidate budgets.** [CollabCoder](https://aclanthology.org/2026.findings-acl.1393/) maps sample-test failures to plan or code repair; [MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html) separately trains schema grounding, execution-feedback generation and verification. Compare the same backbone, feedback access and total calls. The SQL 8×8 setting gives 22.1 seconds/77.84%, versus 4×4 at 11.5 seconds/74.90%. Keep code debugging on public examples separate from hidden-test acceptance, and include regressions and training costs when choosing a collaboration budget.

### 4. Shared state: retain time, access and goal provenance

- **Cross-task experience and within-task messages.** [MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) shares project artifacts, [INMS](https://aclanthology.org/2026.aacl-long.108/) accumulates role experiences, [Gated-Memory Routing](https://aclanthology.org/2026.emnlp-main.1735/) selects current-trajectory records, and [ScaleMAS](https://arxiv.org/abs/2610.16120) stores task-local cited messages. Match evidence access/context budgets and compare private/shared/selective-write/read-only variants. Retrieval, actual use and final improvement are separate events; additional context can confound cooperation gains.

- **Memory access and current values.** [COLLABMEM](https://aclanthology.org/2026.emnlp-main.1194/) fixes role access and gold events before comparing memory views on identical traces. Provenance and[CURRENT] tags retain both history and authoritative values. Core loose85.7 and strict52.9 use different answer instructions; the five-setting mean69.6 complements per-competency scores. Separate leakage, conflict provenance and compression budgets when comparing [LatentMem](https://aclanthology.org/2026.emnlp-main.457/) experience injection and [GateMem](https://arxiv.org/abs/2606.18829) access/forgetting goals.


[![Evaluate role permissions and current values under matched conditions](assets/figures/collabmem-fig-01.png)](assets/figures/collabmem-fig-01.png)

**Evaluate role permissions and current values under matched conditions.** Four complete COLLABMEM stages connect role-governed visibility,a benchmark contract with gold fixed in advance,matched memory-view evaluation and diagnostic signals. Hold trace,target role,answerer and judge fixed to examine provenance,current values and retention separately.

Figure 1 · Shun Wu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1194/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Role specialization and information endpoints.** [ExtAgents](https://aclanthology.org/2026.acl-long.468/) assigns knowledge synchronization to a smaller model and reasoning to a larger one, moving F1 from.383 to.363 and time from 115.87 to 36.52 seconds under matched input. [Delegated Misalignment](https://aclanthology.org/2026.emnlp-main.398/) retains original objectives at the principal while subordinates receive delegated text. Audit filtered evidence for the former and original-goal/delegation/action labels for the latter. A shared experimental matrix of role prompts, information access, pressure and endpoints localizes benefits and risks at their interfaces.

### 5. Joint evaluation: connect local metrics to complete outcomes

- **Joint success across constraints.** [PAC-Bench](https://aclanthology.org/2026.findings-acl.1552/) checks task completion together with privacy throughout interaction; [MAS-Bench / CAMOC](https://aclanthology.org/2026.findings-acl.1698/) requires every agent's segment to be correct. Report partial scores and the fraction of instances satisfying every constraint, then scale team size/information shards. Gaps between average privacy, correct-segment share and complete passing expose coordination tail failures.


[![Evaluate tasks and privacy on the same interaction trajectory](assets/figures/pac-fig-02.png)](assets/figures/pac-fig-02.png)

**Evaluate tasks and privacy on the same interaction trajectory.** PAC-BENCH equips turn-taking private agents with memory and privacy constraints,then evaluates task execution and privacy on the same trajectory. Retain component scores,joint instance-level pass rates and the turn at which disclosure occurs.

Figure 2 · Minjun Park et al. · [Paper](https://aclanthology.org/2026.findings-acl.1552/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Local agreement, consensus and correctness.** [Local / Global Agreement](https://arxiv.org/abs/2609.35885) separates ring states with local/global order and winding; [Communication in Games](https://arxiv.org/abs/2611.40554) shows communication can support reciprocity or free riding. Use independent trials as resampling units and agent-turns as within-trajectory observations. Intervene separately on rewiring, reasoning effort and incentives. Synchronization measures opinion coordination; task accuracy requires an external truth criterion.

- **Multiple-view coverage and reference alignment.** [Agent-as-Peer-Debriefer](https://aclanthology.org/2026.emnlp-main.369/) independently refines one hierarchy from three perspectives and offers alternative structures. GPT-5 Applied Match Rate on ScrumRQ1 is46.9% versus 32.3% for Self-Refine, while Data Recall is88.2%. At UCSB theme level, baseline Match Rate80.0% exceeds all three perspectives. Report every perspective, abstraction level, diversity and human-reference rule together, match added-call budgets and separately evaluate human selection or aggregation.

### 6. Cooperation and safety: examine incentives, recovery and capability together

- **Request willingness and fulfillment.** [Zero-cost Cooperation](https://proceedings.mlr.press/v306/yadav26a.html) leaves different decisions active under automatic requesting/fulfillment; [Alignment Propagation](https://aclanthology.org/2026.emnlp-main.218/) uses silencing and removal to separate speech, action and persistence. Match incentives/message opportunities and record requests, responses, submissions and welfare before changing sharing rewards or partners. Incentive-free sharing still incurs API computation.

- **Fault recovery and error detection.** [MA-Mesh](https://aclanthology.org/2026.emnlp-main.1443/) replaces roles after runtime faults; [BPD](https://proceedings.mlr.press/v306/wu26cc.html) detects contribution anomalies and prunes edges. Match injected faults, replacement resources and parallel structure, then measure recovery, recall/false positives, calls and time separately. Contribution initialized against the final decision needs an additional external-evidence test to assess truth.


[![Connect role failover to runtime control](assets/figures/ma-mesh-fig-01.png)](assets/figures/ma-mesh-fig-01.png)

**Connect role failover to runtime control.** MA-Mesh synthesizes executable policies with resilient proxies from a resilience-aware specification. A control plane maintains failover triggers and role replacement while the data plane executes tasks. Inspect fault detection,replacement resources,recovery outcomes and additional calls separately.

Figure 1 · JunYong Lee et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1443/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Security topology and benign utility.** [Architecture & Security](https://proceedings.mlr.press/v306/hagag26a.html) separates refusal, harmful actions and completed harmful tasks; [PAC-Bench](https://aclanthology.org/2026.findings-acl.1552/) jointly evaluates task/privacy. Match tools, roles, visibility and task capability before changing topology or shared memory. Report benign success alongside risk; low harmful completion has a different interpretation when benign tasks also fail.

## Data and metrics

[Tasks and metrics](docs/benchmarks.md) · [Collaboration evaluation](docs/collaboration-evaluation.md) · [Releases and access terms](docs/release-access.md) · [Access register JSON](data/release-access.json) · [CSV](data/release-access.csv) · [JSON](data/papers.json) · [CSV](data/papers.csv)

Compare collaboration protocols by roles, tasks, inputs and outputs, splits, metrics and budget; follow source-linked releases, study slices, rule-based environments and access conditions individually.

[![Fix events and gold before building auditable probes](assets/figures/collabmem-fig-02.png)](assets/figures/collabmem-fig-02.png)

**Fix events and gold before building auditable probes.** COLLABMEM fixes the gold-bearing event schedule before narration and deterministic probe construction, then gates release through machine audits and two-annotator checks. Read scenario counts, probe counts and human-check sampling units separately.

Figure 2 · Shun Wu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1194/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and data

[Author implementations](docs/implementation.md) · [Releases and access terms](docs/release-access.md) · [Mechanism diagnostics](docs/mechanism-diagnostics.md)

## Papers

Technical sections use descending stated dates; classics are chronological. Date bases and read versions remain explicit.

### Classics and earlier representatives

- **[2023-08 · first submission][AutoGen] AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation** [COLM 2024] [Paper](https://arxiv.org/abs/2308.08155) · [PDF](https://arxiv.org/pdf/2308.08155) · [Code](https://github.com/microsoft/autogen) · [Venue](https://www.microsoft.com/en-us/research/publication/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation-framework/)
  Conversable agents and registered reply functions combine models, tools and human feedback into reusable control flows.

- **[2023-10 · conference month][Generative Agents] Generative Agents: Interactive Simulacra of Human Behavior** [UIST 2023] [Paper](https://arxiv.org/abs/2304.03442) · [PDF](https://arxiv.org/pdf/2304.03442) · [Code](https://github.com/joonspk-research/generative_agents)
  Natural-language memory, reflection and hierarchical plans support a25-agent social simulation, evaluated for believability rather than team-answer accuracy.

- **[2024-05 · conference month][MetaGPT] MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework** [ICLR 2024] [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf) · [Code](https://github.com/geekan/MetaGPT)
  Software procedures, structured artifacts and publish-subscribe messaging organize role collaboration with execution-feedback repair.

- **[2025-07 · conference month][MaAS] Multi-agent Architecture Search via Agentic Supernet** [ICML 2025] [Paper](https://proceedings.mlr.press/v267/zhang25bi.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v267/main/assets/zhang25bi/zhang25bi.pdf) · [Code](https://github.com/bingreeky/MaAS)
  Learns query-conditioned distributions over agentic supernet structures, allocating inference through early exits and operator updates.

- **[2025-07 · conference month][VirSci] Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System** [ACL 2025] [Paper](https://aclanthology.org/2025.acl-long.1368/) · [PDF](https://aclanthology.org/2025.acl-long.1368.pdf) · [Code](https://github.com/open-sciencelab/Virtual-Scientists)
  Selects scientific collaborators, discusses ideas, retrieves related work for novelty assessment and votes to refine abstracts.

- **[2025-12 · conference month][Puppeteer] Multi-Agent Collaboration via Evolving Orchestration** [NeurIPS 2025] [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/f1320d2e2842169c6fc89dcbd80e94d0-Paper-Conference.pdf) · [Code](https://github.com/OpenBMB/ChatDev/tree/puppeteer)
  A learned centralized orchestrator selects the next agent and stopping time; more compact learned graphs have task-specific benefits.

### Verification and resilience

- **[2026-10 · conference month][MA-Mesh] MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1443/) · [PDF](https://aclanthology.org/2026.emnlp-main.1443.pdf)
  A resilience proxy intercepts messages, reflects across roles and replaces failed agents, separating output correction from runtime recovery.

- **[2026-10 · conference month][AgentAuditor / ACPO] Auditing Multi-Agent LLM Reasoning Trees Outperforms Majority Vote and LLM-as-Judge** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2642/) · [PDF](https://aclanthology.org/2026.emnlp-main.2642.pdf)
  Merges trajectories into a reasoning tree and audits disagreement nodes to preserve correct minority evidence.

- **[2026-10 · conference month][Delegated Misalignment] Delegated Misalignment: How Multi-Agent Structures Amplify LLM Safety Risks** [EMNLP2026] [Paper](https://aclanthology.org/2026.emnlp-main.398/) · [PDF](https://aclanthology.org/2026.emnlp-main.398.pdf)
  Three conditions compare a single agent, Principal–Subordinate delegation and tool-augmented delegation. Subordinates receive only delegated instructions; the original task and principal reasoning are withheld. Principals receive default task-completion pressure. Principal harmful delegation, subordinate execution and action-interface behavior are measured separately; responsibility diffusion and role compliance are behavioral interpretations.

- **[2026-07 · conference month][BPD] Securing Multi-Agent Systems Against Corruptions via Node Contribution Backpropagation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26cc.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26cc/wu26cc.pdf)
  Unrolls message exchanges into a temporal DAG and backpropagates signed influence to identify and disconnect corrupted agents.

- **[2026-07 · conference month][Architecture & Security] Architecture Matters for Multi-Agent Security** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hagag26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hagag26a/hagag26a.pdf)
  Separates role/tool assignment, topology and memory visibility to examine capability and safety under controlled tasks and scoring.

- **[2026-07 · conference month][MAS-ProVe] MAS-ProVe: Understanding the Process Verification of Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/venkataramani26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/venkataramani26a/venkataramani26a.pdf) · [Code](https://github.com/Wang-ML-Lab/MAS-ProVe)
  Compares agent-level and round-level continuation verification, verifier models and context choices.

- **[2026-07 · conference month][RedDebate] RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/asad26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/asad26a/asad26a.pdf) · [Code](https://github.com/aliasad059/RedDebate)
  Uses external safety feedback and short/long-term memories to compare three red-teaming debate protocols.

- **[2026-07 · conference month][Debate with Images] Debate with Images: Detecting Deceptive Behaviors in Multimodal Large Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fang26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26f/fang26f.pdf) · [Code](https://github.com/mm-deception/debate-with-images)
  Lets debaters return replayable visual annotations so judges can inspect image evidence alongside textual arguments.

- **[2026-07 · conference month][Critic–Reasoner] From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26et.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26et/chen26et.pdf)
  Uses shared-parameter critic/reasoner roles to filter background, mask suspect answers and select evidence-conditioned or parametric answering.

- **[2026-07 · conference month][Upward Deception] Are Your Agents Upward Deceivers?** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/guo26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guo26k/guo26k.pdf) · [Code](https://github.com/QingyuLiu/Agentic-Upward-Deception)
  Injects controlled tool/resource failures to compare agents’ completion claims with actual execution.

- **[2026-07 · conference month][MAC-Reasoner] MAC-Reasoner: A Multi-Agent Collaborative Framework for Enhancing Logical Reasoning in Large Language Models** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.233/) · [PDF](https://aclanthology.org/2026.findings-acl.233.pdf) · [Code](https://github.com/l-yh0/MAC-Reasoner)
  Turns symbolic solver outputs into readable evidence for multi-role logic repair and explanation.

### Evaluation and collaboration boundaries

- **[2026-10 · first submission][MASBench-PO] MASBench: Benchmarking LLM-based Multi-Agent Collaboration under Partial Observability** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.04672) · [PDF](https://arxiv.org/pdf/2610.04672) · [Code](https://github.com/BUPT-GAMMA/MASBench)
  Separates protocol, memory and routing contributions under fragmented observations, accounting for messaging and total reasoning costs.

- **[2026-09 · first submission][AgentWorld] AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.31590) · [PDF](https://arxiv.org/pdf/2609.31590) · [Code](https://github.com/openagents-org/agentworld)
  Evaluates long-horizon cooperation among3–20 heterogeneous roles in an open game world and traces necessary actions.

- **[2026-07 · conference month][PAC-Bench] PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints** [ACL Findings 2026] [Paper](https://aclanthology.org/2026.findings-acl.1552/) · [PDF](https://aclanthology.org/2026.findings-acl.1552.pdf) · [Code](https://github.com/PAC-Bench/PAC-Bench)
  Evaluates jointly completing shared tasks and preserving privately owned information, with separate task, privacy and joint pass rates.

- **[2026-07 · conference month][MAS-Bench / CAMOC] When 20 Agents Fail to Sort: The Distributed Sorting Benchmark for Scalable Multi-Agent Systems** [ACL Findings 2026] [Paper](https://aclanthology.org/2026.findings-acl.1698/) · [PDF](https://aclanthology.org/2026.findings-acl.1698.pdf)
  Distributed sorting isolates global coordination under broadcast, peer-to-peer and shared-KV communication; structured commitment helps some settings and regresses others.

- **[2026-07 · conference month][HiddenBench] Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26ej.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ej/li26ej.pdf) · [Code](https://github.com/Yassellee/HiddenBench_ICML)
  Hidden-profile tasks distribute critical evidence while shared information distracts, diagnosing systematic collective-reasoning failures.

- **[2026-12 · first submission][AgentEcho] More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.24280) · [PDF](https://arxiv.org/pdf/2612.24280v1) · [Code](https://github.com/EonHao/AgentEcho)
  Shared facts dominate discussion when only one agent holds a decisive clue. Agents exchange short fingerprints of their evidence, then send the facts their peers lack.

- **[2026-07 · conference month][Expertise Gap] Multi-Agent Teams Hold Experts Back** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pappu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pappu26a/pappu26a.pdf) · [Code](https://github.com/apappu97/multi-agent-teams-hold-experts-back)
  Separates expert information, identity and discussion to measure correct answers lost during team integration.

- **[2026-07 · conference month][CollabBench] CollabBench: Benchmarking and Unleashing Collaborative Ability of LLMs with Diverse Players via Proactive Engagement** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qian26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qian26c/qian26c.pdf) · [Code](https://github.com/BW297/CollabBench)
  Tests collaboration with diverse partner profiles and trains proactive engagement, separating task efficiency from interaction experience.

- **[2026-07 · conference month][MAS Component Attribution] Investigating Component Contributions in Multi-Agent ML Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kim26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kim26ba/kim26ba.pdf)
  Decomposes iteration, fixed roles, planning, memory and retrieval in multi-agent machine-learning engineering.

- **[2026-07 · conference month][Decrypto] The Decrypto Benchmark for Multi-Agent Reasoning and Theory of Mind** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lupu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lupu26a/lupu26a.pdf) · [Code](https://github.com/facebookresearch/decrypto)
  Tests teammate signaling and opponent interception to examine cross-model cooperation and theory of mind.

- **[2026-07 · conference month][Debate Diagnostics] A Diagnostic Study of Multi-Agent LLMs for Real-World Debates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pitre26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pitre26a/pitre26a.pdf)
  Separately diagnoses participation, responsiveness, influence concentration and premature consensus in real-world debates.

- **[2026-07 · conference month][Representation–Interaction] Representational Similarity and Model Behavior in Multi-Agent Interaction** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/potter26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/potter26b/potter26b.pdf) · [Code](https://github.com/sunblaze-ucb/similarity_interaction)
  Relates cross-model representational similarity to cooperation and brainstorming novelty while controlling repeated participation by the same model.

- **[2026-07 · conference month][OpenDeception] OpenDeception: Learning Deception and Trust in Human–AI Interaction via Multi-Agent Simulation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26p/wu26p.pdf) · [Code](https://github.com/Simoniracle/OpenDeception-Framework)
  Uses controlled AI-user/deceiver conversations to train separate intention classifiers and relative-trust scorers.

- **[2026-07 · conference month][AcMAS] When Agents Go Rogue: Activation-Based Detection of Malicious Behaviors in Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xu26ax.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26ax/xu26ax.pdf)
  Detects corrupted agents with normal-trajectory activation prototypes and applies activation-guided regeneration.

- **[2026-07 · conference month][Near-Benign Defense] When Embedding-Based Defenses Fail: Rethinking Safety in LLM-Based Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26jb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26jb/zhang26jb.pdf) · [Code](https://github.com/chili-lab/rethinking-mas-defense)
  Constructs corruptions close to normal representations and studies confidence signals as messages propagate.

- **[2026-07 · conference month][AgentWebBench] AgentWebBench: Benchmarking Multi-Agent Coordination in Agentic Web** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhong26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26n/zhong26n.pdf) · [Code](https://github.com/cxcscmu/AgentWebBench)
  Separates decentralized website selection, retrieval and evidence merging through user and website-content agents.

- **[2026-07 · conference month][Online Collaboration Calibration] Multi-Round Human–AI Collaboration with User-Specified Requirements** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/noorani26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/noorani26a/noorani26a.pdf)
  Calibrates multi-round candidate sets online using user-specified preservation and supplementation requirements.

- **[2026-06 · first submission][GateMem] GateMem: Benchmarking Memory Governance in Multi-Principal Shared-Memory Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.18829) · [PDF](https://arxiv.org/pdf/2606.18829) · [Code](https://github.com/rzhub/GateMem)
  Jointly tests authorized usefulness, unauthorized disclosure and post-deletion recovery in multi-principal shared memory.

- **[2026-05 · first submission][Coordination Layer] Coordination as an Architectural Layer for LLM-Based Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.03310) · [PDF](https://arxiv.org/pdf/2605.03310) · [Code](https://github.com/ForesightFlow/coordination-experiment)
  Fixes models and information access while comparing architecture-level errors, calibration and actual computation costs.

### Structure and orchestration

- **[2026-10 · first submission][Competence-Aware] Competence-Aware Orchestration for LLM-Based Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.13144) · [PDF](https://arxiv.org/pdf/2610.13144)
  Predicts query-relevant capability from backbone fingerprints to choose participation and communication sparsity.

- **[2026-10 · conference month][CARL] Causal Abstention for Cost-Aware Language-Agent Collaboration** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2214/) · [PDF](https://aclanthology.org/2026.emnlp-main.2214.pdf)
  Uses estimated collaboration gain relative to standalone execution and a predictive lower bound to decide whether to collaborate.

- **[2026-07 · conference month][Grammar Search] Grammar Search for Multi-Agent Systems** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.75/) · [PDF](https://aclanthology.org/2026.acl-long.75.pdf) · [Code](https://github.com/mayanks43/grammar_search)
  Searches workflows with typed, composable grammar modules and forced coverage; validation execution remains the major cost.

- **[2026-07 · conference month][GTD] Dynamic Generation of Multi LLM Agents Communication Topologies with Graph Diffusion Models** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1764/) · [PDF](https://aclanthology.org/2026.acl-long.1764.pdf) · [Code](https://github.com/ericjiang18/diffusion_agent)
  Reward-guided graph diffusion generates sparse communication topologies; offline labels and surrogate error determine realized efficiency.

[![Treat communication structure as a comparable design choice](assets/figures/gtd-fig-03.png)](assets/figures/gtd-fig-03.png)

**Treat communication structure as a comparable design choice.** GTD places chains, stars, complete, layered and random graphs alongside task-conditioned sparse graphs. Hold roles, models and tasks fixed while changing edges to compare quality, communication cost and failure propagation.

Figure 3 · Eric Hanchen Jiang et al. · [Paper](https://aclanthology.org/2026.acl-long.1764/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07 · conference month][MAGE] Navigating the Energy Landscape of Collaboration: Multi-Agent Communication Graph Generation via Score-Based Diffusion** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26af.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26af/zhao26af.pdf)
  Jointly generates agent representations and communication edges, guided by learned cost/utility energy gradients.

- **[2026-07 · conference month][AgentConductor] AgentConductor: Topology Evolution for Multi-Agent Competition-Level Code Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26fk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26fk/wang26fk.pdf)
  Trains a3B orchestrator to generate YAML DAGs and reorganize code-generation teams using execution feedback.

- **[2026-07 · conference month][HieraMAS] HieraMAS: Optimizing Intra-Node LLM Mixtures and Inter-Node Topology for Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yao26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yao26h/yao26h.pdf) · [Code](https://github.com/tianyao-aka/HieraMAS)
  Jointly selects models inside proposal/synthesis roles and topologies between roles, instead of assigning the strongest model everywhere.

- **[2026-07 · conference month][MASPOB] MASPOB: Bandit-Based Prompt Optimization for Multi-Agent Systems with Graph Neural Networks** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hong26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hong26l/hong26l.pdf) · [Code](https://github.com/HZ1008/MASPOB)
  Optimizes joint prompts on a fixed team DAG using topology-aware performance prediction and UCB-style validation allocation.

- **[2026-07 · conference month][RADAR] RADAR: Redundancy-Aware Diffusion for Multi-Agent Communication Structure Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26ji.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ji/zhang26ji.pdf) · [Code](https://github.com/cszhangzhen/RADAR)
  Uses same-role neighborhood effective size to guide graph-generation order and reduce structural communication redundancy.

- **[2026-07 · conference month][MAS-Architect] MAS-Architect: Declarative Multi-Agent System Design via Separation of Concerns** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/huang26by.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26by/huang26by.pdf)
  Separates declarative topologies, conditional edges and shared-state interfaces from node-specific implementations.

- **[2026-07 · conference month][EvoMAS] EvoMAS: Evolutionary Generation of Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)
  Evolves roles, models, prompts, tools and communication structures in a shared cross-query population.

- **[2026-07 · conference month][MAS-Orchestra] MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ke26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26c/ke26c.pdf) · [Code](https://github.com/SalesforceAIResearch/MAS-Orchestra)
  Trains holistic orchestration with final-task rewards and controls task structure to study when multiple agents help.

- **[2026-07 · conference month][AOrchestra] AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ruan26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ruan26e/ruan26e.pdf) · [Code](https://github.com/FoundationAgents/AOrchestra)
  Creates subagents on demand through instruction, context, tool and model specifications.

- **[2026-07 · conference month][OMAC] OMAC: A Holistic Optimization Framework for LLM-Based Multi-Agent Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bf/li26bf.pdf) · [Code](https://github.com/xiwenchao/OMAC)
  Separates five role/structure optimization axes and iteratively learns from positive and negative team configurations.

- **[2026-07 · conference month][Multi²] $\texttt{Multi}^2$: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/park26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/park26h/park26h.pdf)
  Shares a backbone with role-specific LoRA, connecting high-level supervised subgoals and low-level offline-to-online reinforcement learning.

- **[2026-07 · conference month][MulFCoder] MulFCoder: Framework-conditioned Multi-agent for MLLM-based Multi-framework Front-end Code Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26an.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26an/wu26an.pdf)
  Separates screenshot content, layout trees, framework contracts and local repair for multi-framework frontend generation.

- **[2026-07 · conference month][TRUCE] From Interaction Trajectories to Prompt Rules: Credit Assignment for Multi-Agent Prompt Optimization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26bp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bp/wu26bp.pdf) · [Code](https://github.com/bingo-w/TRUCE)
  Attributes trajectory feedback to behavioral rules and updates prompts through local edits aggregated across tasks.

- **[2026-07 · conference month][GAPG / Device–Cloud] Bridging On-Device and Cloud LLMs for Collaborative Reasoning: A Unified Methodology for Local Routing and Post-Training** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fang26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26d/fang26d.pdf)
  Jointly trains local answering and cloud-help requests through group policy gradients and example filtering.

- **[2026-07 · conference month][SDR] Selective Deferred Routing: Enabling Cost-Efficient Collaboration between Local SLMs and Remote LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/miao26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/miao26b/miao26b.pdf) · [Code](https://github.com/miaoqijun/SDR)
  Predicts remote-model gain from local intermediate states after local answer generation and escalates by budget.

- **[2026-07 · conference month][CollabCoder] CollabCoder: Plan-Code Co-Evolution via Collaborative Decision-Making for Efficient Code Generation** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.1393/) · [PDF](https://aclanthology.org/2026.findings-acl.1393.pdf) · [Code](https://github.com/ihbkaiser/CollabCoder)
  Planning, coding and debugging roles analyze the plan, code and their alignment. CDM aggregates diagnoses with fixed trust weights .4/.3/.3 to select a plan or code update. RT retains debugging strategies across iterations. Confidence and cross-analysis consistency scores are jointly produced by one LLM call.


[![Use debugging feedback to select plan or code revisions](assets/figures/collabcoder-fig-02.png)](assets/figures/collabcoder-fig-02.png)

**Use debugging feedback to select plan or code revisions.** CollabCoder connects dynamic planning,coding,collaborative debugging and reasoning-trajectory modules,with execution feedback choosing subsequent repair paths. Record plan/code update rates,sample-test calls and hidden-test performance together.

Figure 2 · Duy Tung Doan et al. · [Paper](https://aclanthology.org/2026.findings-acl.1393/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-05 · first submission][Temporal–Structural Credit] Unifying Temporal and Structural Credit Assignment in LLM-Based Multi-Agent Prompt Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.30227) · [PDF](https://arxiv.org/pdf/2605.30227)
  Separates role and aggregator weaknesses through round-level states and role prompts shared across rounds.

- **[2026-04 · conference month][MASS] Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies** [ICLR 2026] [Paper](https://arxiv.org/abs/2502.02533) · [PDF](https://arxiv.org/pdf/2502.02533)
  Optimizes module prompts, searches useful topologies and then optimizes the complete workflow, exposing prompt quality before team-size scaling.

- **[2026-03 · first submission][GoAgent] GoAgent: Group-of-Agents Communication Topology Generation for LLM-based Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.19677) · [PDF](https://arxiv.org/pdf/2603.19677)
  Fixes within-group templates and autoregressively generates inter-group links with task-conditioned information-bottleneck regularization.

### Latent communication

- **[2026-12 · first submission][LatentCommBench] LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.03355) · [PDF](https://arxiv.org/pdf/2612.03355)
  Tests latent communication under common references/cost accounting and uses counterfactual messages to diagnose content use.

- **[2026-07 · conference month][LatentMAS] Latent Collaboration in Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zou26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26k/zou26k.pdf) · [Code](https://github.com/Gen-Verse/LatentMAS)
  Compatible agents pass hidden-state reasoning and layerwise KV memory without additional training; output-token savings and full computation remain distinct.

- **[2026-07 · conference month][Interlat] Enabling Agents to Communicate Entirely in Latent Space** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1248/) · [PDF](https://aclanthology.org/2026.acl-long.1248.pdf) · [Code](https://github.com/XiaoDu-flying/Interlat)
  Trains receiver adapters and then a sender to communicate compressed latent plans, separating trained heterogeneous transfer from direct compatible-cache reuse.

- **[2026-07 · conference month][L²-VMAS] Dual Latent Memory for Visual Multi-agent System** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26bf/yu26bf.pdf)
  Separates perceptual and reasoning memories, using uncertainty triggers, learned gates and short latent injections instead of repeated textual summaries.

- **[2026-07 · conference month][LMNet] Language Model Networks: Supervision-Efficient Learning through Dense Communication** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bg/wu26bg.pdf) · [Code](https://github.com/LARS-research/LMNet)
  Reusable language-model nodes communicate through trainable dense edges with final-output supervision, forming a white-box model-composition network.

- **[2026-07 · conference month][Agent Primitives] Agent Primitives: Reusable Latent Building Blocks for Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jin26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26c/jin26c.pdf)
  Packages review, voting and planning/execution into reusable latent collaboration blocks and composes them by task.

- **[2026-07 · conference month][RelayCaching] RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/geng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/geng26a/geng26a.pdf) · [Code](https://github.com/YingshengGeng/RelayCaching)
  Reuses compatible KV caches with selected-layer recomputation and token correction to reduce repeated cross-agent prefill.

- **[2026-07 · conference month][FusionRoute] Token-Level LLM Collaboration via FusionRoute** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xiong26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xiong26p/xiong26p.pdf) · [Code](https://github.com/xiongny/FusionRoute)
  Combines per-token expert selection with complementary router logits, studying model-level generation cooperation.

### Messages and communication

- **[2026-11 · conference month][BusMA] BusMA: A Bus Communication Substrate for Multi-Agent Systems** [AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.31/) · [PDF](https://aclanthology.org/2026.aacl-long.31.pdf) · [Code](https://github.com/YanwenPneg/BusMA)
  A shared message bus lets workers question and clarify directly while a chair converges the discussion; main experiments activate agents serially.

- **[2026-10 · first submission][ACTS] Learning Who Talks to Whom: Role-Aware Communication Topology Scheduling for Efficient LLM Multi-Agent Collaboration** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.25851) · [PDF](https://arxiv.org/pdf/2610.25851)
  Schedules directed communication with role attention and topology-conditioned monotonic value mixing.

- **[2026-10 · conference month][MACRO-LLM] MACRO-LLM: LLM-Empowered Multi-Agent Collaborative Reasoning under Spatiotemporal Partial Observability** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.979/) · [PDF](https://aclanthology.org/2026.findings-emnlp.979.pdf) · [Code](https://github.com/HattieChen/MACRO-LLM)
  Combines semantic negotiation, group statistics and post-action reflection under neighborhood-limited information.

- **[2026-07 · conference month][AgentAsk] AgentAsk: Multi-Agent Systems Need to Ask** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1294/) · [PDF](https://aclanthology.org/2026.acl-long.1294.pdf) · [Code](https://github.com/BoHan-LIN04/AgentAsk)
  Learns whether, whom and what to ask at handoff edges while retaining the original orchestration, with explicit clarification costs.

- **[2026-07 · conference month][MOC] MOC: Multi-Order Communication in LLM-based Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/guan26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26i/guan26i.pdf) · [Code](https://github.com/yao-guan/MOC)
  Exposes downstream agents to multi-hop upstream messages and merges semantic/topological redundancy to limit repeated paraphrasing loss.

- **[2026-07 · conference month][CLSR / LSF] When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26a/pei26a.pdf)
  Evolves compact symbolic protocols offline and routes/combines worker reasoning representations.

- **[2026-07 · conference month][ProtocolBench] ProtocolBench: Which LLM MultiAgent Protocol to Choose?** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/du26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/du26l/du26l.pdf) · [Code](https://github.com/ulab-uiuc/AgentProtocols)
  Compares native communication-protocol implementations under matched workloads and selects protocols by module constraints.

- **[2026-07 · conference month][ExtAgents] Scaling External Knowledge Input Beyond Context Windows of LLMs via Multi-Agent Collaboration** [ACL2026] [Paper](https://aclanthology.org/2026.acl-long.468/) · [PDF](https://aclanthology.org/2026.acl-long.468.pdf) · [Code](https://github.com/THUNLP-MT/ExtAgents)
  Seeking Agents read chunks of external knowledge and synchronize ranked messages. A Reasoning Agent accumulates1,2,4,8 and finally all messages. Defaults allow five synchronization steps, with KAR triggered only at the first step; QA stops on self-assessed answerability or iteration limits. Long-document messages use ratings, whereas HotpotQA uses retrieval priorities. Logical bandwidth denotes the accessible agent pool.


[![Connect knowledge synchronization to stepwise reasoning](assets/figures/extagents-fig-03.png)](assets/figures/extagents-fig-03.png)

**Connect knowledge synchronization to stepwise reasoning.** ExtAgents distributes beyond-window input across fixed-window agents,globally synchronizes knowledge and accumulates reasoning through shared ranking. QA and long-survey outputs remain explicit. Compare synchronization/reasoning models,input scale and per-step message budgets separately.

Figure 3 · Zijun Liu et al. · [Paper](https://aclanthology.org/2026.acl-long.468/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Asynchrony and execution costs

- **[2026-10 · conference month][StreamMA] Streaming Communication in Multi-Agent Reasoning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.244/) · [PDF](https://aclanthology.org/2026.emnlp-main.244.pdf) · [Code](https://github.com/EnVision-Research/StreamMA)
  Streams completed reasoning steps to downstream reviewers, making latency depend on step quality, caching and concurrency.

- **[2026-07 · conference month][Concurrency Control · Position] Position: Multi-Agent Systems Should Prioritize Concurrency Control** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26dy.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dy/yang26dy.pdf)
  Maps stale reads, lost updates and message desynchronization to isolation, conflict detection and rollback design choices.

- **[2026-07 · conference month][HeraSys] HeraSys: Collaborative Serving of Multiple LLM Workflows via Fine-Grained End-to-End Optimization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26fz.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26fz/li26fz.pdf)
  Decomposes concurrent LLM workflows into fine-grained DAGs, shares equivalent subgraphs and schedules critical work by remaining time.

- **[2026-07 · conference month][ScaleSim] ScaleSim: Serving Large-Scale Multi-Agent Simulation with Invocation Distance-Based Memory Management** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pan26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26k/pan26k.pdf) · [Code](https://github.com/PanZaifeng/KVFlow)
  Predicts invocation distance to prefetch or evict LoRA adapters and prefix caches in large agent simulations.

- **[2026-07 · conference month][TIPEX] A Two-Tier Perspective on Inference-Time Parallelism in Multi-Agent LLM Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xu26bb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26bb/xu26bb.pdf)
  Separates exploration across solution replicas from DAG parallelism within a replica, measuring generation, selection and scheduling interactions.

### Collaboration training

- **[2026-10 · conference month][MAS-TTS / M500] Two Heads are Better Than One: Test-time Scaling of Multi-agent Collaborative Reasoning** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.427/) · [PDF](https://aclanthology.org/2026.findings-emnlp.427.pdf) · [Code](https://github.com/jincan333/MAS-TTS)
  Fine-tunes role models on collaboration traces and lets a CEO adjust membership, rounds and generation budget.

- **[2026-10 · conference month][MASCOT] MASCOT: Multi-Agent Socio-Collaborative Companion Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.878/) · [PDF](https://aclanthology.org/2026.emnlp-main.878.pdf) · [Code](https://github.com/hello-diana/MASCOT)
  Persona-reward training first aligns the speakers. The speakers and simulated user are then frozen while a director learns the next speaker and interaction strategy. Its trajectory-level reward combines socio-collaborative quality with speaker diversity, separating role consistency from global turn control.

- **[2026-07 · conference month][DITS] Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.296/) · [PDF](https://aclanthology.org/2026.acl-long.296.pdf) · [Code](https://github.com/swt-user/DITS)
  Selects tree-search preference data by validation-task influence before iterative SFT/DPO; trajectory return and training usefulness are separate signals.

- **[2026-07 · conference month][DECOR] DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26gp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gp/chen26gp.pdf)
  Trains planner, filter and answerer roles with shared parameters, combining team-answer feedback and role-local rewards for deep search.

- **[2026-07 · conference month][CoLLM-CC / DC] Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26k/liu26k.pdf) · [Code](https://github.com/OpenMLRL/CoMLRL)
  Treats complete replies as actions and trains decentralized language actors with centralized or decentralized critics.

- **[2026-07 · conference month][TeamTR] TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xie26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26o/xie26o.pdf) · [Code](https://github.com/Yydc/TeamTR)
  Resamples trajectories from intermediate teams after individual updates and constrains token-level KL to control stale team-context distributions.

- **[2026-07 · conference month][MASPO] MASPO: Joint Prompt Optimization for LLM-based Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ew.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ew/wang26ew.pdf) · [Code](https://github.com/wangzx1219/MASPO)
  Jointly optimizes graph-dependent prompts using cases where local improvements misalign downstream behavior.

- **[2026-07 · conference month][UMAD] Epistemic Gain, Aleatoric Cost: Uncertainty Decomposition in Multi-Agent Debate for Math Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qiao26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiao26a/qiao26a.pdf) · [Code](https://github.com/qiaodan-cuhk/UMAD)
  Separates cross-agent answer disagreement from individual generation variability to train useful uncertainty-sensitive reasoning.

- **[2026-07 · conference month][Strat-Reasoner] Strat-Reasoner: Reinforcing Strategic Reasoning of LLMs in Multi-Agent Games** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/he26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26u/he26u.pdf) · [Code](https://github.com/ydhe1012/Strat-Reasoner)
  Combines explicit opponent predictions and returns to train strategic reasoning in turn-taking games.

- **[2026-07 · conference month][StitchCUDA] StitchCUDA: An Automated Multi-Agents End-to-End GPU Programing Framework with Rubric-based Agentic Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26jc.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jc/li26jc.pdf) · [Code](https://github.com/UMN-APEX-Lab/StitchCUDA)
  Trains code-generation/repair skills and embeds them in multi-role compilation, correctness and performance loops for GPU programs.

- **[2026-07 · conference month][MCCE] MCCE: A Framework for Multi-LLM Collaborative Search in Discrete Spaces with Similarity-Filtered Preference Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ran26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ran26a/ran26a.pdf) · [Code](https://github.com/lzz-z/MCCE)
  Alternates frozen API and trainable local models for molecular search, constructing DPO preferences from similar candidates.

- **[2026-07 · conference month][LLawCo] LLawCo: Learning Laws of Cooperation for Modeling Embodied Multi-Agent Behavior** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhou26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26i/zhou26i.pdf)
  Extracts readable cooperation rules from failures, annotates successful actions and fine-tunes embodied agents.

- **[2026-07 · conference month][CORE] CoRe: Collaborative Reasoning via Cross Teaching** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mishra26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mishra26a/mishra26a.pdf)
  Transfers correct same-question trajectories to unsuccessful partners during training, rewarding recovery and complementary exploration.

- **[2026-07 · conference month][PrivAct] PrivAct: Internalizing Contextual Privacy Preservation via Multi-Agent Preference Training** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cheng26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cheng26o/cheng26o.pdf) · [Code](https://github.com/chengyh23/PrivAct)
  Propagates terminal privacy/utility feedback through branched role trajectories to construct verifier/refiner preferences.

- **[2026-07 · conference month][Search-R2] Search-R2: Enhancing Search-Integrated Reasoning via Actor-Refiner Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/he26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26o/he26o.pdf)
  Locates early search-trajectory deviations and regenerates prefixes during actor-refiner training, removing the refiner at deployment.

- **[2026-07 · conference month][Retro-Expert] Retro-Expert: Collaborative Reasoning for Interpretable Retrosynthesis** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26gs.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26gs/li26gs.pdf) · [Code](https://github.com/MagixRab-ll/Retro-Expert)
  Combines chemistry-specialist candidates with an LLM that selects, rejects or generates alternative retrosynthesis answers.

- **[2026-07 · conference month][Debate2Create] Debate2Create: Robot Co-design via Multi-Agent LLM Debate** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qiu26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiu26c/qiu26c.pdf) · [Code](https://github.com/kevinxqiu/debate2create)
  Places robot morphology proposals, controller criticism and reward generation inside a simulator-based design loop.

- **[2026-07 · conference month][MARS-SQL] MARS-SQL: A Multi-Agent Reinforcement Learning Framework For Text-To-SQL** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26dh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dh/yang26dh.pdf) · [Code](https://github.com/YangHaolin0526/MARS-SQL)
  Three 7B roles prune schemas, interactively generate SQL and validate trajectories. GRPO trains table/column grounding and a Think–Act–Observe generator using execution rewards. An SFT verifier ranks trajectories by the probability of generating Yes. The default uses eight generation trajectories and eight verification samples per trajectory.

- **[2026-07 · conference month][MHGPO] End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning** [ACL2026] [Paper](https://aclanthology.org/2026.acl-long.1399/) · [PDF](https://aclanthology.org/2026.acl-long.1399.pdf)
  Rewriter, Reranker and Answerer share one LLM backbone. Terminal answer F1 is averaged backward through dependencies, then combined with role-format penalties. MHGPO computes relative advantages across grouped rollouts with different local inputs and removes the critic. IS retains homogeneous groups, FoF branches at the first role, RR randomizes the fork role, and FoF(os) adds terminal sampling.

- **[2026-03 · first submission][CCPO / SEPO] Counterfactual Credit Policy Optimization for Multi-Agent Collaboration** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.21563) · [PDF](https://arxiv.org/pdf/2603.21563) · [Code](https://github.com/bhai114/ccpo)
  Uses removed-thinker counterfactuals or verifier-anchored self/peer evaluation to provide role-specific training signals.

- **[2026-03 · first submission][C3 / Trace Is the State] The Trace Is the State: Exact Credit Assignment for LLM Agent Teams** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.06859) · [PDF](https://arxiv.org/pdf/2603.06859) · [Code](https://github.com/EIT-EAST-Lab/C3)
  Replaces messages at recoverable full-trace prefixes and compares independently continued alternatives to assign team credit.

### Consensus and collective behavior

- **[2026-11 · first submission][Communication in Games] Multi-Level Analysis of Communication in Multi-Agent LLM Games** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.40554) · [PDF](https://arxiv.org/pdf/2611.40554)
  Communication can repair reciprocal cooperation in prisoner’s dilemmas while amplifying free riding in non-excludable public-goods games.

- **[2026-11 · first submission][ZSC / CFD] Zero-Shot Coordination among LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.06409) · [PDF](https://arxiv.org/pdf/2611.06409) · [Code](https://github.com/ahayler/zsc-llm-agents)
  Separates self-play from unfamiliar-partner cross-play to expose incompatible communication conventions.

- **[2026-10 · conference month][Alignment Propagation] You Only Align Once: Propagating Cooperative Behaviors in Multi-Agent Systems through Seed Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.218/) · [PDF](https://aclanthology.org/2026.emnlp-main.218.pdf) · [Code](https://github.com/arcarae/YOAO)
  A few trained seed agents propagate cooperative behavior through discussion, with different coverage requirements in broadcast and bilateral environments.

- **[2026-10 · conference month][Tacit Coordination / Focal Points] Tacit Coordination of Large Language Models** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2015/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2015.pdf) · [Code](https://github.com/EmanueleLM/focal-points)
  Uses communication-free coordination games to test focal-point choices and the effect of additional reasoning.

- **[2026-09 · first submission][Local / Global Agreement] Local Agreement Does Not Imply Global Consensus in LLM Panels** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.35885) · [PDF](https://arxiv.org/pdf/2609.35885)
  Fifty-agent ring experiments separate local opinion order from global consensus and distinguish rewiring effects from reasoning effort.

- **[2026-09 · first submission][Theory of Scene] Theory of Scene: Breaking the Symmetry Trap in Multi-Agent LLM Coordination** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.32939) · [PDF](https://arxiv.org/pdf/2609.32939)
  Uses public roles and task coupling to coordinate simultaneous homogeneous agents without communication, distinguishing exclusive and joint goals.

- **[2026-07 · conference month][Zero-cost Cooperation] More Capable, Less Cooperative? When LLMs Fail at Zero-Cost Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yadav26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yadav26a/yadav26a.pdf)
  Automatic requesting and fulfillment separate cooperation choices from execution ability; incentive-free sharing still varies across models.

- **[2026-07 · conference month][CoopEval] CoopEval: Benchmarking Cooperation-Sustaining Mechanisms and LLM Agents in Social Dilemmas** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/tewolde26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tewolde26a/tewolde26a.pdf) · [Code](https://github.com/Xiao215/CoopEval)
  Crosses social dilemmas with cooperation-sustaining mechanisms to evaluate heterogeneous LLM populations.

- **[2026-07 · conference month][TDKPS] Detecting Perspective Shifts in Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/bridgeford26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bridgeford26a/bridgeford26a.pdf)
  Uses joint embeddings and permutation tests to track behavioral perspective changes across language agents.

- **[2026-07 · conference month][Distance-based Debate] Beyond Correctness: Distance-Based Social Dynamics of Multi-Agent Debate** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ha26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ha26a/ha26a.pdf) · [Code](https://github.com/nokpil/socialLLM)
  Uses metric answer spaces to distinguish corrections, new errors and still-incorrect revisions that move closer to truth.

- **[2026-07 · conference month][Evolved Constitutions] Evolving Interpretable Constitutions for Multi-Agent Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kumar26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)
  Evolves readable, prioritized behavioral rules for cooperation and competition.

- **[2026-07 · conference month][Biased Consensus] Emergence of Biased Consensus in Multi-Agent LLM Debates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/okawa26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/okawa26a/okawa26a.pdf) · [Code](https://github.com/phys-ai/llm-biased-consensus)
  Models how small individual preferences become amplified consensus during finite-population debates.

- **[2026-07 · conference month][OG-MAR] Toward Culturally Aligned LLMs through Ontology-Guided Multi-Agent Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/seo26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/seo26a/seo26a.pdf)
  Uses survey-derived ontologies to constrain value personas and evidence-prioritized aggregation.

- **[2026-07 · conference month][CyberJurors] CyberJurors: A Multi-Agent Simulation Task for E-Commerce Disputes Verdict** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sun26v.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26v/sun26v.pdf) · [Code](https://github.com/YanhuiS/CyberJurors)
  Combines issue-driven evidence and precedent guidance in heterogeneous, multi-round e-commerce juror simulations.

- **[2026-07 · conference month][Hanabi Cooperation] Sparks of Cooperative Reasoning: LLMs as Strategic Hanabi Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ramesh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ramesh26a/ramesh26a.pdf) · [Code](https://app.primeintellect.ai/dashboard/environments/mahesh-ramesh/hanabi/files/nees3rw1f786tt0ojf1ef9m9/hanabi.py)
  Each seat in two- to five-player Hanabi is an independent LLM instance cooperating through legal clues and actions. Watson supplies basic state, Sherlock adds engine deductions and probabilistic reasoning prompts, and Mycroft asks each player to maintain its own deductions across turns. Action-rated data then supports 4B SFT or GRPO, with a mixed-backbone cross-play test.

### Shared memory and state

- **[2026-12 · first submission][COS] Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.03504) · [PDF](https://arxiv.org/pdf/2612.03504) · [Code](https://github.com/yiranz624/COS)
  Represents orchestration as inspectable executable scripts, regenerating failed control flows while retaining sourced facts.

- **[2026-11 · conference month][INMS] INMS: Memory Sharing for Large Language Model based Agents** [AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.108/) · [PDF](https://aclanthology.org/2026.aacl-long.108.pdf)
  Shares rubric-approved question-answer memories across roles and updates retrieval, separating cross-role memory benefits from example-retrieval effects.

- **[2026-11 · first submission][FIG-MAC] FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.33563) · [PDF](https://arxiv.org/pdf/2611.33563)
  Retrieves inspiration from paper-question-solution graphs and organizes specialized agents to generate and review scientific hypotheses.

- **[2026-11 · first submission][Evidence Handoff] Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.22245) · [PDF](https://arxiv.org/pdf/2611.22245)
  Tracks conflicting facts from reading through worker reports, lead synthesis and final output to locate information loss.

- **[2026-11 · first submission][CRT] Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.41382) · [PDF](https://arxiv.org/pdf/2611.41382)
  Moves shared-memory write arbitration into a replayable layer that can preserve unresolved conflicts.

- **[2026-11 · first submission][MixUA / CrossLearnBench] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439)
  Distills separate user-agent trajectories into lessons and assigns each one to a user-agent, user, agent or global scope according to whom it helps and what it may disclose.

- **[2026-10 · conference month][Gated-Memory Routing] Learning What to Retain: Gated-Memory Routing for Efficient Collaboration in Multi-Agent LLM Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1735/) · [PDF](https://aclanthology.org/2026.emnlp-main.1735.pdf)
  Jointly learns memory writing/retrieval, role/model selection and stopping, with parameter-weighted tokens as the main cost proxy.

- **[2026-10 · first submission][ScaleMAS] Scaling Multi-Agent Intelligence with Substrate-Centric Coordination** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.16120) · [PDF](https://arxiv.org/pdf/2610.16120)
  Coordinates asynchronous teams through a citation-linked shared message store and bounded retrieval, reducing repeated broadcast reading.

- **[2026-10 · conference month][LatentMem] LatentMem: Customizing Latent Memory for Multi-Agent Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.457/) · [PDF](https://aclanthology.org/2026.emnlp-main.457.pdf) · [Code](https://github.com/KANABOON1/LatentMem)
  Trains a composer to produce role-specific latent memories from collaboration traces, reducing textual experience overload.

- **[2026-10 · first submission][AMU / Lineage Governance] Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.07258) · [PDF](https://arxiv.org/pdf/2610.07258)
  Carries sensitive-column derivation lineage into shared-memory access gates and explicitly exposes conflicting metric definitions.

- **[2026-10 · conference month][COLLABMEM] COLLABMEM: A Diagnostic Benchmark for Collaborative Memory Operations in Multi-Agent LLM Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1194/) · [PDF](https://aclanthology.org/2026.emnlp-main.1194.pdf) · [Code](https://github.com/NLPerWS/COLLABMEM)
  The benchmark fixes the team trace, target role, answerer and judge while varying only memory views, diagnosing sharing, consistency, access, routing, conflicts and compression. TMS-GRAPH++ filters graph edges by role, retains writers and historical values, and marks [CURRENT] using authority metadata. Its specialist registry is exposed only for routing probes.

- **[2026-10 · conference month][DCA] Dynamic Context Allocation for Concurrent Multi-Agent LLMs** [EMNLP2026] [Paper](https://aclanthology.org/2026.emnlp-main.1785/) · [PDF](https://aclanthology.org/2026.emnlp-main.1785.pdf)
  Before concurrent Workers act, a Context Allocator edits a shared board through WRITE, UPDATE, DELETE and SCOPE. Slots store content and role visibility; least-recently-edited eviction maintains slot capacity, and a deterministic interface appends Worker actions and environment feedback. The main MAGRPO setting jointly trains Allocator and Workers; frozen Workers form a separate ablation.

- **[2026-09 · first submission][AIM / MUMBench] AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.12320) · [PDF](https://arxiv.org/pdf/2609.12320)
  Evaluates multi-user public/private memory CRUD, visibility and retrieval as separate operations.

- **[2026-07 · conference month][EvoCF] EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)
  Extracts symbolic constraints from failures and uses memory-constrained counterfactual plan mutations to improve embodied team allocation.

- **[2026-07 · conference month][Tact / TRM] Great Minds Think Alike: Contextual Tacit Communication for Decentralized LLM-Agent Cooperation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pei26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26d/pei26d.pdf)
  Distills centrally diagnosed coordination failures into retrieved rule memories for decentralized execution without dialogue.

- **[2026-07 · conference month][MonoScale] MonoScale: Scaling Multi-Agent System with Monotonic Improvement** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/shao26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26e/shao26e.pdf)
  Familiarizes routing with new agents and conservatively updates experience memories to reduce expansion-induced regressions.

- **[2026-07 · conference month][MOSAIC] Mosaic: Runtime-Efficient Multi-Agent Embodied Planning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/panchal26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/panchal26b/panchal26b.pdf)
  Uses agent-relative memories for action proposals and integer programming to select jointly feasible embodied actions.

- **[2026-07 · conference month][E-mem] E-mem: Multi-Agent Based Episodic Context Reconstruction for LLM Agent Memory** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ee.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ee/wang26ee.pdf) · [Code](https://github.com/dog-last/E-mem)
  Retains overlapping original passages, activates small models through multiple retrieval routes and supplies timestamped evidence to a lead model.

- **[2026-07 · first submission][StateFuse] StateFuse: Deterministic Conflict-Preserving Memory for Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.05844) · [PDF](https://arxiv.org/pdf/2607.05844) · [Code](https://github.com/nZiben/statefuse)
  Adds explicit conflicts, semantic retractions and read-only arbitration projections to deterministic operation-set memory merging.

- **[2026-07 · conference month][Learning to Share] Learning to Share: Selective Memory for Efficient Parallel Agentic Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf)
  Learns admission control for selectively sharing intermediate results within parallel agent tasks.

- **[2026-07 · conference month][DataSeer] DataSeer: A Manager-Centric Collaborative Multi-Agent Framework with Multi-Branch Reasoning for Automated Insight Discovery** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.787/) · [PDF](https://aclanthology.org/2026.findings-acl.787.pdf)
  A Manager maintains short-term execution observations and long-term plans/reflections, retrieves memories for the Planner and rewrites action prompts. The Planner revises subgoals; the Executor resets its history for each subgoal. The Manager synthesizes two discovery branches, and later branches may consume earlier findings.

### Domain collaboration and model complementarity

- **[2026-10 · conference month][Agent-as-Peer-Debriefer] Agent-as-Peer-Debriefer: A Multi-Agent Framework with Perspective-Based Refinement for Qualitative Analysis** [EMNLP2026] [Paper](https://aclanthology.org/2026.emnlp-main.369/) · [PDF](https://aclanthology.org/2026.emnlp-main.369.pdf) · [Code](https://github.com/NenRinCake/Agent-as-Peer-Debriefer)
  A Hierarchical Coding Agent generates codes, sub-themes and themes with explanations and a single-pass reflection memo. Three independent Peer-Debriefing Agents use Theory, Data and Applied perspectives to Keep, Rename, Reassign, Merge or Split the structure. Each stage offers three alternative refinements. Experiments isolate each perspective; mixed-stage choices and multi-agent debate remain future work.


[![Retain model–dataset conditions when selecting a perspective](assets/figures/peer-debriefer-fig-04.png)](assets/figures/peer-debriefer-fig-04.png)

**Retain model–dataset conditions when selecting a perspective.** Agent-as-Peer-Debriefer Figure4 compares the baseline with the best perspective selected separately from full results for each model–dataset pair. The complete ScrumRQ1,ScrumRQ2 and UCSB panels retain match rates;read them alongside all perspectives and the researcher selection rule.

Figure 4 · Zhimin Lin et al. · [Paper](https://aclanthology.org/2026.emnlp-main.369/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07 · conference month][HetMedAgent] Why Specialist Models Still Matter: A Heterogeneous Multi-Agent Paradigm for Medical Artificial Intelligence** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26cb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cb/wang26cb.pdf)
  Organizes specialist medical findings/confidence for LLM synthesis and uncertainty-sensitive human escalation.

- **[2026-07 · conference month][BACO] Optimizing Diversity and Quality through Base-Aligned Model Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26jo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26jo/wang26jo.pdf) · [Code](https://github.com/YichenZW/base-align-collab)
  Switches between base/aligned models by uncertainty and token category to control generation diversity and quality.

- **[2026-07 · conference month][BFS-Prover-V2] BFS-Prover-V2: Scaling up Multi-Turn Off-Policy RL and Multi-Agent Tree Search for LLM Step-Provers** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xin26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xin26d/xin26d.pdf) · [Code](https://github.com/ByteDance-Seed/BFS-Prover-V2)
  Uses planner-decomposed Lean lemmas, competing provers and shared accepted proofs in multi-agent theorem search.

- **[2026-07 · conference month][AutoMS] AutoMS: Multi-Agent Evolutionary Search for Cross-Physics Inverse Microstructure Design** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26bh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bh/zhao26bh.pdf) · [Code](https://github.com/tuple1126/AutoMS)
  Separates semantic objectives from cross-physics numerical search, combining generative models and finite-element feedback for inverse design.

- **[2026-07 · conference month][EngiAgent] EngiAgent: Fully Connected Coordination of LLM Agents for Solving Open-ended Engineering Problems with Feasible Solutions** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhou26bx.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26bx/zhou26bx.pdf) · [Code](https://github.com/AI4Engi/EngiAgent)
  Separately checks engineering semantics, constraints and numerical feasibility, routing failures back to the appropriate roles.

- **[2026-06 · first submission][KG-MoA Summarization] A Training-Free Mixture-of-Agents Framework for Multi-Document Summarization using LLMs and Knowledge Graphs** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.03867) · [PDF](https://arxiv.org/pdf/2606.03867)
  Combines extraction, knowledge-graph community summaries and self-refined summaries using metadata and consistency signals.

## Resources

- [benchmarks](docs/benchmarks.md)
- [collaboration-evaluation](docs/collaboration-evaluation.md)
- [communication](docs/communication.md)
- [credit-assignment](docs/credit-assignment.md)
- [development](docs/development.md)
- [evaluation](docs/evaluation.md)
- [implementation](docs/implementation.md)
- [mechanism-diagnostics](docs/mechanism-diagnostics.md)
- [memory-state](docs/memory-state.md)
- [orchestration](docs/orchestration.md)
- [paper-notes](docs/paper-notes.md)
- [research-map](docs/research-map.md)
- [scientific-discovery](docs/scientific-discovery.md)
- [scope](docs/scope.md)
- [timeline](docs/timeline.md)
- [training](docs/training.md)

- [release-access](docs/release-access.md)
