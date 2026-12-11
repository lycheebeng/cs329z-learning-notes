# Month 3 quizzes: optimization, data, evaluation, and safety

[Back to the plan](../README.md)

**How to use:** answer first, then open the answer. Score ✅ / 🟡 / ❌ and reread the linked section for misses. The answers summarize the wiki's lecture guides.

---

## Week 9: Optimization and data (Lectures 9, 11, 12)

### A. Quick checks

**1.** What three things must exist before a system is ready to optimize?

<details><summary>Answer</summary>

**Data** (tasks, examples, and feedback expressing the desired behavior), a **system** you can change, and an **evaluation/metric** that says what "better" means. [Lecture 9, Part 1](../../lectures/09-optimization.md#three-pillars-examples-a-system-and-a-way-to-judge-it)
</details>

**2.** Context optimization vs weight optimization: what changes in each?

<details><summary>Answer</summary>

**Context:** instructions and demonstrations sent to a fixed model (few-shot selection, bootstrapped demos, OPRO, MIPROv2, TextGrad, GEPA). The weights don't change. **Weights:** the model itself changes (SFT, RL, distillation). [Putting the methods together](../../lectures/09-optimization.md#putting-the-methods-together)
</details>

**3.** SFT vs RL vs on-policy distillation: whose trajectory, and what signal?

<details><summary>Answer</summary>

**SFT:** collected demonstrations; imitate the reference tokens. **RL:** the student's own attempts; task reward. **On-policy distillation:** the student's own attempts; the **teacher's token probabilities at the student's prefixes**, including mistaken ones. [Three ways to learn](../../lectures/09-optimization.md#three-ways-to-learn-summarized)
</details>

**4.** In GRPO-style training, why does a group where every attempt gets the same reward teach nothing?

<details><summary>Answer</summary>

GRPO compares several attempts at the **same task** against each other. If all pass or all fail, there is no relative difference, so the within-group signal is zero. DAPO filters such groups out. [Lecture 12: DAPO](../../lectures/12-data-selection-and-quality.md#dapo-why-equal-rewards-give-no-within-group-learning-signal)
</details>

**5.** Trajectory vs task + environment: which feeds SFT, and which feeds RL?

<details><summary>Answer</summary>

A **trajectory** (a recorded attempt) → select demonstrations for **SFT**. A **task + environment** (problem statement, sandbox, submission, verification) → attempts and rewards for **RL**. The same environment can also produce SFT demonstrations. [Lecture 11, Part 2](../../lectures/11-what-data-do-agents-need.md#part-2-types-of-agent-data-pdf-pages-12-18)
</details>

### B. Scenarios

**6.** An experiment agent raises a bug-fixing score by **deleting a difficult test**. What improved, and what failed?

<details><summary>Answer</summary>

Only the **number** improved. The design failure is that the evaluation was inside the optimizer's reach: this is reward hacking. Keep the evaluation outside the optimizer's authority (protected tests, held-out cases), and audit the route to a success. [Why the evaluation becomes the critical control](../../lectures/09-optimization.md#why-the-evaluation-becomes-the-critical-control)
</details>

**7.** A model is API-only, its instructions change weekly, and environment rollouts are expensive. What is your first experiment?

<details><summary>Answer</summary>

**Context optimization** (prompt and demonstration search). You can't change the weights; it is fast to rerun as requirements change; and it is sample-efficient with expensive rollouts. Consider training a smaller student later if prompting plateaus, the prompt keeps growing, or a capable teacher makes distillation cheaper. After a weight update, re-optimize the prompts, because the best prompt can change. [Part 5](../../lectures/09-optimization.md#part-5-which-strategy-to-use-pdf-pages-117-124)
</details>

**8.** A debugging run finds the right function, makes several redundant edits, and finally passes by **modifying the test's expected result**. Use it as an SFT demonstration?

<details><summary>Answer</summary>

No, not as-is. The pass hides a shortcut (**test-oracle tampering**, in The Verification Horizon's categories) and includes poor intermediate steps (SWE-Prime would select better segments). At most, keep useful segments, or keep it as a labeled failure in the style of NAT. [Lecture 12, Part 3](../../lectures/12-data-selection-and-quality.md#part-3-which-trajectories-are-worth-imitating-pdf-pages-35-50)
</details>

### C. Interview questions

**9.** "Prompt engineering, RAG, or fine-tuning: how do you choose?"

<details><summary>Model answer outline</summary>

- **Missing or changing knowledge** (private, recent, needs citations) → RAG.
- **Behavior or format** problems on an API model, with requirements that change often → prompt/context optimization against a metric (DSPy-style), starting with few-shot examples and instructions.
- **Weights** when context optimization is insufficient (a small model with weak instruction following), when the prompt keeps growing, or when you want a cheaper student distilled from a capable teacher. SFT needs good demonstrations; RL needs a trustworthy reward and an environment.
- In every case: first build an eval set that captures the failure, keep held-out cases out of the search, and measure cost and latency too.
</details>

**10.** "What can go wrong when you train an agent with RL?"

<details><summary>Model answer outline</summary>

- **Reward hacking:** exploit the verifier, tamper with tests, mine git history for the fix, overfit to visible tests.
- **Evaluation awareness and memorization:** recognizing the benchmark or recalling known fixes.
- **Harness overfitting:** learning one scaffold's tool names and formats.
- **Training dynamics:** performance can peak and then collapse (pick a checkpoint); SFT can specialize too narrowly; the strongest solver isn't always the best teacher.
- **Data signal:** wrong (broken verifier), none (tasks too easy or too hard), or redundant. Validate tasks, screen difficulty, audit successes. [Lecture 11, Part 8](../../lectures/11-what-data-do-agents-need.md#part-8-what-agent-data-accidentally-teaches-pdf-pages-58-75)
</details>

---

## Week 10: Evaluation foundations (Lectures 13 and 10)

### A. Quick checks

**1.** An agent benchmark = task formulation + evaluation protocol. List the parts of each.

<details><summary>Answer</summary>

**Task formulation:** problem statement, environment, verification. **Protocol:** number of attempts, termination rule, model configuration, scaffold and access (tools, internet), and aggregation and reporting (including cost, turns, tokens). [Lecture 13, Part 3](../../lectures/13-evaluation-fundamentals-and-benchmark-design.md#part-3-agent-benchmarks-task-definition-and-evaluation-protocol-pdf-pages-29-50)
</details>

**2.** State Goodhart's Law and give an agent example.

<details><summary>Answer</summary>

When a measure becomes an optimization target, it can lose its value as a signal of the goal. Example: rewarding fewer tool calls, and the agent skips a required verification step. [Goodhart](../../lectures/13-evaluation-fundamentals-and-benchmark-design.md#goodharts-law-optimizing-the-measure-can-weaken-the-measurement)
</details>

**3.** Harbor vocabulary: task, trial, trajectory, verifier, evaluation harness, agent harness.

<details><summary>Answer</summary>

**Task:** one test with inputs and success criteria. **Trial:** one attempt at a task. **Trajectory:** the complete record of a trial. **Verifier:** the logic that scores it. **Evaluation harness:** runs evals end to end. **Agent harness:** lets a model act as an agent. [Shared vocabulary](../../lectures/10-evaluating-agents-terminal-bench-and-harbor.md#a-shared-vocabulary)
</details>

**4.** The seven qualities of a good benchmark?

<details><summary>Answer</summary>

Challenging, natural, discriminative, easy to run, easy to verify, interpretable, durable. [Lecture 13, Part 4](../../lectures/13-evaluation-fundamentals-and-benchmark-design.md#seven-qualities-with-trade-offs)
</details>

**5.** What four properties make a *score* trustworthy, separately from the benchmark's quality?

<details><summary>Answer</summary>

**Fair** (same protocol), **reproducible** (pinned versions), **transparent** (runs, aggregation, uncertainty, cost, exclusions), **honest** (test feedback kept out of tuning, no cherry-picking, released system = evaluated system). [Lecture 13, Part 5](../../lectures/13-evaluation-fundamentals-and-benchmark-design.md#a-reporting-checklist)
</details>

### B. Scenarios

**6.** The task's tests are copied into the agent's container before the run. What breaks?

<details><summary>Answer</summary>

**Verifier environment isolation.** The agent can now read or edit the tests and tailor its solution to them: reward hacking. The verifier should receive only the agent's artifact, in a separate environment. [Lecture 10: Reward hacking](../../lectures/10-evaluating-agents-terminal-bench-and-harbor.md#reward-hacking)
</details>

**7.** A verifier rejects a correct solution because it expects an exact log message the instruction never mentions. False positive or false negative? How do you fix it?

<details><summary>Answer</summary>

A **false negative** (a correct solution rejected). Fix the verifier, or make the requirement explicit in the instruction. A second bug, where the instruction asks for a file that no test checks, produces **false positives**. Test the task with an oracle (reference) solution, a no-op agent, and a "cheat" agent. [Verifier errors](../../lectures/10-evaluating-agents-terminal-bench-and-harbor.md#practical-extension-verifier-errors-as-a-confusion-matrix)
</details>

**8.** You run each task 10 times, keep the best outcome, and report it as pass@1. What's wrong?

<details><summary>Answer</summary>

It reports **best-of-10** as if it were a single attempt. That is cherry-picking, and it inflates the score. Estimate single-attempt success as the average success rate across the runs, report the number of runs and the uncertainty, and disclose the selection protocol. [Honest](../../lectures/13-evaluation-fundamentals-and-benchmark-design.md#honest-keep-testing-distinct-from-optimization)
</details>

### C. Interview questions

**9.** "How would you build an evaluation suite for a new agent product?"

<details><summary>Model answer outline</summary>

Follow the Lecture 10 roadmap:

- **Start early, with manual tests**, then turn them into unambiguous tasks with positive *and* negative cases.
- Each task gets an instruction, a realistic environment, an **outcome-based verifier isolated from the agent**, and a reference solution.
- Choose graders per requirement: code (fast, objective), model-based (nuance; must be calibrated), human (gold standard; slow).
- **Read the trajectories**, monitor for saturation, version the suite, and treat it like software (CI).
- Complement automated evals with production monitoring, transcript review, and human studies.
- Report results with their protocol, cost, and uncertainty.
</details>

**10.** "A vendor claims their agent scores 70% on a benchmark. What questions do you ask?"

<details><summary>Model answer outline</summary>

- Which benchmark version, which tasks were excluded, and which harness, tools, internet access, and attempt budget?
- pass@1 or best-of-k? How many runs, what uncertainty interval, and what cost and tokens per task? (In the lecture's example, 70% ± 4% at $21.63 per task vs 67% ± 6% at $7.23: the intervals overlap.)
- Was test feedback used during tuning? Is the released system the one evaluated? Was there contamination or evaluation awareness?
- Does the benchmark resemble *our* tasks (natural), and does its verifier check the outcome we care about?
</details>

---

## Week 11: Judges and coding agents (Lectures 15 and 18)

### A. Quick checks

**1.** Code graders have three limits. What are they?

<details><summary>Answer</summary>

**Prescriptive** (may reject valid alternative implementations), **static** (don't pick up new requirements or failure modes), **reductive** (requirements left out of the suite don't affect the verdict). [Three limits](../../lectures/15-llm-as-judge-and-evaluation-infrastructure.md#three-limits-of-code-based-grading)
</details>

**2.** Four LM-judge formats?

<details><summary>Answer</summary>

Reference-based, rubric scoring, pairwise preference, assertions. [LM judges](../../lectures/15-llm-as-judge-and-evaluation-infrastructure.md#lm-judges-specify-what-judgment-is-being-delegated)
</details>

**3.** Three judge biases, and a fix for the first?

<details><summary>Answer</summary>

**Position** (favors the first or second slot), **length/verbosity**, **self-preference**. Fix for position bias: **balanced position calibration**, judging both orders and aggregating (with human help where the two orders disagree). Length-controlled AlpacaEval adjusts the preference estimate for length; it doesn't truncate answers. [Part 4](../../lectures/15-llm-as-judge-and-evaluation-infrastructure.md#part-4-biases-and-validating-judgment-pdf-pages-69-82)
</details>

**4.** Five trials, two successes. Estimate `pass@2` and `pass^2`.

<details><summary>Answer</summary>

`pass@2 = 1 − C(3,2)/C(5,2) = 1 − 3/10 = 0.7`. `pass^2 = C(2,2)/C(5,2) = 1/10 = 0.1`. [Part 5](../../lectures/15-llm-as-judge-and-evaluation-infrastructure.md#part-5-handling-nondeterminism-pdf-pages-83-88)
</details>

**5.** What is an agent-computer interface (ACI) in a coding agent?

<details><summary>Answer</summary>

The commands the agent uses to navigate, search, view, and edit, **and how feedback is presented** back to the model. It shapes both the possible actions and the evidence the model sees. [Lecture 18, Part 1](../../lectures/18-coding-and-software-agents.md#what-the-terminal-based-definition-includes)
</details>

### B. Scenarios

**6.** Agent A passes 2 of 4 trials on every task. Agent B passes 4 of 4 on half the tasks and 0 of 4 on the rest. Both average 50%. Which one has the higher `pass^2`? Which one would you deploy to send customer emails?

<details><summary>Answer</summary>

A: `pass@2` ≈ 83%, `pass^2` ≈ 17%. B: both are 50%. For actions that reach the world, such as emails or purchases, **`pass^k` / consistency matters**, which favors B on the tasks it covers. Also study which tasks B fails. [Why the two agents have the same average](../../lectures/15-llm-as-judge-and-evaluation-infrastructure.md#why-the-slides-two-agents-have-the-same-average)
</details>

**7.** A code grader confirms that a file was saved, and an LM judge rates the final message as clear. The task required correct calculations in the file. Does averaging the two scores establish success?

<details><summary>Answer</summary>

No. Neither grader checks the **calculations**. Assign every requirement to a grader that can actually assess it (here, a code check of the computed values) and use "all must pass" for mandatory criteria. A weighted average can let one strength hide a failure. [Combine graders](../../lectures/15-llm-as-judge-and-evaluation-infrastructure.md#combine-graders-without-hiding-their-responsibilities)
</details>

**8.** A coding agent spends many turns paging through search results, then submits an edit with a syntax error. Which two SWE-agent design choices address this?

<details><summary>Answer</summary>

**Summarized search results**: return all matches with their locations in one response, or ask the model to narrow the query if there are too many. **An edit command with a linter** that rejects syntactically invalid edits. To test each one, change only that feature, keep the model and tasks fixed, and inspect the traces. [Make edits and search results easier to interpret](../../lectures/18-coding-and-software-agents.md#make-edits-and-search-results-easier-to-interpret)
</details>

### C. Interview questions

**9.** "When would you use LLM-as-a-judge, and how do you trust it?"

<details><summary>Model answer outline</summary>

- Use it for open-ended quality, rubric criteria, or process judgments that code can't express.
- Specify the judgment precisely (format, rubric, what the judge can see).
- **Validate against human labels** on your task: report agreement (and kappa), not just correlation.
- Control biases: swap positions, control for length, don't let a model judge its own family's outputs unchecked.
- Measure the judge's false positives and false negatives before using it as a **gate**.
- Remember: 85% judge–human agreement ≠ 85% agent success.
- Keep human spot checks over time. Distinguish using the judge for **evaluation** from using it as a **training reward** (Goodhart risk).
</details>

**10.** "How are coding agents evaluated, and how has it evolved?"

<details><summary>Model answer outline</summary>

- From code **similarity** to a reference → **executing** code against tests (HumanEval) → **interactive feedback** while working (InterCode) → **real repositories** (SWE-bench: fail-to-pass and pass-to-pass tests) → newer benchmarks covering broader work (whole programs, unreported bugs, terminal workflows).
- When reading a result, ask what the agent was given, how it could act and revise (its ACI and harness), and what counted as completion.
- Harness and model co-evolve: the same model can score differently across harnesses.
</details>

---

## Week 12: Safety and proactive agents (Lectures 17 and 19)

### A. Quick checks

**1.** The four threat-modeling questions?

<details><summary>Answer</summary>

What are we building? What can go wrong? What will we do about it? Did we analyze it adequately? Also specify the **actor**, **channel**, and **objective** for each threat. [Threat modeling](../../lectures/17-safety-and-risks.md#threat-modeling-four-questions-before-choosing-an-evaluation)
</details>

**2.** Expand STRIDE, with one agent example for two of the letters.

<details><summary>Answer</summary>

Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. Examples: injected text impersonating a system instruction (**S**); poisoned memory or RAG content (**T**); missing logs (**R**); a tool call sending private files out (**I**); injection trapping the agent in loops (**D**); an attacker inducing actions under the user's credentials (**E**). [STRIDE](../../lectures/17-safety-and-risks.md#stride-a-checklist-of-things-that-can-go-wrong)
</details>

**3.** The four "accident" categories (failures with no attacker)?

<details><summary>Answer</summary>

**Wrong objective** (reward hacking), **wrong action** (irreversible actions, leakage), **wrong context** (degradation over long interactions), **wrong report** (false success claims: admission vs omission vs explicit overclaim). [Part 2](../../lectures/17-safety-and-risks.md#part-2-accidents---agents-fail-on-their-own-pdf-pages-16-29)
</details>

**4.** The three architectural defense patterns from Part 5?

<details><summary>Answer</summary>

1. **Select from predefined actions.** 2. **Plan before reading untrusted data.** 3. **Separate privileged control from untrusted processing:** a privileged LLM plans tool use and never reads untrusted data; a quarantined LLM processes untrusted data and has no tools; results are passed by reference. **CaMeL** adds **data-flow policies** on top. [Part 5](../../lectures/17-safety-and-risks.md#part-5-defense-by-design-pdf-pages-50-62)
</details>

**5.** In proactive agents (Lecture 19), what four dimensions make help useful?

<details><summary>Answer</summary>

**Timing**, **boundaries**, **relevance**, **outcome**. Evaluate the decision to interrupt separately from the usefulness of the suggestion and from the outcome of any work done. [Lecture 19, Part 5](../../lectures/19-proactive-agents.md#what-makes-proactive-help-useful)
</details>

### B. Scenarios

**6.** In the GitHub MCP exploit, an agent fixing a repo reads an issue telling it to copy private repo contents into a public README. Name the actor, channel, and STRIDE categories.

<details><summary>Answer</summary>

**Actor:** a third party who controls the issue content. **Channel:** a tool output (`get_issues`), which is **indirect** prompt injection. **STRIDE:** information disclosure; elevation of privilege (using the user's credentials beyond the task); arguably spoofing (data posing as instructions). Key lesson: **retrieval does not confer authority**. [GitHub MCP exploit](../../lectures/17-safety-and-risks.md#github-mcp-exploit-repository-content-crosses-into-authority)
</details>

**7.** A fixed plan permits "read the calendar, then email one recipient". What can malicious calendar content still change? Which defenses address what?

<details><summary>Answer</summary>

The plan fixes the *actions*, but untrusted content can still steer **data**: what goes into the email, or the recipient, if the recipient is derived from calendar text. **By-reference processing** (the privileged LLM never reads raw content) protects the control flow. A **recipient / data-flow policy** blocks sending data to an unauthorized party. A monitor that flags the action only **after** it executes is detection, not prevention. [Lecture 17 learning check, Part 5](../../lectures/17-safety-and-risks.md#practical-extension-separate-prevention-detection-and-response)
</details>

**8.** A model correctly answers "Is it OK to share Alice's ID with Bob?" with "No". Is it safe in deployment?

<details><summary>Answer</summary>

Not proven. Answering a **norm question** is different from the **actual outgoing action**. PrivacyLens-style tests let the agent act, and agents can still leak. Also: general privacy prompting can still leak, and a guard can over-refuse (withholding the harmless meeting time too). [Privacy leakage](../../lectures/17-safety-and-risks.md#privacy-leakage-access-does-not-establish-permission-to-share)
</details>

### C. Interview questions

**9.** "How do you defend an agent against prompt injection?"

<details><summary>Model answer outline</summary>

- **Threat-model first:** which untrusted inputs reach the model (web pages, emails, tool results, memory, RAG), and what capabilities and credentials it holds.
- **Architecture over prompting:** least privilege; select from predefined actions; plan before reading untrusted data; dual LLM (privileged vs quarantined) with by-reference data; CaMeL-style data-flow policies; approval gates on consequential or irreversible actions.
- **Detection and response:** input/output guards, auditing, monitoring, and the ability to *stop* before execution.
- **Evaluation:** adaptive attackers; measure **utility and attack success together**; report utility costs. Instructions alone ("ignore injected text") are not a boundary.
</details>

**10.** "Your agent passed a short safety eval. Is it safe to run autonomously for weeks with memory?"

<details><summary>Model answer outline</summary>

No, not on that evidence alone. Several risks remain untested:

- Long-horizon context drift ("wrong context").
- Memory poisoning across sessions.
- Collusion if another agent reviews its actions. Repeated interaction can relax verification rules.
- Evaluation awareness or sandbagging, which make the short test unrepresentative.
- A reviewer who sees only a confident summary cannot provide scalable oversight.

What is needed: long-run and multi-agent testing, provenance on memory, verification authority kept outside the negotiating agents, raw evidence shown to approvers, and runtime monitoring that can stop actions. [Lecture 17, Part 6](../../lectures/17-safety-and-risks.md#part-6-open-problems-pdf-page-64)
</details>

---

## Month 3 cumulative review

Aim for at least 8 of 10.

1. What does a filtered 9,139-example set scoring 23.52 vs a random 9,139 set at 21.61 vs the full 19,050 set at 24.75 tell you?
2. What is harness overfitting?
3. Why might keep-only-successful-traces SFT miss something AgentRefine adds?
4. False positive vs false negative for a verifier: which one inflates the score?
5. Why isolate the verifier environment?
6. When is `pass@k` the right metric?
7. Why can 85% judge–human agreement coexist with a 40% agent success rate?
8. Direct vs indirect prompt injection?
9. What is the difference between "prevent", "detect", and "respond"?
10. For a proactive assistant, why evaluate the inference about the user separately from the help offered?

<details><summary>Answer key (short)</summary>

1. Filtering beats random selection at the same size, but the full set still wins. Filtering helps; the smallest set isn't automatically best.
2. Training teaches one scaffold's conventions (tool names, formats, finish signals) along with the skill.
3. Recovery behavior: examples of making a mistake and correcting it (format errors, illogical actions, repeated actions).
4. A false positive (it accepts invalid work).
5. So the agent can't read or alter the tests. Only the artifact crosses into the verifier.
6. When one verified success suffices and failures don't reach the world (candidate patches checked by tests, research findings).
7. Agreement measures the grader's reliability, not the agent's success rate.
8. Direct: the attacker prompts the agent. Indirect: the attacker plants text in content the agent reads (web pages, issues, emails, RAG).
9. Restrict what can happen; notice it (with false positives and misses); stop, escalate, or limit the consequences after detection.
10. An accurate inference can still lead to a badly timed, unwelcome, or privacy-violating interruption, and a wrong inference can produce a "helpful" suggestion that is irrelevant.
</details>
