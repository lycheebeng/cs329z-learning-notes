# 13-week CS 329Z plan for interview prep

This is a personal study plan built on this wiki. It is not part of the course and not an official CS 329Z schedule. It covers all 17 lecture guides in about three months. Each week has a "must read" list for interview preparation and a list of material you can safely skip on a first pass.

**Time budget:** 6–8 hours a week. If you have less time, do only the **Must read** column and the quiz.

**Repository map:** [Mermaid diagrams](repo-map.md)

**Field notes summary:** [all 66 field notes on one page](field-notes-summary.html) (open the HTML file locally in a browser)

**Quizzes:** [Month 1](quizzes/month-1-foundations.md) · [Month 2](quizzes/month-2-building-agents.md) · [Month 3](quizzes/month-3-data-eval-safety.md) · [Final mock interview](quizzes/final-mock-interview.md)

---

## Why the notes feel too deep, and how to read them

The lecture guides go well beyond what an interview needs. Most sections mix three layers. Only the first is essential:

| Layer | How to spot it | First pass |
| --- | --- | --- |
| **The core idea** | The `In brief` section, the headings, tables, **What to carry forward**, and **Learning check** lines | **Read** |
| **Evidence and paper details** | "Practical extension: details from the … paper", numbers from benchmark tables, figure captions | Skim, or skip |
| **Lecture-room detail** | "Classroom Q&A", "Spoken explanation", "Technical clarification", "Arithmetic note" | Skip until your second pass |

**A three-pass method for each lecture:**

1. **Map (20 min).** Read only the headings, tables, and every **What to carry forward** line. Write one sentence per Part.
2. **Core (2–3 h).** Read the sections listed under **Must read** for the week. Answer each **Learning check** aloud before you look anything up.
3. **Prove it (1 h).** Take the weekly quiz without notes. For each miss, reread only the linked section.

**The one question behind almost every lecture.** The course repeatedly separates two things that look like one. Examples are *proposing* a tool call and *running* it, *storing* a memory and *using* it, *passing a check* and *finishing the task*, a *workflow* and an *agent*. When a section confuses you, ask: "What are the two things this section separates?" That question is also the shape of most strong interview answers.

---

## Weekly rhythm

| Day | Activity | Time |
| --- | --- | --- |
| 1 | Map pass on the week's lecture(s) | 30 min |
| 2–3 | Core reading of the **Must read** sections | 2–3 h |
| 4 | Concept page(s) for the week, plus the learning checks | 1 h |
| 5 | Weekly quiz without notes, then correct your answers | 1 h |
| 6 | **Interview drill:** answer the week's two interview questions aloud in 2–3 minutes each. Record yourself if you can. | 45 min |
| 7 | Rest, or catch up | — |

Keep a one-page **"cheat sheet"** document. After each week, add at most 10 lines: the key distinctions, two numbers worth remembering, and one example you can explain. In week 13, this sheet is your review material.

---

## Month 1: Foundations: how an agent works

Goal: explain the agent loop, what a language model actually does, how retrieval and tool calls fit into the loop, and who decides each step.

### Week 1: The agent loop (Lecture 1)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 1](../lectures/01-introduction-to-agentic-systems.md): agent loop and components, ReAct vs CoT, memory types, tool use, compound systems and control, challenges | [01c: Agentless vs SWE-agent](../lectures/01c-workflow-and-agent-examples.md), [01b: Reflexion and debate](../lectures/01b-reflection-and-multi-agent-coordination.md) | [01a history](../lectures/01a-history-of-agents.md), [01d pop-ups](../lectures/01d-adversarial-popups-and-action-validation.md), [01e PrivacyLens](../lectures/01e-privacylens.md), [01f sycophancy](../lectures/01f-sycophancy-and-question-framing.md) |

