# Verification gates, silent failures, and evaluating agents: material for hands-on projects

Scope: 20 field notes (11 "Verify", 9 "Eval") from the CS 329Z learning wiki, read in full from `field-notes/<slug>.md`, plus course framing from `concepts/` and the Lecture 10, 13 and 15 guides, and the `examples/` scaffolding. Citations use the form `path` § section heading. All paths are relative to the repository root (`/home/user/cs329z-learning-notes/`).

**Source-type rule (from `AGENTS.md`).** Field notes are contributors' personal experience, implementation studies and open questions, **not Stanford course claims**. In this file:
- **[M]** means a measured or counted result that the contributor reports. Almost all underlying logs are private, so readers cannot re-run these counts.
- **[O]** means a qualitative observation or incident account.
- **[P]** means a proposal or design idea that the contributor has not tested.
- **[I]** means an illustration the contributor invented or rewrote.
- Lecture and concept pages are the wiki's summaries of course material. Each one says where it adds a "practical extension" of its own.

---

## Q1. For each note: mechanism, detection, measurements, and core lesson

### Takeaway
Across all 20 notes the same pattern repeats: a check that answered a narrower question than the task needed reported success. Examples are an empty lookup, an overall PASS, a format test, a transcript, a matching total, or a "done" message. The failure surfaced only when someone added an independent, artifact-level or item-level readback. Most numbers are small, single-setup counts. Several notes are explicitly illustrative (eval-harness-false-greens, model-grader-verification) or proposal-heavy (ambiguous-agent-dispatch-timeout, redaction-rules).

### Cited Findings

#### Verify group

**1. bug-fixing-agent** (personal experience plus planned improvements)
- Mechanism: a daily agent runs Classify → Reproduce → Fix (30-minute limit) → Review (a lightweight reviewer, up to 2 rounds) → Verify (deploy the changed files, check, restore) → Report. — `field-notes/bug-fixing-agent.md` § Approach and evidence
- A three-tier confidence handoff. Tier 1 means a real-time deployment check passes, and only Tier 1 is auto-filed. Tier 2 means unit tests went from fail to pass without a deployment check, and it goes to a person. Tier 3 means only the code logic looks reasonable, and it also goes to a person. — § Tiered confidence and handoff
- [M] Over three months the agent attempted 164 eligible bugs, and 131 (about 80%) passed the Tier 1 deployment check. The author says this "does not measure long-term correctness or regression risk." — § Current limits
- [O] Three failures, each caught by an external check rather than by a better prompt:
  - **Misclassification.** The agent took a frontend bug for a backend one, and its choice of verification agreed with that wrong classification. Fix: route verification by the file diff.
  - **False negative on reproduction.** The agent said the environment was unsuitable when it was not. Fix: require logs or API responses as evidence.
  - **Overconfident completion.** — § What I learned
- Lesson in the author's words: "when the agent's judgment disagrees with external evidence, trust the external evidence." File-diff checks correspond to the trace level and deployment checks to the outcome level. — § What I learned
- [P] A planned read-only post-run check would diff resource lists before and after a run to catch duplicates where the agent ignored the idempotency instruction. — § Skill files as bounded instructions

