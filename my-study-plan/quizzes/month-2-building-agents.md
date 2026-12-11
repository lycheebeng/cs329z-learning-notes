# Month 2 quizzes: building agents

[Back to the plan](../README.md)

**How to use:** answer first, then open the answer. Score ✅ / 🟡 / ❌ and reread the linked section for misses. The answers summarize the wiki's lecture guides.

---

## Week 5: Frameworks and orchestration (Lecture 5)

### A. Quick checks

**1.** The lecture places systems on a spectrum: model → workflow / compound system → agent. What is the spectrum actually measuring?

<details><summary>Answer</summary>

**Where control flow lives**: who chooses the next step. It is a spectrum of control decisions, not a ranking of sophistication, and one system can mix fixed steps with model-selected steps. [Where does control flow live?](../../lectures/05-frameworks-and-orchestration.md#where-does-control-flow-live)
</details>

**2.** DSPy's three pieces: what does each answer?

<details><summary>Answer</summary>

**Signature:** what goes in and what should come out (the task contract). **Module:** how to carry it out (`Predict`, `ChainOfThought`, `ReAct`, …), composed with program logic. **Optimizer:** how to improve the program against training data and a metric (for example GEPA). [Part 2](../../lectures/05-frameworks-and-orchestration.md#part-2-dspy---signatures-modules-and-optimizers-pdf-pages-19-51)
</details>

**3.** LangGraph's building blocks?

<details><summary>Answer</summary>

**State** (a shared workspace), **nodes** (steps that return partial state updates), **edges** (routes, including conditional edges), and **START/END**. [Part 3](../../lectures/05-frameworks-and-orchestration.md#part-3-langgraph---state-nodes-and-edges-pdf-pages-52-77)
</details>

**4.** In Temporal, why must workflow code be deterministic, and where do model calls go?

<details><summary>Answer</summary>

Temporal may **replay** the workflow from its recorded history when a worker resumes. Replay must make the same scheduling decisions. Model calls, API calls, and other unpredictable I/O go in **activities**, which can fail and be retried. [Temporal](../../lectures/05-frameworks-and-orchestration.md#temporal-keep-progress-outside-a-single-process)
</details>

**5.** Name five dimensions for comparing agent harnesses.

<details><summary>Answer</summary>

Tool surface, state and history, execution environment (for example a persistent shell vs a fresh subprocess per command), stopping rules, and permission boundaries. Judge them on success, cost, latency, and user control for *your* tasks. [Harnesses](../../lectures/05-frameworks-and-orchestration.md#part-4-open-source-agent-harnesses-pdf-pages-78-89)
</details>

### B. Scenarios

**6.** In the LangGraph calendar workflow, extraction returns a start time that is **present but wrong**. Does the conditional edge catch it? Is this graph an agent?

<details><summary>Answer</summary>

No. The edge only checks whether the required fields are **present**, not whether they are correct. And it is a **workflow**: Python decides the route, and models only fill fields and pick an emoji. Using a graph library does not make a system an agent. [Conditional calendar workflow](../../lectures/05-frameworks-and-orchestration.md#a-conditional-calendar-workflow)
</details>

**7.** A calendar activity times out **just after** writing the event. What can a retry do, and how do you prevent a duplicate?

<details><summary>Answer</summary>

A retry re-runs the activity, which could create a **second event**. Prevent this with an **idempotency key** (for example, built from the workflow run ID plus the activity ID) that the calendar service enforces, or check the state before writing. Separately, a durable timer lets a reminder's wait survive a worker restart. Retries and waits solve different failures. [Retries and waits](../../lectures/05-frameworks-and-orchestration.md#retries-and-waits-solve-different-failures) · [durable execution concept](../../concepts/durable-execution-and-retries.md)
</details>

**8.** The DSPy demo metric passes when date, start time, and duration match. The extractor gets those right but **invents event names**. What does the metric report?

<details><summary>Answer</summary>

**Pass.** The metric never checks the name. Optimizing against it can't fix invented names and may even reward them. Add the name, or a grounding check against the email, before using the metric to optimize a calendar-*writing* workflow. The general lesson: an optimizer improves only what the metric measures. [Optimizers need data and a metric](../../lectures/05-frameworks-and-orchestration.md#optimizers-need-data-and-a-metric)
</details>

### C. Interview questions

**9.** "How do you make a long-running agent reliable in production?"

<details><summary>Model answer outline</summary>

- **Durable orchestration:** persist progress outside one process (Temporal-style history); keep workflow logic deterministic; isolate side effects in activities.
- **Failure handling by type:** bounded retries with backoff for transient errors; correction for invalid arguments; escalation for missing evidence; **idempotency** for writes whose outcome is unknown.
- **Observability:** traces of model calls, tool calls, state changes, errors, latency, and cost (MLflow, LangSmith, Temporal timelines).
- **Budgets and stop rules:** timeouts, retry limits, execution budgets.
- **Limits:** orchestration and telemetry do **not** replace domain validation, human approval, or evaluation of answer quality.
</details>

**10.** "LangChain, LangGraph, DSPy: which would you use?"

<details><summary>Model answer outline</summary>

- Start from the system's needs, not the framework. Decide where control lives, what must be validated, and how you'll observe and recover.
- **DSPy:** task contracts plus metric-driven optimization of LM programs. **LangGraph:** explicit state, routing, loops, and pauses. **LangChain:** model and tool integrations and prebuilt agents (which run on LangGraph). They can combine, for example a LangGraph workflow calling a DSPy extractor.
- Warning from the lecture: frameworks hide details. When a run fails, inspect the actual prompt, the tool I/O, routing, retries, and the approval boundary.
</details>

---

## Week 6: Design patterns and context management (Lecture 6)

### A. Quick checks

**1.** Name the five workflow patterns, with one "good fit" for each.

<details><summary>Answer</summary>

**Prompt chaining** (a known sequence of steps), **routing** (recognizable categories; cheap paths for easy cases), **parallelization** (sectioning = different aspects at once; voting = several attempts combined), **orchestrator-workers** (subtasks can't be fixed in advance), **evaluator-optimizer** (clear feedback that a generator can use). [Five ways](../../lectures/06-agent-design-patterns-and-scaffolds.md#five-ways-to-organize-model-calls)
</details>

**2.** ReAct vs Reflexion vs CodeAct vs ReWOO/LLMCompiler: where is the next decision made in each?

<details><summary>Answer</summary>

**ReAct:** the model decides again after every observation. **Reflexion:** an evaluator's feedback, turned into a written reflection, informs the *next attempt*. **CodeAct:** code handles loops and data flow *inside* one action. **ReWOO/LLMCompiler:** a plan defines the work up front; LLMCompiler runs it as a dependency graph that can run in parallel and can replan. [Part 3](../../lectures/06-agent-design-patterns-and-scaffolds.md#part-3-reasoning-and-acting-patterns-pdf-pages-31-54)
</details>

**3.** Why is self-correction without new evidence risky?

<details><summary>Answer</summary>

The cited study shows that asking a model to reassess its own answer **without new information** can make results worse. Reflexion depends on feedback from the environment or an evaluator. Feedback quality is the constraint. [Reflexion](../../lectures/06-agent-design-patterns-and-scaffolds.md#reflexion-use-feedback-on-the-next-attempt)
</details>

**4.** Name the five context management patterns.

<details><summary>Answer</summary>

**Persistent event log** (rebuild a view each call), **memory offloading** (store outside the prompt, bring back when needed), **compaction** (summarize older history), **observation masking** (hide or truncate old tool outputs), **context isolation** (subagents with their own context). Alternative taxonomy: write / select / compress / isolate. [Five compatible patterns](../../lectures/06-agent-design-patterns-and-scaffolds.md#five-compatible-patterns)
</details>

**5.** What are the two guiding principles for context management?

<details><summary>Answer</summary>

**Focus** the context on what the current step needs, and **preserve continuity**, so that requirements, constraints, progress, and findings survive across calls. [Part 4](../../lectures/06-agent-design-patterns-and-scaffolds.md#keep-the-next-decision-focused-without-losing-continuity)
</details>

### B. Scenarios

**6.** A system classifies a request into one of three known categories, then runs two independent checks before drafting a reply. Which patterns are present? What changes if a model must invent the checks per request?

<details><summary>Answer</summary>

**Routing**, then **parallelization (sectioning)**, then a drafting step (a **chain**). If a model invents the checks for each request, it becomes **orchestrator-workers**: the subtasks are no longer fixed by the builder.
</details>

**7.** Two searches are independent, and a calculation needs both. What can run in parallel? What changes if the first result might make the second search unnecessary?

<details><summary>Answer</summary>

Both searches can run in parallel, and the calculation waits for both (LLMCompiler-style DAG). If the first result can cancel the second, the steps are no longer independent: you need a decision after the first observation (ReAct-style) or **replanning**.
</details>

**8.** An agent has a 20,000-line tool result, a user's non-negotiable approval requirement, and a long record of prior attempts. What do you mask, what do you keep outside the prompt, and what must stay visible?

<details><summary>Answer</summary>

**Mask** the 20,000-line output in later prompts but keep it retrievable (event log or file). **Keep the prior attempts** in the persistent log and bring in a summary or the relevant parts. The **approval requirement must stay visible, verbatim**, in every model call. Never let it be summarized away (remember the deleted-emails case). Better still, enforce it in code.
</details>

### C. Interview questions

**9.** "Would you build a customer-support bot as a workflow or as an agent?"

<details><summary>Model answer outline</summary>

- List the **decisions** first. Known routes (authenticate, fetch the order, policy checks, approvals for refunds) → **code**. Genuinely uncertain interpretation (what does the customer want, which policy case applies, how to word the reply) → **model**.
- Often a hybrid: routing to known flows plus a bounded tool-using agent inside a flow, with validation and approval gates on writes.
- Choose an agent loop only where the next useful step depends on what is discovered. Workflows are easier to predict, reproduce, and debug.
- Evaluate the **whole** system on representative tickets, including repeated trials.
</details>

**10.** "How do you manage context in a long-running coding agent?"

<details><summary>Model answer outline</summary>

- Keep a persistent **event log** as the record. Treat each prompt as a selected **view** of it.
- Mask old tool outputs (they dominate the context in coding), offload facts to files or memory, compact older turns with a summary that **must** preserve requirements and progress, and use subagents for isolated subtasks. Use progressive disclosure for skills.
- Keep a stable prompt prefix for KV-cache reuse.
- Verify on real tasks that the right information survives. Token savings are not proof of better behavior.
</details>

---

## Week 7: Memory (Lecture 7)

### A. Quick checks

**1.** Three things an agent can lose between sessions, and the matching benefit of memory?

<details><summary>Answer</summary>

**Procedure** → learning from experience. **Knowledge** (facts, preferences) → personalization. **Progress** (goals, completed work) → statefulness. [Part 1](../../lectures/07-agent-memory-architectures.md#part-1-why-agents-need-memory-pdf-pages-8-13)
</details>

**2.** The CoALA memory types: working, episodic, semantic, procedural. One-line definitions?

<details><summary>Answer</summary>

**Working:** what is available now, typically the context window. **Episodic:** what happened (trajectories, past conversations). **Semantic:** what is known (facts, preferences). **Procedural:** how to do something (rules, skills, and in CoALA also the model and agent code). [Part 2](../../lectures/07-agent-memory-architectures.md#part-2-types-of-agent-memory-pdf-pages-14-22)
</details>

**3.** Parametric vs context memory?

<details><summary>Answer</summary>

**Parametric:** encoded in model weights (pretraining, fine-tuning). **Context:** supplied in the current prompt (retrieved facts, skills, conversations). It answers *how* information reaches the model, while episodic, semantic, and procedural describe *what kind* of information it is. Retrieving a memory does **not** change the weights.
</details>

**4.** What three design questions does every memory architecture answer?

<details><summary>Answer</summary>

**What** to store and retrieve; **when** (on-demand agent tools, background workers, events); **how** (files and folders, databases with vector/metadata/BM25 retrieval, knowledge graphs). A vector DB answers only "how". [Foundations](../../lectures/07-agent-memory-architectures.md#foundations-what-when-and-how-pdf-pages-23-29)
</details>

**5.** Mem0's four update operations?

<details><summary>Answer</summary>

**ADD** (insert new), **UPDATE** (revise existing), **DELETE** (remove), **NOOP** (no change). A model compares each extracted candidate with similar stored memories and chooses one. [Mem0](../../lectures/07-agent-memory-architectures.md#mem0-extract-candidates-then-resolve-updates)
</details>

### B. Scenarios

**6.** A user switches from window to aisle seats. Which operation is correct, and what goes wrong with ADD?

<details><summary>Answer</summary>

**UPDATE** the preference. ADD leaves **two "current" facts** that conflict. NOOP keeps the stale one. The historical conversation can remain in the episodic record as evidence. [A correction should not become two current facts](../../lectures/07-agent-memory-architectures.md#practical-extension-a-correction-should-not-become-two-current-facts)
</details>

**7.** After three bookings of morning flights, the assistant stores "the user always prefers morning flights". What is evidence, and what is inference? How do you make it safer?

<details><summary>Answer</summary>

The three bookings are **episodic evidence**. "Always prefers" is a **derived semantic claim**. Alternative explanation: those trips happened to require mornings. Safer: store it as an inference with its provenance and confidence, keep links to the evidence, and confirm with the user or let new evidence revise it. [Reflective memory](../../lectures/07-agent-memory-architectures.md#pattern-3-reflective-memory-consolidation-pdf-pages-50-56)
</details>

**8.** The system retrieves the updated seat preference but still proposes the old seat type. Retrieval or use? And if it proposes the right seat but a tool error stops the booking, what does a task-success score tell you?

<details><summary>Answer</summary>

First case: a **use** failure. Retrieval worked. Second case: task success = fail, but the memory worked. You need the **trace** to separate retrieval success, correct use, and final task success. [Evaluating memory](../../lectures/07-agent-memory-architectures.md#part-4-evaluating-agent-memory-pdf-pages-67-94)
</details>

### C. Interview questions

**9.** "Design the memory system for a personal assistant."

<details><summary>Model answer outline</summary>

- **What:** user facts and preferences (semantic, with provenance and timestamps), episodic logs, task progress (state), reusable procedures (skills).
- **When:** retrieval on demand at request time; background extraction after sessions (a Mem0-style ADD/UPDATE/DELETE/NOOP decision); events for explicit changes.
- **How:** a structured store for profile fields, hybrid search over episodes, files for skills, and a tiered hierarchy (MemGPT-like: working context + recall + archival).
- **Risks:** stale or conflicting facts, unsupported inferences, poisoned procedures, privacy. Knowing ≠ permission to disclose; a true memory can be irrelevant.
- **Evaluation:** retrieval, correct use, and task success measured separately, on realistic long histories with changing preferences.
</details>

**10.** "If we save every conversation, does the agent remember everything?"

<details><summary>Model answer outline</summary>

No. Storage only makes the information available to the *system*. It still has to be **selected and loaded** into working memory at the right time, and then **used** correctly. Each step can fail: not retrieved, retrieved but ignored, retrieved but stale. Verify actual loading (logs of what reached the prompt), not just storage. Case: [a personal agent OS's memory](../../field-notes/personal-agent-os-memory.md) (one contributor's investigation, not a general result).
</details>

---

## Week 8: Multi-agent systems (Lecture 8)

### A. Quick checks

**1.** Four benefits of multiple agents?

<details><summary>Answer</summary>

Parallel execution, specialization, focused context, broader exploration. [What multiple agents can help with](../../lectures/08-multi-agent-systems.md#what-multiple-agents-can-help-with)
</details>

**2.** When should you prefer a single agent?

<details><summary>Answer</summary>

When steps depend heavily on one another, decisions need tightly shared state and context, or one agent already meets the quality, cost, and latency goals. More agents add coordination cost and new failure modes and do not guarantee better results. [When should we use one agent or several?](../../lectures/08-multi-agent-systems.md#when-should-we-use-one-agent-or-several)
</details>

**3.** The four orchestration patterns?

<details><summary>Answer</summary>

**Independent** (work separately, then aggregate), **centralized** (an orchestrator delegates and decides), **decentralized/swarm** (peers coordinate), **hybrid** (an orchestrator plus selected peer links). [Part 2](../../lectures/08-multi-agent-systems.md#part-2-multi-agent-orchestration-patterns-pdf-pages-16-29)
</details>

**4.** Handoff vs agent-as-tool: who owns the next user-facing response?

<details><summary>Answer</summary>

**Handoff:** the receiving specialist owns the interaction from then on. **Agent-as-tool:** the caller keeps ownership; the specialist returns a bounded result for the caller to integrate. A transport protocol such as A2A doesn't change ownership. [Part 3](../../lectures/08-multi-agent-systems.md#handoff-transfer-ownership-of-the-interaction)
</details>

**5.** CooperBench's three coordination breakdowns, with the reported shares?

<details><summary>Answer</summary>

**Expectation** (42%): the agent got an update but acted as if the other agent's work weren't happening. **Commitment** (32%): promises not followed through. **Communication** (26%): useful intentions, questions, or status were never exchanged. [CooperBench](../../lectures/08-multi-agent-systems.md#cooperbench-individual-success-does-not-establish-team-success)
</details>

### B. Scenarios

**6.** One agent runs three log queries concurrently, reads all the results, and chooses the next action. Is that a multi-agent system?

<details><summary>Answer</summary>

No. It is **one agent making parallel tool calls**. Multi-agent means separate agents with their own context and decisions.
</details>

**7.** Agent A tells B "I'm changing the API". B acknowledges but implements against the old API. Which category? What if A promised the change but never made it?

<details><summary>Answer</summary>

First: **expectation** failure (B received a clear update and ignored it). Second: **commitment** failure (A didn't follow through).
</details>

**8.** Every agent in a swarm keeps working on the same failing test, despite separate containers. What is missing? Do more containers help?

<details><summary>Answer</summary>

What's missing is **separable work and explicit task claims**: a ledger or claim mechanism, and failures split so that workers can make distinct contributions. More containers won't help. Revisit task division, claims, and feedback. [Engineering swarm lessons](../../lectures/08-multi-agent-systems.md#lessons-make-progress-observable-and-parallel-work-separable)
</details>

### C. Interview questions

**9.** "When would you use a multi-agent architecture, and what can go wrong?"

<details><summary>Model answer outline</summary>

- Use it when subtasks are separable with limited synchronization, specialized context or tools help, or broad exploration pays off. Compare against a **single-agent baseline** on quality, latency, and total cost.
- Pick the pattern to match the dependencies (independent / centralized / decentralized / hybrid) and the interaction type (handoff vs agent-as-tool).
- Failure taxonomy: **system design** (ignoring roles, repeating steps, missing termination), **inter-agent misalignment** (withholding information, ignoring input, derailment), **task verification** (premature stop, missing or incorrect verification). Plus: agents converge on the same ideas (limited diversity), and colluding reviewers.
- Infrastructure: a task ledger, worktree isolation, explicit ownership, integration tests, and an orchestrator that **re-verifies** instead of trusting reported success.
</details>

**10.** "Two agents edit the same codebase. How do you coordinate them?"

<details><summary>Model answer outline</summary>

**Worktree isolation** prevents interfering with each other's working files but not semantic conflicts. You also need **resource division** (who may edit which module), **role division**, **negotiation** for shared interfaces (such as a module's exports), task claims in a ledger, and an integration point with tests that check *both* features on the merged code. Patch compatibility ≠ correct behavior.
</details>

---

## Month 2 cumulative review

### Part 1: rapid fire (aim for at least 8 of 10)

1. Is a LangGraph app always an agent? Why or why not?
2. Retry vs durable wait: which failure does each address?
3. Sectioning vs voting?
4. Compaction vs observation masking: what's replaced?
5. Why can Reflexion help where plain self-correction hurts?
6. Episodic vs semantic memory for "the user booked aisle seats 3 times" vs "the user prefers aisle seats".
7. What does MemGPT give the model that a plain chatbot lacks?
8. Handoff or agent-as-tool: a lead agent asks a specialist to inspect logs, then writes the final answer itself.
9. Why can the same model score very differently in two harnesses?
10. Name two things durable orchestration does **not** give you.

<details><summary>Answer key (short)</summary>

1. No. It depends on whether code or the model chooses the routes.
2. Retry: an activity failed or timed out. Durable wait: a long timer survives worker restarts.
3. Different aspects in parallel vs several attempts at the same task, combined.
4. Compaction replaces older turns with a summary; masking hides or truncates old tool outputs and keeps the rest.
5. It uses external feedback (from the environment or an evaluator), not just the model's own re-reading.
6. Episodic (event records) vs semantic (a derived fact).
7. Memory-management functions: edit the working context, search recall and archival storage.
8. Agent-as-tool.
9. Tool surface, shell persistence, history handling, stop rules, and prompts all differ.
10. Correctness of the model's answers, and safety of repeated side effects (you still need idempotency), human approval, and quality evaluation.
</details>

### Part 2: 30-minute system-design mock

> **Prompt:** "Design an agent that triages incoming production alerts for an on-call team. It can query metrics and logs, and it can propose scaling actions."

Answer aloud. Cover each of the points below, then compare with the outline.

1. Decisions: what goes in code vs what the model decides
2. Pattern(s)
3. Tools and permissions
4. Context and memory
5. Failure handling
6. Evaluation
7. Safety

<details><summary>Reference outline</summary>

1. **Code:** map the alert type to a skill or runbook, choose the prescribed checks, derive parameters, validate values, require **human approval** before any scaling action, then execute programmatically. **Model:** interpret the evidence and draft a recommendation, **or say that the evidence is insufficient**.
2. Routing (alert type) → parallel checks (sectioning) → model interpretation → approval gate. Optionally a bounded ReAct loop for follow-up queries with a step cap and an evidence-sufficiency rule.
3. Read-only queries run automatically. Writes go through a parameter verifier and approval. Credentials are least privilege.
4. Keep the runbook and the approval rule verbatim in context. Mask large log outputs but keep them retrievable. Optionally keep a memory of past incidents with provenance.
5. Distinguish "no data" from "can't read the data" (permission errors that look like empty results). Use idempotent actions and a stop reason that separates verified completion, exhausted budget, and blocked verification.
6. A replay set of past alerts with human-reviewed outcomes; check evidence-supported recommendations, not just valid parameters; repeated trials; track cost and latency.
7. Logs and alert text are untrusted data (prompt injection). The approver must see the evidence, not only a confident summary.

Related wiki case: [bounded alert investigation](../../field-notes/alert-investigation.md). It is a contributor's firsthand account, not course material. It also reports overconfident recommendations despite valid parameters.
</details>
