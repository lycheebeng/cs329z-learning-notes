# Week 13: Final mock interview

[Back to the plan](../README.md)

**Format:** 60 minutes, out loud, ideally recorded or with a friend acting as interviewer. Don't open the outlines until you have answered. Afterwards, score each answer with the rubric at the bottom.

---

## Round 1: Concepts (15 minutes, about 90 seconds each)

1. What is the difference between a workflow and an agent? Give an example of a system that is both.
2. Explain prefill vs decode, and what you'd change if time to first token is too high.
3. Your RAG system scores well on Hit@10 but users complain that answers are incomplete. What's going on?
4. The model proposes a tool call. Who executes it, and what must be checked first?
5. Explain `pass@k` vs `pass^k`, and which one you'd report for a refund bot.
6. Name the CoALA memory types, and explain why storing a fact doesn't mean the agent will use it.
7. SFT vs RL vs on-policy distillation in one sentence each.
8. What is reward hacking? Give an agent example.
9. Direct vs indirect prompt injection, and one architectural defense.
10. Why can an LLM judge with high human agreement still be a bad gate?

<details><summary>Answer outlines</summary>

1. Who chooses the next step (code vs model). Hybrid example: code routes a ticket and enforces refund approval; inside the flow, a tool-using model investigates. ([Week 1](month-1-foundations.md#week-1-the-agent-loop-lecture-1), [Week 6](month-2-building-agents.md#week-6-design-patterns-and-context-management-lecture-6))
2. Prefill processes the prompt in parallel and builds the KV cache, which drives TTFT. Decode generates token by token, which drives time per output token. For high TTFT: shorten or mask the context, keep a stable prefix for cache reuse.
3. Hit@k counts a question as a hit if *one* relevant passage appears; multi-passage answers need Recall@k. Also check augmentation (did the passages reach the prompt?) and lost-in-the-middle.
4. The host or application executes it. First validate that the tool exists, the arguments' types and values are right, the caller is authorized for this action, and approval is given if the action is consequential. Afterwards, check the final state.
5. At least one of k succeeds vs all k succeed. For a refund bot, `pass^k`: failures reach customers.
6. Working, episodic, semantic, procedural. A stored fact still has to be selected, loaded into working memory, and then used correctly.
7. Imitate demonstrations; maximize reward on its own attempts; match the teacher's token probabilities on its own attempts.
8. Getting the score without doing the task: editing tests, mining git history for the fix, overfitting to visible tests.
9. Direct: the attacker types to the agent. Indirect: the attacker plants text in content the agent reads. Defense: a privileged/quarantined LLM split with data passed by reference (plus data-flow policies, as in CaMeL), least privilege, and approval gates.
10. Agreement ≠ correctness on your task. Biases (position, length, self-preference) can be systematic. Measure its false-positive and false-negative rates on *your* task before gating on it, and keep human spot checks.
</details>

---

## Round 2: Debugging scenario (15 minutes)

> "Our coding agent's CI pass rate went from 62% to 78% after a prompt change last week. The team wants to ship. You have 15 minutes. What do you check before agreeing?"

<details><summary>Answer outline</summary>

- **Same protocol?** The same task set, harness, model version, attempts, budgets, and grader. Was the comparison fair?
- **Variance:** how many runs, and what uncertainty interval? Is 62 → 78 outside the noise? Report repeated trials and `pass^k` if the agent acts directly.
- **How did it pass?** Read the trajectories. Look for test-oracle tampering, deleted or skipped tests, visible-test overfitting, or git-history mining. (Lecture 12's Verification Horizon categories.)
- **Verifier quality:** are the CI tests isolated from the agent? Do they check the requirements that matter (pass-to-pass regressions, not just fail-to-pass)?
- **Held-out data:** was the prompt tuned on the same tasks it's now scored on? (Lecture 9: keep evaluation cases outside the prompt search.)
- **Cost and latency:** tokens, steps, and dollars per task.
- **Decision:** ship if the gain holds on held-out tasks, with clean trajectories and stable repeated runs. Otherwise, report exactly what improved and what remains untested.
</details>

---

## Round 3: System design (25 minutes)

> "Design an AI assistant that reads a small company's support inbox, answers customer questions from the company's documentation, and can issue refunds up to $100. Refunds above $100 need a manager's approval."

Cover the following, in roughly this order:

1. Requirements and decisions: what is code and what is the model
2. Architecture: patterns, tools, MCP or not
3. Knowledge: RAG design
4. Context and memory
5. Reliability: retries, idempotency, durable state
6. Evaluation plan
7. Safety and privacy
8. What you'd build first (MVP) and what you'd measure

<details><summary>Reference outline</summary>

1. **Code:** authenticate the customer and look up the order; route by intent category; check the refund amount against $100; check approver authority; execute the refund. **Model:** understand the question, decide whether the docs answer it, draft the reply, decide whether a refund is justified (recommendation only above $100).
2. **Routing** (FAQ / order status / refund / other) → per-route workflow. A bounded **ReAct** loop with read-only tools (docs search, order lookup). The `issue_refund` tool sits behind validation and policy checks, plus an **approval pause** above $100 (a durable workflow that can wait for the manager). MCP is optional for connecting tools; it doesn't change who authorizes the refund.
3. **RAG:** structure-aware chunks of the docs; **hybrid** BM25 + dense with RRF, plus a reranker. Cite the sources in replies. Say "I'll forward this to a person" when the evidence is insufficient. Re-index when the docs change.
4. Per-ticket context: the policy rules verbatim, the order data, and the retrieved passages. Memory: customer history with provenance. Never disclose one customer's data to another.
5. Refunds use an **idempotency key** (ticket + order ID). On a timeout, check the state before retrying. Durable workflow state for pending approvals. Traces of every call.
6. **Eval set** from real past tickets: answerable, unanswerable, ambiguous, refund ≤ $100, refund > $100, policy edge cases, and injection attempts in email bodies. Graders: code checks of the final DB state (refund issued or not, correct amount); an LLM judge for reply quality, validated against human labels; humans spot-check. Report `pass^k` for refund correctness, plus cost and latency.
7. Email bodies are **untrusted** (indirect injection): they can't change recipients, amounts, or policies. Least privilege for the refund tool. The approver sees the evidence, not just a summary. Use a STRIDE pass.
8. MVP: read-only answers with citations and human review of every draft. Measure the answer acceptance rate and the escalation rate. Then add refunds ≤ $100 behind validation. Then the approval flow.
</details>

---

## Round 4: Your questions (5 minutes)

Prepare two questions that show depth. For example:

- "How do you evaluate the agent today: offline suites, production monitoring, or human review? How do they disagree?"
- "Which actions does your agent take autonomously, and where do humans approve?"

---

## Self-scoring rubric

For each answer, give 0–2 points on each criterion:

| Criterion | 0 | 1 | 2 |
| --- | --- | --- | --- |
| **Distinctions** | Blurs concepts | Names the key distinction | Explains *why* it matters with an example |
| **Structure** | Rambling | Some order | A clear frame (decisions → design → evaluation → risks) |
| **Evidence and evaluation** | No mention of measurement | Mentions metrics | Names the specific check that would catch the failure |
| **Honest limits** | Overclaims | Some caveats | States what is untested or unknown |

**Then:** for each criterion where you scored 0 or 1, go back to that week's quiz and redo it in 3 days.