- **Concept:** [workflows vs agents](../concepts/workflows-vs-agents.md)
- **Hands-on (optional, about 30 min):** read the recorded run in [your first agent loop](../examples/first-agent/README.md). No install needed.
- **You can explain:** observe → decide → act → observe; why ReAct beats CoT when facts are missing; episodic, semantic, and procedural memory; the system/data/evals layers; reliability as consistency, robustness, and predictability.
- **Number to remember:** with 95% per-step success over 20 independent steps, the whole run succeeds about 36% of the time (`0.95^20`).

### Week 2: LLMs for builders (Lecture 2)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Part 1: decoding](../lectures/02-llms-for-builders.md#part-1-what-are-language-models-slides-6-23), [Part 4: inference](../lectures/02-llms-for-builders.md#part-4-language-model-inference-slides-119-148), [Part 5: LLMs for agents](../lectures/02-llms-for-builders.md#part-5-llms-for-agents-slides-149-173) | [Part 2: attention](../lectures/02-llms-for-builders.md#part-2-language-model-architecture-slides-24-91) (softmax, causal mask, KV cache, full vs linear attention), [Part 3: training stages](../lectures/02-llms-for-builders.md#part-3-language-model-training-slides-92-118) | [02b dry run](../lectures/02b-inference-and-training-dry-run.md) math; revisit only if a target role is ML-heavy |

- **Concepts:** [prefill, decode, and the KV cache](../concepts/prefill-decode-and-kv-cache.md), [context engineering](../concepts/context-engineering.md), [structured output and validation](../concepts/structured-output-and-validation.md)
- **You can explain:** greedy, temperature, top-k, top-p, beam; prefill (time to first token) vs decode (time per output token); speculative decoding; self-consistency vs a verifier; why "fits in the context window" ≠ "used well"; constrained decoding vs typed signatures; compaction risk.
- **Interview note:** "Explain the KV cache" and "why is long context expensive?" are very common questions. Week 2 is worth a second pass.

### Week 3: RAG (Lecture 3)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 3](../lectures/03-rag-and-agents.md): Part 1 pipeline, Part 2 chunking and indexing, Part 3 BM25/DPR/hybrid and metrics, Part 4 agentic RAG, Part 5 failure table | [03b: chunk and index structures](../lectures/03b-indexing.md) (Contextual Retrieval, late chunking, RAPTOR, GraphRAG) | [03a: marginalization](../lectures/03a-rag-marginalization.md); the ANN/HNSW details |

- **Concepts:** [lexical, dense, and hybrid retrieval](../concepts/lexical-dense-and-hybrid-retrieval.md), [retrieval evaluation and grounding](../concepts/retrieval-evaluation-and-grounding.md)
- **You can explain:** the four stages (ingestion, retrieval, augmentation, generation); BM25 vs DPR blind spots; bi-encoder vs cross-encoder; RRF; Hit@k vs Recall@k vs MRR vs nDCG; Self-RAG / CRAG / Search-R1; the nine failure modes grouped by retrieval, reader, and loop.
- **Interview classic:** "Your RAG bot gives a wrong answer and the right document exists. How do you debug it?" (Quiz 3 has a model answer.)

### Week 4: Tool use (Lecture 4) and Month 1 review

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 4](../lectures/04-tool-use.md): Part 1 (lost-in-the-middle and what a tool call is), Part 4 (REST vs function calling vs MCP, two credentials), Part 5 (BFCL, τ-bench, `pass@k` vs `pass^k`, failure modes) | Part 2 (Toolformer, ToolkenGPT) and Part 3 (ToolLLM, Gorilla): know one sentence about each | [04a: τ²-Bench](../lectures/04a-tau2-bench-dual-control.md) |