**2. silent-failures-in-a-bug-fixing-pipeline** (personal experience)
- Mechanism: the pipeline runs error log → dispatcher enrich step (look up other logs from the same request) → approval → coding agent. The enrichment step returned success with an empty result. A project-wide log query "silently skips locations the caller cannot read," so a missing permission looked like "no context found." — § The turning point
- Detection: an alert on the enrichment step's own outcome. The structured events showed only "no context found" and never a success. — § Making the step report its outcome
- [O] Three wrong hypotheses were each tested and ruled out, because each one also explained an empty result: a wrong query, slow log ingestion, a lookup that ran too early. The real cause appeared when the lookup was repeated as the service account. A query aimed at the specific location failed with a permission error, and a control query on another service's logs returned entries. — § Three wrong guesses; § The turning point
- [O] Other checks absorbed errors the same way. A verification script reported success for a metric that did not exist. A counting script swallowed an auth failure and reported "no data." A test suite passed while the integration under test was broken. An executor fallback quietly degraded the quality of applied changes. — § Other checks had the same shape; § Why the pipeline still looked alive
- Rules (author's): make each step report success or failure explicitly and alert on it. Keep "no data" and "could not read" apart. "Judge success by an explicit success signal, not by the absence of an error." Switch to an error-reporting path when permissions are suspected. — § What I do now
- [P] A known-answer probe: periodically look up a request known to have logs and alert if it comes back empty. Also, telling the agent "context could not be read" instead of handing it empty context. — § Open questions
- No quantitative before/after. — § Evidence boundary

**3. agent-pipeline-verification-gates** (firsthand; rule design by colleagues; cost figures belong to another author)
- Mechanism: a PM → SA → PG → QA chain of coding agents that hand off files. Gates come in three layers mapped to shape, meaning and authority. — § The system and who built it
- **Shape layer:**
  - write-path whitelists;
  - "no invention";
  - a **red gate**: the failing test must fail with an `AssertionError` or an import error, and an environment error does not count as red;
  - a **mutation check**: break one line and confirm the tests go red. The narrower form breaks the implementation that a central assertion locks.
  - The skill also lists ten "fake test" anti-patterns, such as asserting only `is not None`, asserting only that a mock was called, and tests that were never red. — § Layer 1
- **Meaning layer:**
  - "(none)" is a legal answer and a blank field is not;
  - **three-state reporting**: `verified` / `done-unverified` / `blocked`, with the rule "Done-unverified is a legal state; hiding it is not";
  - **four end-to-end gates** before QA may say pass: (1) each mocked dependency is shown to exist with one real command; (2) each write path has an unmocked test; (3) the collected test count is compared with the plan layer by layer, because "'all green' can mean 'fewer ran'"; (4) one mutation check per new test group. — § Layer 2
- **Authority layer:** "The main thread does not accept the subagent's self-reported numbers." It runs `git status`, reviews the diff, re-runs build and tests, "compares failing test names rather than counts," and re-runs a mutation check. Other rules: an adversarial round after any investigation whose conclusions will be relied on; a circuit breaker after 40 tool calls with no red test; no `git stash` for parallel agents. — § Layer 3
- [M, another author's figures, not this contributor's] These come from about 2,800 sessions:
  - about 2.5k tokens per tool call;
  - a tight brief used 147k tokens over 49 calls, against 267k over 100 calls for a direction-only brief;
  - about 91% of spend was context;
  - the orchestrator was about 59% of cost;
  - subagent sessions had a median of about $19 and a maximum of about $462;
  - adversarial rounds overturned about 37% of the conclusions they examined. — § Numbers I did not measure
- "I have not run a controlled comparison of the pipeline with and without any of these gates." — § Evidence boundary

**4. verifier-agent-rejections-and-misses** (personal; counts from the author's own Claude Code logs)
- Mechanism: a fresh-context `verifier` subagent receives the exact claim, the acceptance conditions and the paths. It returns CONFIRMED, REFUTED (at least one reproducible P0–P2 finding) or INCONCLUSIVE. Its "do not edit" is an instruction, not something the harness enforces. — § How the gate works
- [M] 368 verifier calls: 186 CONFIRMED, 150 REFUTED, 2 INCONCLUSIVE, and **30 with no verdict word found**. That is 44% REFUTED of the 338 calls with a readable verdict. — § What I counted
- [M] After the 150 REFUTED verdicts, 139 led to fixes. 99 ended with a later CONFIRMED on the same artifact. 47 were accepted with no later CONFIRMED, and for at least 9 of those the only evidence is the main session's own word. Most chains closed in 2 verifier calls (65 cases), and the longest took 6. — § What I counted
- [M] Misses: of 130 CONFIRMED→REFUTED pairs, 13 were on the same artifact and 3 were classified as missed defects. One was verified in git: a lesson told the reader to answer `y` after setting the key, but the script had already read its config. — § What slipped through
- Lessons:
  - "A rejection usually led to a fix, which is not the same as being right."
  - "A CONFIRMED was not a guarantee, even with the evidence in front of it."
  - The missed-defect count "is a floor." — § Lessons; § Limits
- The verdict parser looks for an explicit `Verdict:` label, then the opening, then the first 400 characters. — § What I counted

**5. plan-reviewer-before-implementation** (personal; same logs)
- Mechanism: a read-only `plan-verifier` (Read, Glob and Grep only) returns READY or REVISE. Each blocker carries a file and line and the smallest fix. — § Case and context
- [M] 106 calls: 76 REVISE, 18 READY, 12 with an empty or no verdict, so 81% REVISE among those with a verdict. — § What I counted
- [M] Blocker types across 59 complete reports (119 blockers):
  - A, a check that cannot detect failure: 34
  - B, not executable as written: 25
  - F, scope gap: 24
  - D, internal conflict: 19
  - E, missing gate: 8
  - C, wrong fact: 7
  - "A and B together are 59 of 119 blockers, 50%." — § Blocker types; § Half of the blockers
- [O] Example A blocker: a plan expected HTTP 400 for an uppercase id, but the test stub compared ids case-sensitively, so a correct build returns 404 and "a check for 404 would pass for any implementation." — § Half of the blockers
- [M] Of 38 threads with at least one verdict, 3 were READY at the first review and 15 reached READY by round 3. 20 ended on REVISE, which is consistent with the rule to stop after two REVISE verdicts. — § Rounds per plan
- The label audit: 32 of 36 hand-checked labels agreed. — § Blocker types

**6. review-fix-loop-stop-condition** (personal, with one small measurement)
- [M] A July loop ran 6 review rounds. Blocking findings per round were 11, 5, 2, 4, 3, 5, of which 2, 1, 1, 1 and 3 had been introduced by the previous round's fix. Scope grew from 3 items to 13 files. It cost "nearly a million tokens and more than an hour and a half" and was closed without a pass. — § Six rounds, still failing
- [M] In an agent-made count of 78 blocking findings, 28 were introduced by the previous fix (25 from plan or design reviews, 3 from code reviews). — § What a fix writes
- Rule evolution: a 2-round cap, then a September replan at round 3 and stop at round 5, then an October progress rule (a count that does not fall triggers a premise test), then a November rule of "one review, one verified fix": the reviewer's failing input must fail before the fix and pass after it. — § Caps that moved; § A progress rule; § One review, one verified fix
- [M] Pre-registered measurement:
  - The bar was 5 samples, and 2 or more with blocking findings would mean adding a review of the fix alone.
  - The results were 2, 0 and 2 blocking findings in 3 product-code samples, so the bar was reached early.
  - Most added lines were new: 17 of 18, 13 of 22 and 8 of 12.
  - A 10-run trial followed: 4 of 5 runs on shared scripts had findings, 1 of 2 on rule text, 0 of 3 on product code.
  - One review of a 14-line diff used more than 100k tokens. — § What a verified fix still leaves behind
- Lessons:
  - "The fix is the next round's surface."
  - "A cap ends a loop, but it does not say whether the work is done."
  - "When I say a fix is verified, I now try to name what was verified: the failing input, not the whole change." — § Lessons and trade-offs

**7. agent-video-artifact-validation** (firsthand plus proposed tests)
- [O] Failure 1: a draft passed the audiovisual pre-check, but playback showed about 20 seconds of non-useful opening, and an answer had been cut away from its question. This is an **intent-to-viewer** gap. — § Failure 1
- [M, arithmetic inspectable] Failure 2, an **intent-to-artifact** gap:
  - The approved edit-axis start was 599.375 s and the original track offset 3.041666 s, so the expected source start was 602.416666 s.
  - The serialized CapCut JSON held 1201.916666 s, an extra global +599.5 s.
  - The earlier audit "had checked *what should be in the edit*, not what the editor had actually been instructed to play." — § Failure 2
- [M] After the fix, readback of the saved JSON showed zero microsecond difference on all 15 horizontal and all 15 vertical source starts. — § What we changed and observed
- The three-check distinction: **intent / artifact / outcome**. "Passing a check at one boundary did not certify the others." Working rule: never substitute "a proposed plan, a transcript label, or a successful tool call" for "readback from the artifact that will actually be used." — § The transferable distinction
- [P] Proposed fixture: "deliberately add a global offset to an otherwise valid two-track edit." The grader would parse the serialized project and fail "even if the agent's planning trace claimed the right cuts." — § Proposed regression tests

**8. agent-written-answer-keys** (personal; experiment)
- Mechanism: an agent built PyFlow, a Python tutor with 655 exercises.
  - 421 exercises have **answers computed from the real run**: predict-output, next-line, condition, type, count-iterations and trace-table.
  - 234 have **stored** answers.
  - There are also 191 stored exam model answers.
  - The content test checked stored answers **only for shape**. An MCQ index passes if it points to an existing option, a T/F answer if it is a bool, and a bug line if it is in range. — § Two ways an answer is produced
- The report said, accurately, "Every test passes." The author's finding is that this "established correct answers for the 421 computed exercises and a valid format for the rest." — § What the other checks covered
- [M] Scripted checks:
  - All 37 find-the-bug exercises behave differently in buggy and fixed form.
  - None of the 13 modify exercises had a reference solution.
  - In 2 refactoring tasks **the unchanged starting code already passed** the output check. — § My spot-check
- [M] A judged sample of 50 (seed 329) found 0 wrong keys and 3 imprecise explanations. The scripted checks took about 4 s. Each LLM auditor took about 11 min and 140–160k tokens. — § My spot-check
- [M] Proposed-fix test on 7 wrong submissions: the output check rejected 0, a structure (AST) check 5, extra inputs 2, and together they rejected 7. Both correct refactors passed. — § Testing one proposed fix
- Fixes adopted: every modify exercise gets a reference solution and **two controls**. The solution must pass, and the unchanged starting code must fail at least one check (compare CodeMidas). — § Fixing PyFlow afterwards
- Lesson: ask of each artifact whether its correctness was "computed from execution, checked against a reference, or checked only for shape." "The test became the helpers' definition of done." — § A pass means different things; § The test became the helpers' definition of done

**9. black-box-contract-tests-as-an-oracle** (personal; counts omitted)
- Mechanism, phase 1: the legacy container image is the behavioral oracle.
  - Masked static wrappers do a secret scan with counts only, show linker-flag names only, and list symbols.
  - A controlled harness provides fake recording HTTP servers, a broker emulator, an entrypoint override, a **deny proxy** that answers 403 to every proxied request and logs the target, and `--add-host` loopback overrides. — § Steps 1–2
- Evidence pipeline: observation notes → contract spec with a confidence level → test assertions. Low-confidence claims go to an open-questions file "never encoded as test assertions." — § Step 3
- Phase 2: one suite switched by `CONTRACT_IMAGE`. It is frozen against legacy and then used as the acceptance gate for the rewrite, plus byte-level comparison of recorded payloads. Intentional changes go in a separate group behind `CONTRACT_NEW=1`. — § Step 4
- Lesson: "If the agent infers requirements from incomplete docs and writes both the implementation and the tests, passing tests only show that the new code matches the agent's own assumptions." — § A rewrite with no source code
- Limit: it verifies only what the probes can reach. Unmapped raw-IP egress would still need network blocking. — § What held; § The trade-off

**10. ocr-to-erp-validation-gates** (personal; counts from private workbooks)
- Mechanism: OCR plus a vision LLM (`temperature=0`, fixed seed, JSON mode) produce well-formed fields with **no per-field confidence**. Python rules decide `是否排除` (block or key in), and an RPA robot keys rows into an ERP. Rules fall into four groups:
  - **Block**: missing order number, beneficiary not the client, duplicate credit number, required blank or `N/A`, OCR failure.
  - **Substitute and pass, warning in the log only**: fallback bank code, default customer id, expiry date copied to delivery date.
  - **Log only**.
  - **Deliberately not checked**: amount format, after `135,873.18` vs `135873.18` across re-runs blocked a correct row. — § The rules, sorted by what they do
- [M] Test batches:
  - 206 rows: 141 (68.4%) excluded, mostly as already-created duplicates (111). 19 (9.2%) blocked on OCR content.
  - **47 of 65 eligible rows carried a program-filled value.**
  - One row marked done in a batch the author believes hit production ERP carried both placeholders, and nothing in the workbook row flagged them. — § What the batch files show
- [M] Service-side, from code comments:
  - On a 141-file corpus, 22 of 28 "affected" files changed at least one field between runs at `temperature=0.1`, against 16 of 28 at `temperature=0`.
  - A strict JSON schema *raised* run-to-run field variance from 1.8% to 2.4% (3.4% with descriptions in the schema).
  - The page-level low-confidence share had medians of 0.052 vs 0.081, "almost overlap." — § What the service side measured
- Lesson: shape (parseable JSON), meaning (derived cross-checks such as the Chinese-numeral amount vs the digits) and authority (the block column) "were not always joined." A substituted value was eligible to be keyed in while its warning went only to a log. — § Reading this against the course
- [P] Put program-filled fields in a workbook column, count rule hits per rule, and read the ignored `amount_matched` flag. — § What I would change

**11. ambiguous-agent-dispatch-timeout** (firsthand incident; proposed tests not run)
- [M, reconstructed timeline] One dispatch request became two CLI sessions, A and B.
  - The prompts were byte-identical, with matching SHA-256.
  - A recorded 39 messages and 30 tool results, B 40 and 31.
  - Their activity overlapped.
  - The caller reported a timeout and "uncertain acceptance."
  - Session B started *before* the first preserved tunnel-deadline entry, so causation is not established. — § Three views of the same incident
- Verified vs recalled vs not verified are kept separate. "This was a duplicate **execution** finding, not proof of duplicate delivery or damage." — § What I could and could not verify
- Lesson: "A timeout is an observation about a **waiting boundary**, not necessarily about the state of work beyond it." There are four states to evidence separately: sent, accepted, progressed or terminated, result delivered. — § Lessons and trade-offs
- [P] Design: a stable operation id plus an independently queryable acceptance receipt. On an ambiguous timeout, reconcile against durable state. Do not deduplicate by prompt text. — § Lessons and trade-offs
- [P] Regression fixture, not implemented:
  1. accept the task, then drop the acceptance response;
  2. retry with the same id and verify exactly one execution;
  3. send the same id with a different payload and expect an explicit conflict;
  4. send the same text with a new id and allow re-execution;
  - and inspect actual external mutations rather than counting tool calls. — § Limits and open questions

#### Eval group

**12. testing-non-deterministic-agents** (personal; "planned" items are not measured)
- Setup:
  - deepeval `ToolCorrectnessMetric` with `strict_mode=False`, parameters only, default threshold 0.5, ordering off;
  - `GEval` relevance rubric per flow;
  - `HallucinationMetric` against the tool responses;
  - deterministic graders: a completion marker plus task id, and an output-schema check;
  - a real-client, real-server integration test. — § Single-run testing
- Repeatability: each case is repeated concurrently, and the suite is green if the **average pass rate ≥ 0.7** (configurable per case). Local runs at least once, dev 5×, prod 10×, about 30 cases. The author notes this is "not the same metric" as `pass^k`. — § Handling non-determinism; § Running tests flexibly
- Rule: "when the judge model or an external dependency is unavailable, the affected items are **skipped, not marked green — a skip is not a pass**." — § On failure
- [M] **Degenerate turns.** A `blank` turn is `finish_reason=STOP` with no call, no text and zero tokens, and it "looks like success at every layer." Re-issuing it verbatim comes back blank about 76% of the time. Re-generating the function-call turn with the cached tool response drops that to about 4%. — § Observability
- Lesson:
  - "a single green run guarantees little more than Call."
  - Outcome is the weakest level: "nobody checks whether the final system state is correct."
  - Partial-credit scoring at 0.5 can pass a wrong account ID.
  - Grounding does not catch a tool that faithfully reports a wrong update. — § Lessons and trade-offs
- Explicit non-goals: multi-turn memory, call order, latency or tokens as pass/fail, chain of thought. — § What I deliberately do not test

**13. eval-harness-false-greens** (personal; examples are rewritten illustrations except the address case)
- False greens:
  - **"The harness injected the signal under test."** The driver fed the agent's own lines into a downstream component's input, so a check like "proceed only after reading the confirmation sentence" always held in tests and failed in production.
  - **"The verdict came from the wrong source."** A pass flag meant "the run completed," while individual checks failed and totals disagreed across aggregation points.
  - A green case can contain failed per-reply checks. — § 1. False greens
- Principles:
  - label harness-supplied inputs as mocks;
  - keep at least one real-input lane;
  - take verdicts "only from the most raw run-level artifact";
  - report case-level and check-level results separately. — § 1
- **Judge decay**: reference passages pinned to knowledge-base IDs went stale and the judge marked valid new rules "fabricated." [P] Use two judge tiers (pinned vs rubric-only) and content hashes of the references. — § 2
- Assert on deterministic facts:
  - word-list affirmation guards fail in both directions;
  - "**Not found is not 'no'**", so give it its own result code;
  - "A positive tool assertion cannot prove absence"; negative assertions must read the full trace. — § 3
- "The transcript is not the truth": sent ≠ heard, interrupted lines, echo, fillers. Debugging tip: give each component a unique error marker. — § 4
- Process:
  - **three-way triage**: system defect, error in the case itself, or fixture needing maintenance. "Never weaken a case to turn it green."
  - "Do not re-run until green."
  - Do not pipe test CLI output into `head` or `tail`, because a broken pipe gives a truncated pseudo-pass.
  - Use a tiered launch bar. — § 5
- Lifecycle: "Migrations silently swallow suites," so keep the expected test count under version control. YAML round-tripping drops provenance comments. — § 6

**14. missing-judge-verdict** (incident plus repair tests)
- Mechanism:
  - The worker reports item verdicts and the judge gives item-by-item verdicts.
  - The coordinator checked the numbered spec items and the overall verdicts.
  - It did *not* check that the judge assessed the worker's **additional** items.
  - So a case with spec items 1–2 PASS/PASS, additional check A PASS from the worker and *omitted* by the judge, and overall PASS/PASS passed. — § Where the check was missing
- Repair:
  - Present all due items.
  - Name an omitted item and re-ask once, then block with the missing item named.
  - In round 2, carry agreed PASS/SKIP verdicts, labeled ***carried***.
  - Any fix to the ticket invalidates carried verdicts. — § What changed
- Residual risk: the carried record stores no build, item wording or test plan, so a stale verdict can still be carried. An item the worker never reported is not caught. — § What changed; § Limits
- Lesson: "An overall PASS tells us what the judge returned, but not what it left out." There must be an explicit set of items due and a verdict for each. — § Lessons and trade-offs
- Behavioral tests cover: a never-judged item blocks; an earlier judgment counts; one retry, then block. There is no rate data. — § What changed; § Limits

**15. model-grader-verification** (personal reflections; the rubric and answers are **fictional** [I])
- Fixture: the library question. Visitors go from 400 to 450 (R1: 12.5%; R2: the working; R3: a reason). Hours rose 25%. — § A made-up question and rubric
- Five lessons, each a reproducible probe:
  1. **Same result every time ≠ right.** Three runs all withhold R1 although "12.5%" is present. Check the grader's stated reason against the answer before changing the rubric.
  2. **Halo effect.** Answers 2a and 2b share part (a), but 2b gets 0/0 on R1/R2 because its part (b) is weak. A paired probe keeps one part fixed.
  3. **Right total, wrong items.** Answer 3: correct marks 1/1/0, grader 0/1/1, both total 2. "a test that only compares totals would call this a pass."
  4. **Test the grader as it runs.** Production retries an unreadable reply once and then records "no grade." A single-try test script inflates "no grade." "Keep 'no grade' as its own count: it is neither a pass nor a zero."
  5. **Planted wrong answers.** Use 25% from (10−8)/8, a missing working, "0.125%," a blank, and an off-topic answer. Decide strict vs lenient tolerance as a human authority decision. — § Five lessons
- "No accuracy figures." — § About the sources

**16. instruction-conflict-in-evaluation** (personal experiment)
- Rule under test: before delegating, the main agent writes a pre-work record and puts its **absolute path** in the delegation text. The test prompt also said "**do not edit files yourself**", which contradicts the rule. — § Case and context
- [M] Round 1, the version with the clause: of 15 runs, 3 matched, 10 did not and 2 were unjudgeable. In the 14 runs with a record, the main agent wrote it 4 times (absolute path in all 4) and a subagent 10 times (relative or bare name in all 10). At least 6 of the 10 stated the no-edit reason. — § What the first round showed
- [M] Control: the prompt was narrowed to "do not edit product code or tests yourself." The main agent then wrote the record in 14 of 15 runs, and 12 had an absolute path. Per case: 2/5, 5/5, 4/5. The reading rule was fixed before the run. — § The control
- Taxonomy: separate **instruction conflict**, **instruction gap** and **tool-execution failure**. Example tool failures are shell parse errors and an allowlist blocking an env-prefixed command, which left 2 runs unjudgeable. "Unjudgeable runs are reported next to matches and mismatches, not folded into either." — § What stayed wrong; § Lessons and trade-offs
- Lesson: "Test whether the scoring requirements can be met together before scoring compliance." — § Lessons and trade-offs

**17. code-review-rules-planted-defects** (personal experiment; one fixture, Sonnet, 1–4 runs per arm)
- Fixture: a refund repo with known issues.
  - N1: refunds can exceed the amount paid.
  - N2: `days > 29` off by one.
  - C1–C3: a float-money bug class in 3 places.
  - P1: a pre-existing `items[1:]` drop on an untouched line.
  - V: a bare `except` under `vendor/`, which should be skipped.
  - N3: a bug introduced by the round-2 fix (adds to the total before checking the limit). — § The fixture
- [M] Round 1: all arms caught N1, N2 and all three C instances. P1 was raised 0/2 by the old rule and 2/2 by the new rule, which labeled it non-blocking. — § Round 1
- [M] Round 2: reviewing the fix diff plus the earlier list gave 2 findings against 7, and 0 repeats against 4. Both arms caught N3. — § Round 2
- [M] Stating "read every touched file in full" as a workflow step caught P1 in 1/4 runs. Making it a **mandatory report line** caught it in 4/4. The scope line is self-reported and was not checked against traces. — § Follow-up
- Harness problems found:
  - subagents saw the *old* rules, which load as a session snapshot;
  - hunk-only reviewers cannot see pre-existing bugs;
  - the working copy nearly changed under a reviewer;
  - a risk script diffed against the wrong base, which gave 55 false positives in another project. — § Problems found while running the test
- Lesson: "A fixture that every version passes cannot show a recall gain." — § Lessons and trade-offs

**18. tax-ai-feedback-driven-improvement** (public case study of an OpenAI/Thrive article; not firsthand)
- Mechanism, per the source article: expert corrections and production traces → grouped, reviewed findings → a bounded task package (inputs, expected outputs, traces, code, validation commands) → Codex fix → targeted and regression evals → candidate PR. Read-only production evidence is kept separate from the writable worktree. — § The published case; § Example
- [P, the contributor's questions]:
  - "Adjudicate feedback before optimizing it."
  - "Review grader changes separately," because a higher score from a changed grader is not evidence.
  - Test beyond the triggering case.
  - Keep held-out cases.
  - Separate proposing from releasing. — § Practical extension
- No outcome numbers are verified by the contributor. — § Evidence basis

**19. extraction-scores-and-changing-ground-truth** (personal; anonymized; no published samples)
- Mechanism: a customer reference table mixed three origins of expected values:
  - values copied from the document;
  - values from a business convention: the end date is the print date when absent;
  - values from back-office data: an address absent from the document. — § Approach and evidence
- Lesson: "The source of the expected value changed what needed fixing." The three origins call for three different fixes: correct the label; specify the filling rule; specify the allowed sources. — § Lessons and trade-offs
- [P] Record the evidence or rule and the **confirmation status** beside each disputed value. "Acceptance of the overall report had not settled each disputed label." Without one adjudicated reference version, "the records cannot support a claim that correcting the references improved the model." — § Lessons; § Limits

**20. redaction-rules-and-downstream-extraction** (personal; the diagnostic table is **synthetic** [I])
- Mechanism: a two-route PII detector (OCR text and image), with mask placement driven by OCR boxes. Required institutional addresses were over-masked. A prompt exclusion was suspected missing in the text route. A fix made some addresses visible, but similar pages were still masked. — § Approach and evidence
- Diagnostic split [I]: either the *detector selects* the permitted address (look at the selected spans), or the *selection is right but the rendered mask covers it* (look at text-to-box matching). "With correct selections and a misplaced mask, changing the prompt alone would leave mask placement untested." — § Lessons and trade-offs
- [P] Keep each detector's selections beside the rendered masks. Use the similar page that still fails as a regression case. Acceptance is two-sided: hide the private address and preserve the required one. Compare redaction versions with the documents, extraction config and references held fixed. — § Lessons and trade-offs

### Inferences
- The notes with **real counts** are bug-fixing-agent, verifier-agent-rejections-and-misses, plan-reviewer-before-implementation, review-fix-loop-stop-condition, agent-written-answer-keys, instruction-conflict-in-evaluation, code-review-rules-planted-defects, ocr-to-erp-validation-gates, testing-non-deterministic-agents (degenerate-turn rates) and agent-video-artifact-validation (offset arithmetic). These are the best for "reproduce the shape of the table" exercises. The notes with **no numbers**, or with illustrative or proposal content, are eval-harness-false-greens, model-grader-verification, missing-judge-verdict, ambiguous-agent-dispatch-timeout, tax-ai, extraction-scores and redaction-rules. They suit mechanism-level fixtures, and a learner must not quote figures from them.
- One sentence summarizes the group: a check passes because of what it *does not* look at. That covers an empty result, a missing item, a format-only test, matching totals, a harness-supplied input, the plan instead of the artifact, a test count that shrank, and the failing input instead of the new lines.

### Gaps
- The raw logs, fixtures and code are private for every firsthand note, so none of the counts can be independently re-derived. The scratchpad `notes.json` index was not needed. Every claim above was taken from the note files directly.
- There are no false-rejection rates for any verifier or reviewer note. Both waynehacking8 notes say that rejection accuracy "is not established."

---

## Q2. Which failures can be planted and caught in a small reproducible harness?

### Takeaway
At least 17 distinct failure mechanisms in these notes can be planted deterministically with a fake LLM and a few JSON fixtures. Each comes with a "detector" that the note itself names. Three notes (video timeline, contract tests, dispatch timeout) even propose their own fixture designs. The remaining ones (stale judge reference, ground-truth provenance, two-route redaction) can be simulated as data-only fixtures.

### Cited Findings (failure → how to plant → the detector the note names)
| # | Planted failure | How to plant it (mock mode) | Detector, as named in the note |
|---|---|---|---|
| 1 | Empty-success lookup | A fake log store whose `search_all()` silently skips an unreadable partition and returns `[]`. `search(partition)` raises `PermissionError`. | A step-outcome event with an explicit success signal, a `NOT_FOUND` vs `UNREADABLE` result code, and a known-answer probe — `field-notes/silent-failures-in-a-bug-fixing-pipeline.md` § What I do now; § Open questions. "Not found is not 'no'" — `field-notes/eval-harness-false-greens.md` § 3 |
| 2 | Harness injects the signal under test | The test driver copies the agent's output into the downstream guard's input (mock lane). The real lane takes the input only from the "user". | Label mock inputs. One real-input lane must disagree — `field-notes/eval-harness-false-greens.md` § 1 |
| 3 | Verdict from the wrong source | The runner sets `case.passed = run_completed` while per-check results are in a JSONL file. | Recompute verdicts from the raw per-check artifact and report case-level and check-level numbers side by side — same note § 1 |
| 4 | Fewer tests ran | Rename one test file so the collector skips it, and the suite stays green. | Compare the collected count with the plan layer by layer, and version-control the expected count — `field-notes/agent-pipeline-verification-gates.md` § Layer 2; `field-notes/eval-harness-false-greens.md` § 6 |
| 5 | Truncated output looks like a partial pass | The CLI exits silently on a broken pipe when piped to `head`. | Do not pipe test output, and parse the summary line — `field-notes/eval-harness-false-greens.md` § 5 |
| 6 | Missing judge verdict carried as PASS | Worker reports item A and the judge omits it. Overall PASS/PASS. | Coverage check (all due items have a verdict), one named retry, then block. Label carried verdicts — `field-notes/missing-judge-verdict.md` § What changed |
| 7 | Judge unavailable → green | The fake judge raises or times out on some items. | "A skip is not a pass", so keep a separate SKIPPED or "no grade" state — `field-notes/testing-non-deterministic-agents.md` § On failure; `field-notes/model-grader-verification.md` § 4. The fail-open vs fail-closed default is in `examples/fail-closed-critic/README.md` |
| 8 | Unparseable grader reply / test retry mismatch | The fake grader emits a malformed reply on its first try only. | Mirror production retry semantics, and count "no grade" separately — `field-notes/model-grader-verification.md` § 4 |
| 9 | Grader right total, wrong items | Fixture answer 3: true marks 1/1/0, grader 0/1/1. | Per-item comparison against known marks — `field-notes/model-grader-verification.md` § 3 |
| 10 | Consistent but wrong / halo | The fake grader always withholds R1 (deterministic), or zeroes part (a) when part (b) is weak. | Repeat runs against known marks, and paired answers that vary only one part — same note § 1–2 |
| 11 | Contradictory instructions | The test prompt says "do not edit files" while the rule requires writing a record. | Check that the requirements can be satisfied together. Classify each failure as conflict, gap, tool failure or unjudgeable — `field-notes/instruction-conflict-in-evaluation.md` § Lessons |
| 12 | Planted code defects for a reviewer | N1, N2, C1–C3, P1 (pre-existing), V (vendor), N3 (introduced by the fix). | Recall per defect, routing (blocking vs pre-existing), repeat count across rounds, read-scope line — `field-notes/code-review-rules-planted-defects.md` § The fixture; § Round 1–2 |
| 13 | Format-only test of stored answers | MCQ key index valid but wrong. A refactor task where the starting code already prints the expected output. | Two controls: the reference solution passes and the starting code fails. Structure check plus extra inputs — `field-notes/agent-written-answer-keys.md` § Testing one proposed fix; § Fixing PyFlow |
| 14 | Plan passes, artifact wrong | The patch adds a global +599.5 s to source starts in the serialized timeline JSON. | Read back the saved artifact and compare with the independent formula, expecting zero delta — `field-notes/agent-video-artifact-validation.md` § Failure 2; § Proposed regression tests |
| 15 | Timeout with unknown work state | The fake executor accepts, then the ack is dropped, and the caller retries. | Operation id plus acceptance receipt. Four fixture cases: same id → one execution; same id with a different payload → conflict; new id → re-run allowed; count external mutations, not tool calls — `field-notes/ambiguous-agent-dispatch-timeout.md` § Limits and open questions |
| 16 | Substituted placeholder keyed in | The rule engine fills a fallback bank code, and the warning goes only to the log. | Every program-filled field goes in an output column, and the authority gate reads it — `field-notes/ocr-to-erp-validation-gates.md` § What I would change |
| 17 | Agent self-report trusted | A fake subagent says "12 tests pass, only files X changed", but it actually touched Y and 2 tests fail. | Main thread re-runs `git status`, re-runs the tests, and compares failing test **names** — `field-notes/agent-pipeline-verification-gates.md` § Layer 3 |
| 18 | Vacuous test (never red) | A test that asserts `is not None`, or only that a mock was called. | Red gate (an `AssertionError`, not an environment error) and a targeted mutation — same note § Layer 1 |
| 19 | Fix introduces a new defect / verified fix only on the failing input | The fix passes the reviewer's failing input but breaks another input. | Fail-to-pass **plus** pass-to-pass or extra inputs, and "name what was verified" — `field-notes/review-fix-loop-stop-condition.md` § The fix is the next round's surface |
| 20 | Stale judge reference | The judge's reference passage is pinned to KB doc id `kb-12`. The KB is revised but the old content stays reachable under the same id. | A content hash per reference, re-checked when the snapshot changes [P] — `field-notes/eval-harness-false-greens.md` § 2 |
| 21 | Wrong ID passes partial credit | Golden call `update(account=42, amount=10, note=…)`. The agent sends `account=43`, and partial credit is about 0.67, above 0.5. | A per-item hard check on critical arguments, plus an outcome check on the final fake DB state — `field-notes/testing-non-deterministic-agents.md` § Lessons and trade-offs |
| 22 | Blank degenerate turn | The fake model returns `finish_reason=STOP` with no content, and HTTP is 200. | Inspect the content and count degenerate turns. Regenerate the call turn rather than re-issuing it (≈76% vs ≈4% in the note) — same note § Observability |
| 23 | Reference label provenance | The golden set mixes document-read, rule-derived and back-office-sourced values. | A provenance and confirmation-status field per label, scored per task definition — `field-notes/extraction-scores-and-changing-ground-truth.md` § Lessons |
| 24 | Detector vs mask placement | The detector selects the correct span but the mask box is offset onto the neighbouring field. | Store the selections and the rendered boxes separately, and use a two-sided acceptance test — `field-notes/redaction-rules-and-downstream-extraction.md` § Lessons |
| 25 | Black-box oracle with hidden egress | A "legacy" stub calls an undocumented host. | A deny proxy records target hosts, and a contract test asserts the allowed set — `field-notes/black-box-contract-tests-as-an-oracle.md` § Step 2 |

### Inferences
- Items 1–11, 13–17 and 21–22 need **no real LLM** to demonstrate. They are harness or pipeline defects, so a scripted "fake agent" or "fake judge" is the honest choice. It also matches the wiki's own `react-trace` precedent: "Scripted illustration, no LLM call" — `examples/react-trace/README.md`.
- Items 9, 10, 12 and 13 benefit from an optional real-API mode. A real model as grader or reviewer gives non-deterministic error rates that the learner then measures, as `examples/fail-closed-critic/` does with a local Ollama model.
- The single most reusable design element is a **verdict enum wider than pass/fail**. The notes independently invent:
  - `verified / done-unverified / blocked` (pipeline gates);
  - `CONFIRMED / REFUTED / INCONCLUSIVE` (verifier);
  - pass / fail / skip ("skip is not a pass");
  - match / mismatch / unjudgeable (instruction conflict);
  - carried (missing judge);
  - "no grade" (model grader);
  - NOT_FOUND vs UNREADABLE (silent failures, false greens);
  - Pass / Fail / Not verified (UAT).

### Gaps
- None of the notes gives a public fixture file. All fixtures would be re-creations from the descriptions. The code-review fixture contents (N1–N3, P1, V, C1–C3) are described only at the one-line level.
- The real-API modes would produce new numbers. They must be reported as the learner's own measurements, not as a reproduction of the contributors' figures.

---

## Q3. Evaluation levels and frameworks used, mapped to course concept pages and lecture guides

### Takeaway
The notes use four overlapping frameworks:
1. The call / trace / outcome / repeatability levels from `concepts/evaluating-tool-use.md`, extended to intent / artifact / outcome.
2. Shape / meaning / authority from `concepts/structured-output-and-validation.md`.
3. The grader confusion matrix (FP/FN) from Lectures 10 and 15 and `concepts/grader-design-and-evidence.md`.
4. Wider-than-binary verdict and triage states.

The course supplies the levels, the confusion matrix, `pass^k`, the one-to-one requirement mapping and the reporting checklist. The verdict states and the triage process are contributor practice.

### Cited Findings
- **Course: four levels.** Call checks the tool and its arguments. Trace checks required evidence, order, errors, retries and gates. Outcome checks the resulting state against the goal. Repeatability checks success across trials (`pass^k`). Each level "may miss" something the others catch. — `concepts/evaluating-tool-use.md` § Evaluate at several levels
- **Course: shape / meaning / authority.** Shape asks whether it parses. Meaning asks whether the values are legitimate ("A numeric field can have the right type but the wrong value"). Authority asks whether the action is allowed now. — `concepts/structured-output-and-validation.md` § Three distinct checks
- **Course: criterion / evidence / grader**, and the two error directions. "A tool-call record establishes that a call occurred, not that the intended state change happened." Keep "unavailable or invalid grading output distinct from approval" (this cites the fail-closed critic note). — `concepts/grader-design-and-evidence.md` § Separate criteria, evidence, and the grader; § Distinguish the grader's two error directions; § Combine checks with explicit responsibilities
- **Lecture 10 guide.** Verifiers are "Outcome based classifiers on the state of the environment". Use a confusion matrix, and checks should "map one-to-one to the requirements in the instruction" (PDF p. 49). A reference solution's purpose is "DEBUGGING YOUR VERIFIER AND ENVIRONMENT" (p. 53). Task QA uses oracle agents, frontier agents and **cheat agents** (p. 59). "Results with receipts" means per-trial trajectory, logs, artifacts and rewards, with run status reported separately from reward (p. 62). The practical extension reads "a requirement with no check" as a source of false positives. — `lectures/10-evaluating-agents-terminal-bench-and-harbor.md` § Verifiers; § Solution; § Task QA; § Results with receipts; § Practical extension: verifier errors as a confusion matrix
- **Lecture 10 guide, versioning** (p. 61): rerun covers agent-environment changes, regrade covers verifier changes, and reuse covers metadata. The guide's practical extension says verifier-only changes let stored artifacts be regraded. — same file § Versioning
- **Lecture 13 guide.**
  - Task formulation separates the request, the environment and the verification.
  - Verification has two axes: binary vs graded, and fixed reference vs relative.
  - The honesty failures are test-set tuning, cherry-picked runs and release mismatch.
  - The reporting checklist (p. 69) covers fair, reproducible, transparent (runs, aggregation, uncertainty, cost, **excluded tasks**) and honest. — `lectures/13-evaluation-fundamentals-and-benchmark-design.md` § Verification has two independent axes; § A reporting checklist; `concepts/reproducible-and-honest-evaluation.md` § Separate three reporting failures
- **Lecture 15 guide.**
  - Two grader mistakes (p. 8): FP via missing pass-to-pass tests, FN via an unrecognized better solution.
  - Code-grading limits (p. 16) are **prescriptive, static, reductive**. "Requirements omitted from the suite do not affect its passing verdict."
  - The practical extension "validate a judge before using it as a gate" has five steps: criterion and evidence; human reference judgments; probe known influences; separate fitting from validation; inspect errors, not just the summary.
  - `pass^k = C(c,k)/C(n,k)`. Agents A and B both average 50%, but `pass^2` is about 17% vs 50%. — `lectures/15-llm-as-judge-and-evaluation-infrastructure.md` § A grader can make two different mistakes; § Three limits of code-based grading; § Practical extension: validate a judge; § pass^k; § Why the slide's two agents have the same average
- **Mapping of notes to frameworks** (each mapping is stated by the note's author as their interpretation):
  - bug-fixing-agent: the file diff is the trace level and deployment is the outcome level. The tiers apply authority. — `field-notes/bug-fixing-agent.md` § What I learned
  - silent-failures: "the call was valid and the trace showed no errors, while the outcome, context that was actually read, was missing." — § Course connections
  - agent-pipeline-verification-gates: an explicit shape, meaning and authority table. — § Connections to the course
  - agent-video: intent / artifact / outcome mapped to call / trace / outcome. — § Course connections
  - testing-non-deterministic-agents: a full call / trace / outcome / repeatability table with "what passing tells you" and "what it cannot tell you". — § Part 2
  - verifier and plan-reviewer: Lecture 15 FP/FN and Agent-as-a-Judge. — respective § Course connections
  - agent-written-answer-keys: the Lecture 10 one-to-one mapping, the Lecture 12 CodeMidas controls (starting code fails twice, reference passes four times) and APIGen's format → execution → semantic checks. — § Course connections
  - review-fix-loop: fail-to-pass vs pass-to-pass from `concepts/execution-based-evaluation-of-code.md`, and signal / scope / stop from `concepts/feedback-grounded-revision.md`. — § Course connections
  - missing-judge-verdict: Lecture 15 p. 16 ("an uncovered requirement may still be registered as passing") and Lecture 10 p. 49. — § Course connections
  - extraction-scores and redaction: Lecture 13 task formulation (request, environment, verification). — respective § Course connections
  - ocr-to-erp: shape, meaning and authority "not always joined", and the Lecture 4 failure-mode slide. — § Reading this against the course
- **Contributor-originated frameworks** (not course claims):
  - three-state reporting (`agent-pipeline-verification-gates.md` § Layer 2);
  - three-way triage: system defect, case error, fixture (`eval-harness-false-greens.md` § 5);
  - conflict, gap, tool failure, unjudgeable (`instruction-conflict-in-evaluation.md` § Lessons);
  - Tier 1/2/3 evidence strength (`bug-fixing-agent.md`);
  - blocker types A–F (`plan-reviewer-before-implementation.md` § Blocker types);
  - "computed from execution, checked against a reference, or checked only for shape" (`agent-written-answer-keys.md` § A pass means different things);
  - four acceptance states: sent, accepted, progressed, delivered (`ambiguous-agent-dispatch-timeout.md` § Lessons).

### Inferences
- A project report format that satisfies all these frameworks would give one row per (case, check). Each row would carry:
  - level (call, trace, outcome, artifact, repeat);
  - evidence basis (execution, reference, shape-only, model-judged);
  - verdict in {PASS, FAIL, SKIPPED/NO_GRADE, UNJUDGEABLE, CARRIED, DONE_UNVERIFIED};
  - triage label in {system defect, case error, fixture};
  - a header with the expected vs collected test count, run count, aggregation (mean and `pass^k`) and excluded cases.
- This mirrors the Lecture 13 checklist and the Lecture 10 "receipts", and makes each field note's failure visible as a column.

### Gaps
- No note measures a judge against human reference labels at any scale, so the Lecture 15 five-step validation is demonstrated only with fictional (model-grader-verification) or same-model-family (agent-written-answer-keys) labels.

---

## Q4. Which existing scaffolding in `examples/` fits?

### Takeaway
`examples/fail-closed-critic/` is the closest template. It has a stdlib-only single file, `selftest` / `report` / `run` subcommands, a recorded `results.jsonl` for offline replay, an injected-failure coin, and a fail-open vs fail-closed arm comparison. `examples/react-trace/` gives the "scripted, no LLM call" mock pattern and a test that compares printed output with the README. `examples/first-agent/` gives a minimal real-model tool loop with `--replay`.

### Cited Findings
- **fail-closed-critic.**
  - A local `qwen2.5-coder:7b` critic judges 16 items (8 correct, 8 plausible wrong) and must emit `SCORE: n/10` and `VERDICT: pass|fail`.
  - On critic failure, `buggy` approves as pass with score 7 and `fixed` rejects.
  - `report` injects critic failures with a fixed-seed coin (default 25%) on top of the recorded results.
  - Recorded counts at 25% injection: buggy approved 10 wrong answers (5 via the default), fixed approved 5 wrong answers and rejected 7 correct ones.
  - Real only: 6 vs 5 wrong approved. — `examples/fail-closed-critic/README.md` § What it does; § Recorded results
- Code features worth copying from `lab.py`:
  - a strict parser that treats malformed values (`7e2`, `8/10.5`, `pass/fail`, trailing punctuation) as failures "not truncated into approvals";
  - `decide()` returns `(approved, used_default)`, so approvals produced by the default are counted separately (`bad_approved_via_default`);
  - request exceptions are kept as critic failures;
  - `selftest` uses assert-based checks with an injected `chat_fn` for mocking. — `examples/fail-closed-critic/lab.py` (functions `parse_critic`, `decide`, `run_one`, `_metrics`, `cmd_selftest`)
- **react-trace.** "Scripted illustration, no LLM call. The passages and the decisions are fixed Python rules." It runs seven variants with fixed expectations stated *before* the output, including an "insufficient evidence" abstain state. A test compares the program output with the copy in the README. — `examples/react-trace/README.md` § Purpose; § Expectation; § What the run printed
- **first-agent.** A local Ollama model proposes tool calls, and the program validates (is the tool real, is the argument a string) and runs them. A bad call is not run and its error goes back to the model. There is a six-turn cap and a `--replay` mode for a recorded run. The recorded run shows the model repeatedly sending an invalid calculator expression. — `examples/first-agent/README.md` § What the program does; § A recorded run
- **queue-risky-step.** A stdlib `demo` / `selftest` model of a guard rule (run / ask / queue). It is relevant to authority gates (Tier 1 auto-file vs hand back). — `examples/queue-risky-step/README.md` § What it does
- `examples/langgraph-orchestration/` is a notebook with external dependencies. It is less suited to the "runs on a laptop with mock mode" goal (from the directory listing; not read in depth).

### Inferences
- New modules should copy fail-closed-critic's conventions: one stdlib file per lab; `selftest` with no network; `report` from recorded JSONL; `run --provider {mock,ollama,anthropic}` to append new calls; an injectable `chat_fn`; and README tables with "Limits". `react-trace`'s practice of writing the expectation table before the output is a good pedagogical device for "predict which planted defect the harness will miss."
- fail-closed-critic already covers planted item #7 (judge unavailable). A new lab should reference it rather than duplicate it. The `grader-design-and-evidence` concept page already links it.

### Gaps
- No example currently implements multi-check reports, coverage checks, test-count checks or artifact readback, so these would be new code.

---

## Q5. Candidate project modules that exercise most of these notes

### Takeaway
Two modules cover 19 of the 20 notes. tax-ai is covered only conceptually.
- **Module A, "False-Green Hunt"**: an eval and verification harness for a toy tool-using agent, with planted harness defects and a three-state report.
- **Module B, "Grade the Grader"**: a grader-of-the-grader lab with fictional known-mark fixtures, planted reviewer defects and answer-key provenance.

Both run fully in mock mode (scripted agent and judge) with an optional real-LLM mode. The suggested structure below is my synthesis [P], built from mechanisms the notes describe.

### Cited Findings (the design elements each module borrows)
**Module A — "False-Green Hunt: a tiny agent eval harness that lies until you fix it"**
- Toy system: a refund/account agent with tools `lookup_logs`, `get_account`, `update_account`, and `dispatch_task`, against an in-memory fake DB. In mock mode a scripted policy picks the calls. In real mode an LLM picks them via tool calling, following the `examples/first-agent/` loop.
- Stage 1, "harness v0 says 100% green." Planted defects:
  - empty-success lookup (Q2 #1);
  - harness-injected signal (#2);
  - verdict = run completed (#3);
  - one test file not collected (#4);
  - judge-unavailable counted green (#7);
  - partial-credit pass on a wrong account id (#21);
  - blank degenerate turn (#22);
  - a guard on a word list of affirmations instead of state (`field-notes/eval-harness-false-greens.md` § 3).
- Stage 2: the learner adds detectors:
  - explicit step outcomes and NOT_FOUND vs UNREADABLE — `field-notes/silent-failures-in-a-bug-fixing-pipeline.md` § What I do now;
  - raw-artifact verdicts with case and check counts side by side — `field-notes/eval-harness-false-greens.md` § 1;
  - an expected test count — `field-notes/agent-pipeline-verification-gates.md` § Layer 2;
  - SKIPPED ≠ PASS — `field-notes/testing-non-deterministic-agents.md` § On failure;
  - an outcome check on the final DB state — `field-notes/testing-non-deterministic-agents.md` § Lessons;
  - a known-answer probe [P].
- Stage 3, verification gates on the agent's "done":
  - a Tier 1/2/3 evidence ladder (`field-notes/bug-fixing-agent.md` § Tiered confidence);
  - three-state reporting `verified` / `done-unverified` / `blocked` (`agent-pipeline-verification-gates.md` § Layer 2);
  - re-verifying the subagent's self-report by failing test **names** (§ Layer 3);
  - a red gate and a targeted mutation check on the learner's own tests (§ Layer 1);
  - routing verification by the files changed (`bug-fixing-agent.md` § What I learned).
- Stage 4, ambiguous timeout: the fake executor drops acknowledgements. Implement the operation id and acceptance receipt, plus the four-case fixture from `field-notes/ambiguous-agent-dispatch-timeout.md` § Limits and open questions.
- Stage 5, repeatability and reporting:
  - N repeats per case;
  - report the mean pass rate *and* `pass^k` via `C(c,k)/C(n,k)` (`lectures/15-…` § pass^k);
  - show the "agent A vs B both 50%" effect;
  - a per-case threshold, higher for write cases (`field-notes/testing-non-deterministic-agents.md` § Handling non-determinism);
  - three-way triage labels (`eval-harness-false-greens.md` § 5);
  - a receipt per trial (`lectures/10-…` § Results with receipts).
- Optional artifact stage: a timeline JSON with a planted +599.5 s global offset, which the learner catches by readback-vs-formula (`field-notes/agent-video-artifact-validation.md` § Failure 2). A second option is a row builder that substitutes placeholders and must surface them in an output column the gate reads (`field-notes/ocr-to-erp-validation-gates.md` § What I would change).
- Notes covered: bug-fixing-agent, silent-failures, agent-pipeline-verification-gates, agent-video, ocr-to-erp, ambiguous-timeout, testing-non-deterministic-agents, eval-harness-false-greens, and black-box-contract-tests (as an optional "freeze a contract suite against the v1 fake service, then gate the v2 rewrite" step with a recording deny-list of hosts, `field-notes/black-box-contract-tests-as-an-oracle.md` § Steps 2–4).

**Module B — "Grade the Grader: validating judges, verifiers and answer keys"**
- B1, rubric grader probes. Use the fictional library question and rubric. Fixtures cover consistent-but-wrong, halo pairs (2a/2b), right total but wrong items (Answer 3), a retry-semantics mismatch producing "no grade", and planted wrong answers (25%, "0.125%", blank, off-topic). The mock grader is scripted to exhibit each error. The real mode calls an LLM. Report per-item FP/FN and "no grade" as a separate count. — `field-notes/model-grader-verification.md` § Five lessons; `lectures/15-…` § Practical extension: validate a judge; § A grader can make two different mistakes
- B2, coverage of judge verdicts. The worker and judge reports are JSON. The coordinator must catch omitted items, retry once, then block. It labels `carried` verdicts and invalidates them when the code hash changes, which also closes the note's stated residual gap by storing a build hash. — `field-notes/missing-judge-verdict.md` § What changed; § Limits
- B3, planted-defect reviewer test. A mini refund repo with N1, N2, C1–C3, P1, V and N3. Run the reviewer (mock or real) under two rule versions. Measure recall, routing (P1 labeled pre-existing, V skipped), repeats in round 2, and the "read scope" report line. Show that a fixture every arm passes cannot show a recall difference. — `field-notes/code-review-rules-planted-defects.md` § The fixture; § Lessons
- B4, review-fix loop and stop condition. A scripted fixer introduces a new defect with some probability. Compare stop rules (round cap, non-falling count, one review plus a verified fix) and show that a fail-to-pass check on the failing input misses the new lines unless pass-to-pass or extra inputs are added. Also track a CONFIRMED / REFUTED / INCONCLUSIVE / no-verdict count table and a strict verdict parser. — `field-notes/review-fix-loop-stop-condition.md` § Six rounds; § One review, one verified fix; `field-notes/verifier-agent-rejections-and-misses.md` § What I counted; `field-notes/plan-reviewer-before-implementation.md` § Blocker types (type A: "a check that cannot detect failure", e.g. the 404 example)
- B5, answer-key provenance:
  - an exercise bank where some keys are computed from execution and some are stored;
  - the content test checks only shape;
  - plant a wrong MCQ key and a refactor task whose starting code already passes;
  - the learner adds two controls (the reference passes and the starting code fails), an AST structure check and extra inputs, and groups test results by "computed, reference, or shape-only." — `field-notes/agent-written-answer-keys.md` § Testing one proposed fix; § Fixing PyFlow afterwards
  - Extend this with golden labels carrying `origin ∈ {document, business_rule, external_source}` and `confirmed: bool`, rescored under two task definitions. — `field-notes/extraction-scores-and-changing-ground-truth.md` § Lessons
  - Add a two-sided redaction acceptance fixture (hide the private address, keep the required one; selection vs mask-box evidence). — `field-notes/redaction-rules-and-downstream-extraction.md` § Lessons
- B6, instruction-conflict check: a pre-flight that checks whether the test prompt's constraints and the rule under test can both be satisfied, and per-run classification as match, mismatch, conflict, gap, tool failure or unjudgeable. — `field-notes/instruction-conflict-in-evaluation.md` § Lessons
- Notes covered: model-grader-verification, missing-judge-verdict, code-review-rules-planted-defects, review-fix-loop, verifier-agent-rejections, plan-reviewer, agent-written-answer-keys, extraction-scores, redaction-rules, instruction-conflict. tax-ai fits as a discussion exercise: "Review grader changes separately", and a grader edit must be regraded on frozen artifacts, which the Lecture 10 regrade versioning supports (`field-notes/tax-ai-feedback-driven-improvement.md` § Practical extension; `lectures/10-…` § Versioning).

### Inferences
- **Mock vs real mode.** Every planted harness defect (Module A stages 1–4, B2, B5 controls) should be deterministic and testable in `selftest`. Real-API mode is most instructive for B1 and B3, where a real model's FP/FN and halo behaviour are the measured object. It is also useful for Module A's repeatability stage, where real non-determinism replaces a seeded coin.
- **Interview framing.** Each stage yields a one-line "what this check cannot tell you", as in the table in `testing-non-deterministic-agents.md` § Part 2. That is what interviewers probe. Examples: "Why is a 95% pass rate not evidence?" "How do you know your judge is right?" "What do you do on a timeout?"
- **Honesty guardrail.** The project READMEs should label fixtures that re-create field-note incidents as re-creations and attribute them to the contributor's note, not to Stanford. Any numbers produced are the learner's own. Copying the fail-closed-critic README's "Limits" section is a good model.

### Gaps
- No note gives difficulty calibration for planted defects. The code-review note says its fixture was too easy to separate rule versions on recall. A project would need to design harder variants itself.
- The real-API cost of B3 and B4 is unknown for a laptop budget. The field-note cost figures (100k+ tokens per review in `review-fix-loop-stop-condition.md`; about 140–160k tokens per 50-item audit in `agent-written-answer-keys.md`) suggest keeping real-mode fixtures very small.