- **Concepts:** [tool interfaces and execution boundaries](../concepts/tool-interfaces-and-execution-boundaries.md), [evaluating tool use](../concepts/evaluating-tool-use.md)
- **You can explain:** the model *proposes* a call, the host *executes* it; MCP host/client/server and `tools/list` / `tools/call`; why a valid schema is not authorization; why "no tool call" can be the right answer; `pass^k`.
- **End of month:** take the [Month 1 review](quizzes/month-1-foundations.md#month-1-cumulative-review) and update your cheat sheet.

---

## Month 2: Building agents

Goal: design an agent system end to end. Choose the control flow and pattern, manage context and memory, survive failures, and know when several agents are worth it.

### Week 5: Frameworks and orchestration (Lecture 5)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 5](../lectures/05-frameworks-and-orchestration.md): Part 1 (control-flow spectrum), Part 3 (LangGraph state/nodes/edges), Part 4 (harnesses), Part 5 (Temporal, retries vs waits, telemetry), Part 6 (best practices) | Part 2 (DSPy signatures/modules/optimizers): know the three pieces | The harness snapshot details for each product |

- **Concepts:** [durable execution and retries](../concepts/durable-execution-and-retries.md), [agent harness design](../concepts/agent-harness-design.md)
- **Case (pick one):** [choosing a fixed workflow over a plan-first agent](../field-notes/choosing-fixed-workflow-over-plan-first-agent.md). Field notes are contributors' experience, not course claims.
- **You can explain:** "a LangGraph graph is not automatically an agent"; why Temporal workflow code must be deterministic; retry vs durable wait; idempotency keys for a write that timed out; why the same model scores differently in different harnesses.

### Week 6: Design patterns and context management (Lecture 6)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 6](../lectures/06-agent-design-patterns-and-scaffolds.md): Part 1, Part 2 (five workflow patterns), Part 3 (ReAct, Reflexion, CodeAct, ReWOO/LLMCompiler), Part 4 (five context patterns) | Part 5 (Pi case study), STORM | Archon details |

- **Concepts:** [workflow composition patterns](../concepts/workflow-composition-patterns.md), [when to decide the next action](../concepts/when-to-decide-the-next-action.md), [stored history and model context](../concepts/stored-history-and-model-context.md)
- **You can explain:** prompt chaining, routing, parallelization (sectioning vs voting), orchestrator-workers, evaluator-optimizer; the event log, offloading, compaction, observation masking, and isolation; write/select/compress/isolate.
- **Interview classic:** "Workflow or agent for a customer-support bot?" Answer by listing the decisions first.

### Week 7: Memory (Lecture 7)

This is the longest lecture (about 65 minutes). Split it over two sessions.

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 7](../lectures/07-agent-memory-architectures.md): Part 1 (why memory), Part 2 (CoALA types, parametric vs context), Part 3 foundations (what/when/how) and the "Compare all four patterns" table, Part 5 (challenges) | Part 3 systems: Voyager, AWM, skill files, MemGPT, Mem0 (know ADD/UPDATE/DELETE/NOOP), Reflexion, Generative Agents | Part 4 benchmark details (LoCoMo, PersonaMem, …): know only the table comparing them |

- **Concepts:** [agent memory types and representations](../concepts/agent-memory-types-and-representations.md), [memory updates and forgetting](../concepts/memory-updates-and-forgetting.md), [appropriate use of personal memory](../concepts/appropriate-use-of-personal-memory.md)
- **Case:** [a personal agent OS's memory](../field-notes/personal-agent-os-memory.md) (storage ≠ loading).
- **You can explain:** a stored memory has to be retrieved into working memory before it is used; updates must not leave two "current" facts; why an accurate memory can still be the wrong thing to use.

### Week 8: Multi-agent systems (Lecture 8) and Month 2 review

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 8](../lectures/08-multi-agent-systems.md): Part 1 (when one vs many), Part 2 (independent/centralized/decentralized/hybrid), Part 3 (handoff vs agent-as-tool), Part 5 (failure taxonomy, CooperBench) | Part 4 (ledgers, shared memory, worktrees), Part 6 (engineering swarm lessons) | AutoGen chat-type details, A2A object names |

- **Concepts:** [multi-agent orchestration](../concepts/multi-agent-orchestration.md), [multi-agent coordination failures](../concepts/multi-agent-coordination-failures.md)
- **You can explain:** when a single agent is better; costs of a team; handoff (ownership moves) vs agent-as-tool (ownership stays); expectation/commitment/communication failures.
- **End of month:** take the [Month 2 review](quizzes/month-2-building-agents.md#month-2-cumulative-review), including one 30-minute **system-design mock**.

---

## Month 3: Improving, evaluating, and securing agents

Goal: say how you would make an agent better, prove it is better, and keep it safe. These topics separate strong candidates from average ones.

### Week 9: Optimization and data (Lectures 9, 11, 12)

Three lectures in one week. Read only the core ideas.

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 9](../lectures/09-optimization.md): Part 1, the "Putting the methods together" table in Part 2, the "Three ways to learn" table in Part 3, Part 5 (which strategy) | [Lecture 11](../lectures/11-what-data-do-agents-need.md): Part 2 (trajectory vs task+environment), Part 8 (what data accidentally teaches). [Lecture 12](../lectures/12-data-selection-and-quality.md): Part 1 (wrong/no/redundant signal), Part 5 (five-step checklist) | MIPROv2/GEPA internals, PPO/GRPO math, each dataset (Mind2Web, SWE-smith, …) |

- **Concepts:** [lm programs and optimization](../concepts/lm-programs-and-optimization.md), [distillation and on-policy learning](../concepts/distillation-and-on-policy-learning.md), [reward hacking and proxy objectives](../concepts/reward-hacking-and-proxy-objectives.md)
- **You can explain:** context (prompt) optimization vs weight optimization and when to choose each; SFT vs RL vs on-policy distillation; GRPO's group comparison and why all-equal rewards teach nothing; reward hacking; harness overfitting.
- **Interview classic:** "Prompt engineering, RAG, or fine-tuning?"

### Week 10: Evaluation foundations (Lectures 13 and 10)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 13](../lectures/13-evaluation-fundamentals-and-benchmark-design.md): all of Part 2 (Goodhart), Part 3 (task formulation + protocol), Part 4 (seven qualities), Part 5 (fair/reproducible/transparent/honest) | [Lecture 10](../lectures/10-evaluating-agents-terminal-bench-and-harbor.md): Part 2 (specification → evaluation), Part 4 vocabulary table, Part 5 (task format, verifiers, reward hacking defenses), the Part 7 comparison of eval methods | The benchmark case-study table (learn 4: SWE-bench, WebArena, τ-bench, Terminal-Bench); Terminal-Bench usage numbers |

- **Concepts:** [benchmark tasks and evaluation protocols](../concepts/benchmark-tasks-and-evaluation-protocols.md), [grader design and evidence](../concepts/grader-design-and-evidence.md), [reproducible and honest evaluation](../concepts/reproducible-and-honest-evaluation.md)
- **You can explain:** task vs trial vs trajectory vs verifier; verifier false positives and false negatives; isolating the verifier from the agent; why a score needs its protocol.

### Week 11: Judges and coding agents (Lectures 15 and 18)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 15](../lectures/15-llm-as-judge-and-evaluation-infrastructure.md): Part 1, Part 2 (code/human/LM graders and the limits of code graders), Part 4 (position, length, and self-preference bias), Part 5 (`pass@k` vs `pass^k` math) | [Lecture 18](../lectures/18-coding-and-software-agents.md): Part 1 (ACI), Part 3 (execute code; feedback; real repos), Part 4 (SWE-agent harness design) | Lecture 15 Part 3 phases (G-Eval, GPTScore, WebVoyager); Lecture 18 Part 2 history |

- **Concepts:** [judge biases and validation](../concepts/judge-biases-and-validation.md), [repeated-trial success and consistency](../concepts/repeated-trial-success-and-consistency.md), [agent-computer interfaces for coding](../concepts/agent-computer-interfaces-for-coding.md)
- **You can explain:** when to use an LLM judge and how to validate it; swapping answer order; computing `pass@k` and `pass^k` from trials; why a linter and summarized search results helped SWE-agent.

### Week 12: Safety and proactive agents (Lectures 17 and 19)

| Must read | Skim | Skip for now |
| --- | --- | --- |
| [Lecture 17](../lectures/17-safety-and-risks.md): Part 1 (threat modeling, STRIDE), Part 2 (four accident types), Part 3 (prompt injection surfaces), Part 5 (three architectural patterns, CaMeL, prevent/detect/respond) | Lecture 17 Part 4 (misuse, misalignment, collusion); [Lecture 19](../lectures/19-proactive-agents.md) Parts 1, 2, 5, 6 | Lecture 19 Parts 3–4 (GUM, NAPsack, LongNAP) |

- **Concepts:** [prompt injection and trust boundaries](../concepts/prompt-injection-and-trust-boundaries.md), [control-flow and data-flow defenses](../concepts/control-flow-and-data-flow-defenses.md), [runtime monitoring and oversight](../concepts/runtime-monitoring-and-oversight.md)
- **Case:** [least privilege for a coding agent](../field-notes/least-privilege-for-a-coding-agent.md)
- **You can explain:** direct vs indirect injection; why "retrieval is not authority"; the privileged/quarantined LLM pattern; why a detector that fires after the action is not prevention; interrupt vs stay quiet.

### Week 13: Capstone

- Take the [final mock interview](quizzes/final-mock-interview.md) under time pressure: 60 minutes, out loud.
- Reread your cheat sheet. For each weak area, reread only that lecture's **What to carry forward** lines and redo its quiz.
- Work through one question path from the [study guide](../STUDY_GUIDE.md#answer-a-specific-question), for example [Successful calls and wrong outcomes](../STUDY_GUIDE.md#successful-calls-and-wrong-outcomes). Real failure stories make strong interview examples. Say that they come from practitioners' notes, not from the course.

---

## Topics interviewers ask about, mapped to weeks

| Common interview question | Where it is covered |
| --- | --- |
| What is an agent? How does it differ from a workflow / a chatbot? | Weeks 1, 5, 6 |
| Explain temperature, top-p, the KV cache, time to first token | Week 2 |
| Design a RAG system; how do you evaluate retrieval? | Week 3 |
| How does function calling / MCP work? Who executes the call? | Week 4 |
| How do you make an agent reliable in production (retries, idempotency, observability)? | Week 5 |
| How do you handle context limits in long-running agents? | Weeks 2, 6, 7 |
| Design memory for a personal assistant | Week 7 |
| When would you use multiple agents? | Week 8 |
| Prompt optimization vs fine-tuning vs RL | Week 9 |
| How do you evaluate an agent? `pass@k`? LLM-as-judge pitfalls? | Weeks 10, 11 |
| Prompt injection: what is it, and how do you defend against it? | Week 12 |

**Gaps to cover elsewhere.** This wiki focuses on agent *systems*. Depending on the role, you may also need coding practice (data structures and algorithms), deeper transformer math, and the APIs of the specific frameworks or providers the company uses. The course material does not cover these in interview depth.

## Track your progress

Copy this checklist into your notes:

- [ ] W1 Lecture 1 · quiz
- [ ] W2 Lecture 2 · quiz
- [ ] W3 Lecture 3 · quiz
- [ ] W4 Lecture 4 · quiz · Month 1 review
- [ ] W5 Lecture 5 · quiz
- [ ] W6 Lecture 6 · quiz
- [ ] W7 Lecture 7 · quiz
- [ ] W8 Lecture 8 · quiz · Month 2 review + design mock
- [ ] W9 Lectures 9, 11, 12 · quiz
- [ ] W10 Lectures 13, 10 · quiz
- [ ] W11 Lectures 15, 18 · quiz
- [ ] W12 Lectures 17, 19 · quiz
- [ ] W13 Final mock interview · cheat-sheet review
