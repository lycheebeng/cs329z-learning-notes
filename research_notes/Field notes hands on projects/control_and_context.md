# Field notes on "where control lives" and "retrieval and context engineering": material for hands-on projects

Scope: 18 field notes (10 control, 8 context/retrieval). All 18 were read in full from `field-notes/<slug>.md`. Field notes are contributors' personal experience, implementation studies, and open questions. They are **not** Stanford course claims (see [AGENTS.md](../../AGENTS.md)). Each item below carries one of these labels:

- **[measured]**: a number the contributor reports from runs, logs, or telemetry. It is still private and unverified unless stated otherwise.
- **[code]**: read from pinned open-source code.
- **[interpretation]**: the author's reading or judgment.
- **[proposal]**: planned, untested, or illustrative.
- **[my inference]**: mine, not the author's.

Links are relative to this file. "§" names the section heading inside the note.

---

## Q1. Per-note extraction: system, mechanism, measurement, core lesson

### Takeaway
The control notes share one design question: who chooses the next step (code, model, or person), and where a decision has to be enforced. The answer is often step by step, and it has moved in both directions. Some steps went from model to code (customer service, parser pipeline). Others went from code to model (business-records agent, Auditor). The retrieval and context notes share a second question: what reaches the next model call, and how you know. Answering it means separating "the evidence exists" from "it was retrieved," "it reached the prompt," and "it was used." Several notes give exact, reproducible mechanisms: RRF with k=60, weights and bonus; qmd's chunk scoring; a regex then small-model router with a 1.0 s timeout; cheap-first escalation with a structural check and a 45 s budget; LangGraph reflection with a loop cap of 2. Most production numbers are private and come from cohorts that are not matched.

### Cited Findings

#### Control notes

**1. alert-investigation (@bohr109; personal experience + planned improvements)**
- System: a back-office LangGraph workflow that investigates operational alerts. Code maps each alert to a skill (a plain Markdown file) and loads the *whole* skill into the prompt, with no chunk search. The skill prescribes fixed queries and checks. The model interprets metrics and logs and emits workflow-specific structured output (pipeline-job params or numeric resource values). A programmatic verifier checks that the values are legitimate. The workflow then pauses for human approval before a programmatic execution node acts. [code-free description] — [alert-investigation § Approach and evidence](../../field-notes/alert-investigation.md)
- Lesson: as skills grew, the model applied details less consistently. A parameterized query could be filled wrongly from the alert. Passing known values forward from upstream steps, instead of having the model reconstruct them, made it more reliable. The author calls this "a design observation, not a measured comparison" [interpretation]. Rule of thumb: "keep known mappings and repeatable steps in code, then use the model to interpret evidence and explain a possible response." — [§ What I learned](../../field-notes/alert-investigation.md)
- Gap named: a verifier checks that parameter values are **valid**, but not that the evidence justifies the **action**. Overconfident recommendations happen. The proposed eval case would preserve the skill version, alert, tool results, recommendation, and human feedback, and check (1) evidence and params, (2) whether the analysis follows, and (3) whether the evidence supports a specific action or a qualified handoff. It should allow different valid tool orders. [proposal, not implemented] — [§ Current review and next step](../../field-notes/alert-investigation.md)

**2. pdf-document-extraction (AllenLi0110; personal experience + design reflection)**
- Fictional report with four uncertainty types and their next checks: an unclear character means re-inspect cells or retry OCR; the abbreviation "RPL" means consult a legend or glossary; "Replacement is planned" means a plan is not an event; a photo does not establish installation time. Design: code extracts. If evidence is unresolved, the model chooses the next check. Code checks the action and its limits, runs the tool, and logs the result. Results then loop back, or go to validation and archive, or to human review. Stop when limits are reached or "repeated actions add no evidence". "Archiving does not certify correctness." — [pdf-document-extraction § One fictional report, § Design and lessons learned](../../field-notes/pdf-document-extraction.md)
- Proposed evaluation: compare model-selected checks with fixed checks on the same fictional reports against independently checked answers. Measures: correctness, mistaken automatic acceptance, review effort, time, cost. [proposal] — same §
- Lesson: "keep known mappings and repeatable checks in code, and use model judgment where interpreting evidence determines the next useful check." [interpretation] — [§ What I learned](../../field-notes/pdf-document-extraction.md)

**3. auditor-event-extraction (@chrwu; personal experience)**
- Auditor turns upstream file-activity events into a clean record (who, what, which file, where). Fields often sit in the wrong place, for example concatenated in a URL like `.../host-xxx/fileid-123/filename.pdf`. "The failure mode isn't malformed data, it's data that is well-formed by a different convention." — [auditor-event-extraction § Approach and evidence](../../field-notes/auditor-event-extraction.md)
- Lesson: give the model the "where to look" decision because the useful next action depends on evidence that varies. The output passes a **shape** check, but **meaning** (is `fileid-123` really a file ID and not a host ID?) has no programmatic check. "A field being filled is not evidence that the recorded activity is correct." Evaluation is informal. A golden set across upstream formats is [proposal]. — [§ What I learned, § Current review and next step](../../field-notes/auditor-event-extraction.md)

**4. choosing-fixed-workflow-over-plan-first-agent (@kurt28; experiment/comparison, private production travel customer service)**
- Baseline: a ReAct loop. Problems: context growth (some regression cases exceeded the context window) and a downstream request deadline that produced user-visible retry messages. A plan-first Planner (ReWOO/LLMCompiler-like) was considered and **never built**. — [§ Case and context](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
- Current design: a multi-label intent classifier where "handoff" is one label. A handoff short-circuits to a human. Other labels map through a deterministic dispatcher to predefined workers that run **in parallel** with focused context and allowlisted tools, then response composition. — [§ The current workflow](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
- [measured] Same internal regression suite, model, and infrastructure. Per-case repeated durations were averaged, then p50/p95 taken across per-case averages. Error runs count their actual elapsed time. Result: "approximately halved both p50 and p95". Orchestration, prompts, and context changed together, so this is not causal. Exact figures are private. Correctness came from human-led evaluation plus an LLM judge on the current system only. Routing accuracy was not measured against labels. — [§ Observed results, § Limits and open questions](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
- [interpretation] Focused context mattered most, then orchestration, then prompts ("not measured through an ablation study"). The decision-ownership table moves the next-step choice, tool order, context selection, and unsupported-request handling from the model to code. — [§ Move stable control flow to the harness, § Focused context mattered alongside orchestration](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)

**5. fixed-workflow-or-model-decision (@nwyGit; experiment/comparison, private)**
- Business-records agent. It moved from a fixed-order workflow (code matching words and patterns to decide meaning) to a model-and-tools loop. Writes, permission checks, loop limits, user-confirmed approval, and read-back stayed in code. — [§ Where the product's steps sit](../../field-notes/fixed-workflow-or-model-decision.md)
- [measured, coding-agent log] Grouping 1,021 free-text lesson labels into fixed types: in the first round, 947 of 1,021 were unplaced. In the second round, 830 rows went into 688 groups, 662 of them singletons. The fixed list was dropped for model judgment of repeats. A shell-text banned-form check was blocked in 4 consecutive rounds; an earlier check covered 2 forms and the reviewer found 9 more. — [§ What moved steps to the model, § What stayed in code, and where](../../field-notes/fixed-workflow-or-model-decision.md)
- [measured, log] "A reminder from code did not move the decision": 6 wrong-language replies in about 10 days before the hook, 7 more the next day after the hook added a reminder line to every tool result. — [§ A reminder from code did not move the decision](../../field-notes/fixed-workflow-or-model-decision.md)
- [measured, counts unpublished] A later experiment removed most of 10 check groups and raised the limits (120 s to 600 s, the context cap, and the spend cap). It also switched from a small model to a larger reasoning model. One run per task guide; writes denied at approval; graded blind-ish by the larger model. Result: far fewer stops at checks or limits, more failures at backend tools. Confounds are listed: two changes at once, n=1 per guide, a grader that is the same model as one arm. — [§ Later: most checks came out…](../../field-notes/fixed-workflow-or-model-decision.md)
- Lesson in author's words: "A step that depends on what the user means goes to the model… A step with a real effect stays in code, at the layer that sees the effect… A reminder from code does not move a decision." [interpretation] — [§ My answer](../../field-notes/fixed-workflow-or-model-decision.md). Next step [proposal]: repeated runs across wordings measured with `pass^k`. — [§ Limits and open questions](../../field-notes/fixed-workflow-or-model-decision.md)

**6. agent-owns-one-step-parser-pipeline (@ronchen0927; implementation study of own private pipeline)**
- [measured, point-in-time 2026-12-06] 90 new-parser requests from 11 accounts. 83 fix issues, 70 opened by a bot. The automation opened 199 PRs: 162 merged, 37 closed; the 8 after Oct 31 were all merged. Three eras: four fixed model calls (code ordered them), then one headless Claude Code run (the orchestration script shrank from 728 to about 210 lines), then the Pi agent on a non-Anthropic model via a gateway. — [§ Case and context](../../field-notes/agent-owns-one-step-parser-pipeline.md)
- Decisions pulled back from the agent into code: new-vs-fix is recomputed from the base branch and the agent's report is ignored; the static-IP proxy became a reported blocker; RSS parser creation fails the run; listing choice remains prompt-only. — [§ Decisions pulled back from the agent](../../field-notes/agent-owns-one-step-parser-pipeline.md)
- The harness/model swap acted as a stress test, with 4 failures in 3 days: a literal annotation rule broke a class var; a registration step lived only in a skill doc; parallel tool calls arrived with `{}` arguments (gateway streaming), so parallel calls were turned off; there was no end-of-body check. Later code checks: a fixture text under 50 characters is flagged (about 2% of existing fixtures flagged); sibling regression tests re-run; draft PRs for warnings. A Python 3.11 vs 3.13 enum `in` difference caused 3 false-alarm drafts. Pi exits 0 on model failure, so the code checks `stopReason`. Token usage is summed over all `message_end` events. One run: 18 turns, about 67k input and 2.2k output tokens. — [§ Changing the agent harness and model as an unplanned stress test](../../field-notes/agent-owns-one-step-parser-pipeline.md)
- The monitor's active CI check passed for 8 days while production had 140 failures and 140 LLM-extractor fallbacks (the CI IP was not blocked). Now no production successes means it is reported regardless of the active check. — [§ After merge](../../field-notes/agent-owns-one-step-parser-pipeline.md)
- Lessons in author's words: "Autonomy grew inside the step and shrank at its edges." "When a decision is moved, the rule has to move with it." "The executor's own success signal is not success." "A check is only as good as the environment it runs in." [interpretation] — [§ Lessons and trade-offs](../../field-notes/agent-owns-one-step-parser-pipeline.md)

**7. two-stage-intent-routing-and-dynamic-tool-gating (@tyrantpiper; firsthand, public repo Tabiji commit `4603b22`)**
- Six tool schemas, about 1,840–2,180 tokens (8,727 characters) per turn; median user prompt 18 tokens; schemas over 98% of input. [measured] Monolithic failures: "Is 1,500 yen expensive…" triggered `add_expense`; "I don't want to visit Senso-ji anymore" sometimes triggered `add_itinerary_item`. — [§ The naive failure](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
- Mechanism [code]: Stage 1 is regex (under 1 ms). A greeting (length ≤ 8 and matches `GREETING_PATTERN`) gives CHAT with no tools. `EXPENSE_PATTERN` gives EXPENSE unless price-inquiry markers are present. Stage 2 is a small LLM classifier (`gemma-4-31b-it`) given `message[:200]`, a JSON-only prompt, `asyncio.wait_for(timeout=1.0)`, and regex `\{[\s\S]*\}` to extract the JSON. Timeout or error falls back to CHAT with tools `[]`. `tool_map`: CHAT→[], ITINERARY→[add], REMOVE_ITINERARY→[remove], EXPENSE→[expense], SEARCH→ALL (deployed) or SEARCH_TOOLS (target), COMPOSITE→[add, expense]. — [§ Stage 1, § Stage 2, § Dynamic toolset injection](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
- Explicit boundary: regex is "heuristic tool exposure, not an authorization boundary". "我不想記帳" ("I don't want to log an expense") still routes to EXPENSE. Real mutation safety is human-in-the-loop preview cards. — [§ Heuristic Tool Exposure vs. Mutation Authorization](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
- [measured, unmatched cohorts] P50 TTFT 2,180 to 340 ms; P99 3,850 to 1,120 ms; schema tokens 1,840 to 380 on average; Stage 1 hit rate 43.8%; Stage 2 timeout rate 0.8%. Tool false positives: 4.6% on 500 synthetic edge cases (baseline) vs under 0.12% across 1,200 production sessions (about 3,800 turns). The author says these are "separate observational data points rather than a perfectly matched A/B trial." — [§ Measured production impact, § Measurement Cohort Caveats](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
- Costs [interpretation]: regex maintenance, two sequential LLM calls on Stage 2 hits, and a needed COMPOSITE branch. — [§ What the gates cost me](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)

**8. cheap-model-first-escalation (@Francescatai; paired real-API runs, private test set)**
- Problem [measured]: 5 of 20 real receipt photos hit the 4,096 output-token cap when translation was on. — [§ Case and context](../../field-notes/cheap-model-first-escalation.md)
- First comparison [measured], 25 runs (5 receipts × {1 original, 2 parallel, 2 serial}); the table covers the 4 long receipts. Amount returned / translation kept: original 1/4 and 0/4; parallel-from-image 8/8 and 1/8; serial (recognize, then translate text only) 8/8 and 6/8. — [§ Experiments](../../field-notes/cheap-model-first-escalation.md)
- Retry estimate [measured]: 40 small-model attempts, 27 pass and 13 fail. Pairing each failure with the next attempt recovered 7 of 13. Cost about US$0.07. — same §
- Four-arm test [measured], 112 runs on 8 recognized-text inputs, US$0.75 total. Small plain 26/40 (65%) at about $0.0015; small with numbers protected 30/40 (75%, 8 hit the cap) at about $0.0019; mid plain 16/16 at about $0.024; mid protected 14/16 at about $0.0135. Protection was dropped. — same §
- Escalation rule: the small model translates. If the call fails or the structural check rejects (line count, digits per line, and currency symbols must match), and time remains in the shared budget, the mid-size model translates once. Offline replay from recorded durations [measured replay, not the shipped pipeline]: 30 s gives 70% at $0.0025; 40 s gives 92.5% at $0.0077; 45 s gives 100% at $0.0097 per attempted scan (about 40% of always-mid). Pass counts were 28, 37, 40 of 40. 14 failures were paired to 9 distinct mid-size runs by index `i % 2` (reused observations). — [§ How the budget estimates were computed](../../field-notes/cheap-model-first-escalation.md)
- Worst-case cost accounting: about $0.045 per scan. 20 scans per account per hour gives about $0.9 per account per hour. 6 slots × 45 s gives about 480 scans/hour, or about $22/hour. — [§ Lessons and trade-offs](../../field-notes/cheap-model-first-escalation.md)
- Lesson: "A mechanical check gives the cheap-first design a structural rejection criterion"; "A translation with incorrect meaning can still pass these checks"; "Measuring the choice was cheap." [interpretation] — same §

**9. gemini-langgraph-research-agent (@bohr109; open-source study, pinned commit `e34e569`, not run)**
- [code] Graph: `START → generate_query → (Send fan-out) web_research → reflection → evaluate_research → web_research | finalize_answer → END`. `reflection` returns `is_sufficient`, `knowledge_gap`, and `follow_up_queries`, and increments `research_loop_count` once per round. `evaluate_research` finalizes if `is_sufficient` **or** `count >= max_research_loops` (default 2). The default number of initial queries is 3. — [§ What the code does](../../field-notes/gemini-langgraph-research-agent.md); verified against upstream [graph.py](https://raw.githubusercontent.com/google-gemini/gemini-fullstack-langgraph-quickstart/e34e569de465340e42f36cd3cab4fac0c3ce7036/backend/src/agent/graph.py) (lines 183–217) and [configuration.py](https://raw.githubusercontent.com/google-gemini/gemini-fullstack-langgraph-quickstart/e34e569de465340e42f36cd3cab4fac0c3ce7036/backend/src/agent/configuration.py) (`max_research_loops` default 2, `number_of_initial_queries` default 3)
- Upstream code confirms the "empty fan-out" open case. When `is_sufficient` is false and `follow_up_queries` is empty, `evaluate_research` returns an empty list of `Send`s. — [graph.py](https://raw.githubusercontent.com/google-gemini/gemini-fullstack-langgraph-quickstart/e34e569de465340e42f36cd3cab4fac0c3ce7036/backend/src/agent/graph.py)
- Proposed routing tests [proposal]: first reflection sufficient; insufficient with follow-ups; still insufficient at the cap; insufficient with no follow-ups; citation URL restoration vs. actual support. "Record the initial queries, each search summary and source, reflection fields, loop count, chosen edge, and final citations." Reaching the cap "does not establish that the evidence is sufficient". — [§ How to evaluate a change](../../field-notes/gemini-langgraph-research-agent.md)

**10. html-slide-layout-checks (@cablate; personal experience)**
- Mechanism: a code layout check reads element bounding boxes, measures out-of-bounds placement (pass/fail) and overlap (evidence for visual review, not a failure). It runs after every model edit. If the same warning persists after **3 edit attempts**, the workflow stops and has the model inspect the render, including whether the check produced a false positive, and offer options. The slide is not marked passing until the user decides. Worked numbers: slide 1280×720; text box x=880 w=432 gives 1312, so 32 px out of bounds; label 420×96 sits entirely over the photo (intentional). — [§ Approach and evidence](../../field-notes/html-slide-layout-checks.md)
- Lesson: "The distinction is between measuring a property and deciding whether it violates a requirement." The table chooses screenshots, browser-measurement tools, or a code check plus visual review by how stable the spec is and how often it must be checked. [interpretation] — [§ Lessons and trade-offs](../../field-notes/html-slide-layout-checks.md)

#### Context/retrieval notes

**11. ragflow-hybrid-retrieval (@bohr109; pinned-source study `2400ca8`, not run)**
- [code] Path: dataset/metadata scope, then text match plus dense match sent with a fusion expression, then retry on empty (looser or dense-only), then score/rerank, then threshold, then Top. For Infinity, candidate fusion uses the requested weights. Other engines use a fixed `0.001,1` pair and apply the UI weight later in scoring, so "the UI weight is not necessarily the weight used in the first engine query." The guide's 0.3/0.7 is an example; the default similarity threshold is 0.2. RAGFlow uses weighted scores, **not** the slide's RRF. — [§ What the code does, § Retrieval Testing in practice, § Connection to Lecture 3](../../field-notes/ragflow-hybrid-retrieval.md)
- Proposed query set [proposal]: an exact incident code (`INC-4821 checkout timeout`), a paraphrase, a cross-chunk question, and an unanswerable question. Record presence, source, rank, and whether the text suffices. "Change one setting at a time and rerun the whole set; improving one query can hurt another." Check parsing and chunks before tuning. — [§ Worked example, § How to evaluate a change](../../field-notes/ragflow-hybrid-retrieval.md)

**12. qmd-local-hybrid-search-for-agents (@wiasliaw; pinned-source study `86d2365`, not evaluated)**
- Chunking [code]: at most 900 tokens, 15% overlap; about 3 characters per token gives a 2,700-character target, 405-character overlap, and 600-character window. Break-point base scores: `#`100, `##`90, `###`/code fence 80, `####`70, `#####`/hr 60, `######`50, blank line 20, list item 5, newline 1. `finalScore = base × (1 − (d/600)² × 0.7)`. Skip break points inside fences; cut at the target if none. A second pass re-splits chunks over 900 tokens. The embed format is `title: {title} | text: {content}`. — [§ 2. Chunking, § 3. Embedding](../../field-notes/qmd-local-hybrid-search-for-agents.md)
- Query [code]: expansion into `lex`/`vec`/`hyde`. Expansion is skipped if the BM25 top score ≥ 0.85 and leads the second by ≥ 0.15 with no intent given. Each search requests 20. BM25 column weights are title 4, path 1.5, body 1; scores normalized as `|x|/(1+|x|)`. Vector results are collapsed to one per document, scored as 1 − distance. — [§ 4, § 5](../../field-notes/qmd-local-hybrid-search-for-agents.md)
- Fusion [code]: `weight/(60+rank)`; the original question's two lists get weight 2. Top-rank bonus: +0.05 for best rank 1, +0.02 for ranks 2–3. Top 40 go to rerank. Worked example: A=0.0828, B=0.0679, C=0.0923, so C wins. — [§ 6. Fusion](../../field-notes/qmd-local-hybrid-search-for-agents.md)
- Rerank blend [code]: each candidate is re-chunked and the chunk with the most question terms is picked. Fused ranks 1–3 blend 75% `1/rank` with 25% reranker score; ranks 4–10 use 60/40; rank 11 and below use 40/60. Consequence: fused rank 1 always scores ≥ 0.75 and every other rank scores ≤ about 0.636, so **the reranker can never move first place**. A reranker failure writes 0.5 into the cache under the same key (inferred, not reproduced). — [§ 7. Reranking and score blending, § Cached fallback scores](../../field-notes/qmd-local-hybrid-search-for-agents.md)
- Lesson [interpretation]: "An agent that stops on `minScore`, or reads 0.8 as 'highly relevant,' can accept the top result for a question the collection cannot answer." The MCP description says "First gets 2x weight" but `lex` runs first. — [§ Fusion weights, the bonus, and the blend, § Lecture 4: MCP tool descriptions](../../field-notes/qmd-local-hybrid-search-for-agents.md)

**13. retrieval-changes-measured-on-logged-turns (@danielbas; offline replay of logged production turns, private)**
- System: character-bigram keyword overlap (with title boost) plus bge-m3 vectors, merged with RRF to top K. A sticky chunk carries the previous page into follow-ups. A page router was added later. Input is about 85–90% of turn cost. — [§ The system, § The constraint that started it](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- Metric (proxy): take logged turns whose answer cited a KB page, treat that page as the target, replay retrieval, and score whether the cited page is in the prompt. Eval set about 750–910 turns. Bias: it favors keyword-like retrieval, and "not covered" turns are excluded by construction. — [§ The metric](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- [measured] K=3/4/5 gives 66.7/68.4/72.6% on 753 turns (+about 6,600 input tokens per turn). Stripping question framing (vector half only) gives 72.9 to 73.3%: 5 rescued, 2 broken. Page router (a cheap model picks ≤ 2 pages from a numbered title list, pinned ahead) gives 75.1 to 77.1% on 764 turns: 31 rescued, 16 broken, χ²=4.17. Median 891 ms in parallel with embedding; median 1,983 input tokens. — [§ Changes that moved the metric](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- RRF slot allocation [code-level example, reproducible]: lists cut to K *before* fusion; keyword `[A,B,C,D,E]` and vector `[F,A,G,H,I]` fuse to `[A,F,B,C,G]`, with the stable sort letting the keyword list win ties. With no overlap and K=3, the vector half gets one slot. — [§ Why K mattered more than expected](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- Rejected [measured]: IDF variants (agreement with the vector top-1 was 39.5% vs 39.9%; hard-cut raised no-chunk turns from 5.6% to 14.9%). Slot reallocation (69.7% vs 73.1% on 234 turns). LLM query rewrite (73.3% / 73.0%; vector-only 76.6%, χ²=2.42, not significant). Pin depth (1 pin 75.4%, 3 pins 75.4%, replace the list 73.8%). Per-page diversity (77.1 to 76.3%). — [§ Directions the measurement rejected](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- A gain that shrank: the first measurement was 78.8% (40/12, χ²=14.0). Code review found that the sticky chunk was lost at position 19 and that deeper lists changed the no-pin ranking (75.1 to 73.3%). The fixed version scored 77.1% (31/16, χ²=4.17). A test now asserts that output does not depend on retrieval depth. — [§ A gain that shrank after code review](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- Lessons in author's words: "A cost cut is also a retrieval change." "Report rescued and broken turns, not just the net rate." "Re-measure after review changes the code." "Record rejected ideas with their numbers." — [§ Lessons and trade-offs](../../field-notes/retrieval-changes-measured-on-logged-turns.md)

**14. course-pdfs-parsed-once-for-agents (@chilfox; personal experience; public tool repo `nilkong/course-material-parser`)**
- Problems before the tool [observed]: ad hoc extraction scripts in every session, lost formulas and figures, searching the table of contents before reading, repeated costly conversion (an 898-page book did not finish within a 20-minute timeout). — [§ Case and context](../../field-notes/course-pdfs-parsed-once-for-agents.md)
- Mechanism: parse once with Docling into a library. The agent sees only `parse` and `read` (`read list`, `read toc`, `read get`, `read render`). The text carries `<page N>` and `<visual>` markers. Textbook splitting: code lists detected headers, the agent plans the split, code validates, the user approves, and the plan is tied to its exact conversion. Errors tell the agent what to do next (for example, a chapter over the limit means read units with `--id` or rerun with `--confirm`). — [§ Approach and evidence, § Put the instructions in the tool](../../field-notes/course-pdfs-parsed-once-for-agents.md)
- One session [observed]: 27-page deck, three tool calls (toc, get, render 16 of 27 pages). "No comparative evaluation" of tokens or quality. — [§ One reading session, § Limits](../../field-notes/course-pdfs-parsed-once-for-agents.md)
- Lesson: "work that does not depend on the question should not be in the reading agent's context at all." [interpretation] — [§ Move repeatable work out of the reading agent's context](../../field-notes/course-pdfs-parsed-once-for-agents.md)

**15. context-read-comparison-validity (@Francescatai; paired live runs, private logs)**
- Hypothesis: putting 7 independent reads (4 files and 3 status queries) in one round trip instead of two saves tokens. First comparison [measured]: split 202,462 vs bundled 282,343 total tokens. It was **invalid**: the bundled arm's output was truncated and 2 files (26,143 bytes) were re-read. — [§ Step 1](../../field-notes/context-read-comparison-validity.md)
- Corrected protocol: both arms must see complete content. The scorer checks for no truncation, the expected number of model responses for reads, reads before the first edit, and no undeclared command. Protocol breaks are recorded as failed with cost and are not retried. — [§ Step 2](../../field-notes/context-read-comparison-validity.md)
- [measured] Mid-size model, small task, 3 pairs: mean 208,972 vs 191,706 tokens (−8.3%), but pair 3 reversed. Cost $0.145 in both arms. Within-arm spread: two-round about 30k, one-round about 0.5k. Large model: 2 pairs, mean −8%, one pair +1,744. Larger task, 3 pairs: one-round **+9.8%** tokens and +5% cost; pairs disagreed in direction. Total study cost is reported per combination, for example $1.2496 for 8 jobs. — [§ Step 3, § Step 4](../../field-notes/context-read-comparison-validity.md)
- Lessons in author's words: "Check what the model was shown before comparing what it spent." "Compare the difference with the variation inside one arm." "Tokens are not cost." — [§ Lessons and trade-offs](../../field-notes/context-read-comparison-validity.md)

**16. code-specs-for-agent-assisted-development (Ackerman666; personal experience)**
- Process: openspec specs per module. At intervals, several lower-tier models explore the code, discuss, and a higher-tier model summarizes and files the result. Mermaid diagrams, pseudocode, ASD-STE100 rewrite. Case 1 [observed]: specs showed existing validation already checked Module B's outputs, so it was reused. Case 2 [observed incident, alternative untested]: without specs, an agent built a duplicate semaphore HAL lock beside an existing mutex HAL. — [§ How I set this up, § Real cases](../../field-notes/code-specs-for-agent-assisted-development.md)
- Caveat [interpretation]: "Outdated or unchecked specifications can give people and agents more false confidence than no specifications at all." — [§ Limits and open questions](../../field-notes/code-specs-for-agent-assisted-development.md)

**17. openwrt-directory-selection (@owenlili; personal experience)**
- Mechanism: `.github/copilot-instructions.md` (always attached) plus `.github/instructions/*.instructions.md` attached by `applyTo` glob. Read/skip directory lists (skip `build_dir`) plus one-time directory summaries. Example [observed]: two boot logs each numbered entries from 1, so IDs 1–2 were overwritten. A shared counter fixed it. No controlled comparison. — [§ How I set this up, § One example](../../field-notes/openwrt-directory-selection.md)
- Open question: should the read/skip list depend on problem type? "A directory that is noise for one kind of problem may hold the evidence for another." — [§ Open question](../../field-notes/openwrt-directory-selection.md)

**18. skill-layering (Ackerman666; personal experience; document comparison only)**
- Three layers: entry `SKILL.md` (stage entry points and shared constraints), stage files `references/{survey,design,plan,implement}.md` (inputs, steps, skill references, outputs, next-stage conditions), and skill files (methods such as TDD and Grilling). The stage file says *when* to use TDD; the TDD skill says *how*. No tasks were run. Proposed metrics: files changed per skill update, and whether agents read required files and follow completion conditions [proposal]. — [§ After, § Lessons and trade-offs, § Limits and open questions](../../field-notes/skill-layering.md)

### Inferences
- [my inference] Across the control notes, the recurring heuristic is to put a decision with code when the route or condition can be enumerated in advance, and with the model when it depends on open-ended meaning. The notes treat it as a step-by-step question, not a whole-system label. alert-investigation, pdf-document-extraction, choosing-fixed-workflow, fixed-workflow-or-model-decision, and agent-owns-one-step all state versions of it.
- [my inference] Three notes (alert-investigation, auditor, cheap-model-first) separately say that a validator checking shape or parameters does not establish meaning or justification. That makes it a strong theme for a project's evaluation layer.

### Gaps
- Exact latency, correctness, and routing figures for choosing-fixed-workflow and fixed-workflow-or-model-decision are private. Their datasets are unavailable.
- The retrieval-changes eval set and the cheap-model receipts are unpublished. Only the method and summary numbers can be copied.

---

## Q2. Which mechanisms fit in under ~300 lines of Python with a deterministic stub LLM, and which need a real model or private data

### Takeaway
Most mechanisms are deterministic code around one or two model judgments, so a stub that returns scripted or rule-based outputs can drive them. Some things cannot be stubbed meaningfully: the *empirical* findings (latency halving, the 65% vs 100% pass rates, the 31/16 rescue counts, token variance) and semantic judgments whose difficulty is the point (Auditor field location, intent meaning). Those need a real model, ideally a local Ollama model as the repo's examples already use, or should be presented as "replay the author's published numbers."

### Cited Findings
- The two-stage router's code is fully specified (regexes, the `[:200]` truncation, the 1.0 s `asyncio.wait_for`, the JSON regex, the CHAT fallback, `tool_map`). A stub classifier with a configurable sleep reproduces the timeout and fallback path. Schema-token counting needs only `json.dumps` length. — [two-stage-intent-routing § Stage 2, § Dynamic toolset injection](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
- The escalation algorithm is fully specified: a structural check on line count, digits per line, and currency symbols; a shared budget; one escalation; and an offline-replay method from recorded durations with `i % 2` fallback pairing. — [cheap-model-first-escalation § How the budget estimates were computed](../../field-notes/cheap-model-first-escalation.md)
- RRF with K-truncation before fusion and the stable-sort tie-break has an exact expected output (`[A,F,B,C,G]`) usable as a unit test. — [retrieval-changes § Why K mattered more than expected](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- qmd's RRF + weights + bonus + blend has worked numbers (A=0.0828, B=0.0679, C=0.0923; first place ≥ 0.75; 11th ≤ 0.636), and its chunk scoring formula and base-score table are exact. — [qmd § 2, § 6, § 7](../../field-notes/qmd-local-hybrid-search-for-agents.md)
- The research-loop control flow is defined by the `is_sufficient OR count >= max_research_loops` edge with default cap 2. A stub reflection that returns scripted `is_sufficient` and `follow_up_queries` exercises every case in the note's proposed test table. — [gemini-langgraph § What the code does, § How to evaluate a change](../../field-notes/gemini-langgraph-research-agent.md)
- Slide layout checks are pure geometry (the 1280×720 slide; 880+432=1312 gives 32 px out of bounds) plus a 3-attempt stop rule. — [html-slide-layout-checks § Approach and evidence](../../field-notes/html-slide-layout-checks.md)
- BM25 is available as a tiny pure-Python dependency: `rank_bm25`'s `BM25Okapi` takes a list of token lists, and "this package doesn't do any text preprocessing". — [rank_bm25 README](https://raw.githubusercontent.com/dorianbrown/rank_bm25/master/README.md)
- The existing `first-agent` loop takes an injectable `chat(messages)` callable, so a stub returning `{"content":..., "tool_calls":[...]}` dicts drops in without changes. Live mode uses Ollama `qwen2.5:3b` at temperature 0. — [examples/first-agent/agent.py](../../examples/first-agent/agent.py) (`run(question, chat, ...)`, `ollama_chat`)
- The parser pipeline's lesson that the executor's own success signal is not success (exit code 0 on model failure, self-reported new/fix) can be reproduced by a fake agent that misreports. Its real history (199 PRs) is private. — [agent-owns-one-step § Lessons and trade-offs](../../field-notes/agent-owns-one-step-parser-pipeline.md)
- Context-read validity depends on real token accounting and caching. The truncation confound can be simulated with a tool-output cap. The token and cost variance figures come only from real CLIs. — [context-read-comparison-validity § Step 1, § Step 3](../../field-notes/context-read-comparison-validity.md)

### Inferences
- [my inference] **Stub-friendly (deterministic, ≤300 LOC each):** two-stage router + tool gating; cheap-first escalation with structural check and budget replay; RRF variants (plain, K-truncated, qmd-weighted with bonus, position-aware blend); qmd break-point chunker; a LangGraph-style reflection loop with cap; slide/bbox checker with 3-strike escalation; alert→skill whole-file loading + param pass-forward + validator + approval gate; parser-pipeline "edges in code" validator (recompute new/fix, reject forbidden type, check `stopReason`, fixture-length check); the pdf-extraction "model picks next check" loop with action allowlist and limits; skill layering (entry → stage → skill file loading) and path-scoped instruction attachment (`applyTo` globs, read/skip lists).
- [my inference] **Needs a real model for the lesson to land:** the monolithic-tools false-positive behavior ("Is 1,500 yen expensive…" triggering `add_expense`); Auditor's free-form field location; query framing hurting embeddings (needs real embeddings, though a small local embedding model or even a bag-of-bigrams vector can show it qualitatively); the 65%-vs-mid pass rates; the "reminder is not control" effect.
- [my inference] **Not reproducible (private data or production):** the latency halving, the Tabiji production telemetry, the logged-turn eval set, receipt images, the parser PR history, and the business-records experiment. A project should use synthetic corpora and logs that are clearly labeled synthetic, and quote the authors' numbers only as reference points.
- [my inference] The bigram keyword ranker from retrieval-changes (character bigrams with a title boost) is easy to implement and also demonstrates the IDF-on-bigrams caveat on a CJK toy corpus.

### Gaps
- No note publishes its eval set, so no learner can reproduce the authors' exact numbers. The projects can reproduce mechanisms and experiment *shapes* only.
- I did not verify that a small local embedding model reproduces the framing effect. That would need an experiment.

---

## Q3. Experiment designs a learner could copy

### Takeaway
The notes contain five reusable evaluation designs: (1) paired before/after replay on a fixed logged set, reported as rescued/broken with McNemar; (2) paired real-API arms on matched inputs with cost per attempt, including failures; (3) offline budget replay from recorded per-call durations; (4) a protocol validity check before comparing arms (was the model shown the same thing?) plus within-arm variance; (5) separate-level routing tests with scripted reflection outputs. Each one maps onto a small harness.

### Cited Findings
- **Rescued/broken + McNemar:** the router change was reported as 31 rescued vs 16 broken with χ²=4.17; the first, buggy measurement was 40/12 with χ²=14.0; the framing strip was 5/2. "Report rescued and broken turns, not just the net rate." — [retrieval-changes § Changes that moved the metric, § Lessons and trade-offs](../../field-notes/retrieval-changes-measured-on-logged-turns.md). [my inference, verified arithmetic] These χ² values match McNemar *with continuity correction*: (|31−16|−1)²/47 = 4.17 and (|40−12|−1)²/52 = 14.02. Without correction, 31/16 gives 4.79. This is a concrete unit test for a learner's implementation.
- **Logged-turn proxy with stated bias:** the target is the page the logged answer cited. The proxy favors the old configuration and excludes "not covered" turns. Compare only against the baseline from the same run. — [retrieval-changes § The metric](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- **Invariance test after review:** "A test now asserts that the output does not depend on how deep the caller retrieves." — [retrieval-changes § A gain that shrank after code review](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- **No held-out set:** the same turns were used to choose variants and report them. The author flags the overfitting risk. — [retrieval-changes § Limits and open questions](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- **Paired arms on matched inputs with cost:** 8 recognized-text inputs × 5 small and 2 mid runs per method, 112 runs, $0.75. Pass rate and cost per translation are reported together. — [cheap-model-first-escalation § Experiments](../../field-notes/cheap-model-first-escalation.md)
- **Retry recovery estimate by pairing:** pair each failure with the next recorded attempt on the same input, wrapping around (7 of 13 recovered). — same §
- **Offline budget replay:** start a fallback only if recognition + failed small call + fallback duration fits the budget. Cost includes failed small calls. The author warns that the replay knows durations the shipped rule does not, and that reused fallback observations are not independent. — [cheap-model-first-escalation § How the budget estimates were computed](../../field-notes/cheap-model-first-escalation.md)
- **Protocol validity before comparison:** rebuild each run from its event log. Check model-visible completeness (no truncation), the number of read rounds, and reads before the first edit. Protocol breaks are failed and costed, not retried. Report failed and setup runs separately. — [context-read-comparison-validity § Step 1, § Step 2, § Step 4](../../field-notes/context-read-comparison-validity.md)
- **Within-arm variance:** for example, two-round runs spanned about 30k tokens while one-round spanned about 0.5k. Pair differences changed direction. — [context-read-comparison-validity § Compare the difference with the variation inside one arm](../../field-notes/context-read-comparison-validity.md)
- **Per-case averaged percentiles:** average repeated durations per case, then take p50/p95 across cases. Errors count their actual elapsed time. The author notes this hides run-to-run variance. — [choosing-fixed-workflow § Observed results, § Limits](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
- **Controlled routing tests with scripted model outputs:** feed known summaries and reflection outputs and record the chosen edge. Keep this separate from live answer-quality checks. — [gemini-langgraph § How to evaluate a change](../../field-notes/gemini-langgraph-research-agent.md)
- **One-setting-at-a-time retrieval sweeps** over a query set covering exact ID, paraphrase, cross-chunk, and unanswerable queries. — [ragflow § How to evaluate a change](../../field-notes/ragflow-hybrid-retrieval.md)
- **Confound accounting:** the fixed-workflow-or-model-decision experiment lists what an isolating design would need (same model with the same raised limits; same model and limits with only the checks removed). — [fixed-workflow-or-model-decision § Later: most checks came out](../../field-notes/fixed-workflow-or-model-decision.md)
- **Failure-reproducing eval cases** that check evidence/params, analysis, and action justification separately and allow different valid tool orders [proposal]. — [alert-investigation § Current review and next step](../../field-notes/alert-investigation.md)
- The course concept pages frame these designs: Hit@k / Recall@k / MRR/nDCG / answer-and-citation review as separate checks, including unanswerable cases — [concepts/retrieval-evaluation-and-grounding.md § Evaluate the stages separately](../../concepts/retrieval-evaluation-and-grounding.md); shape / meaning / authority as three distinct checks — [concepts/structured-output-and-validation.md § Three distinct checks](../../concepts/structured-output-and-validation.md).

### Inferences
- [my inference] A single `eval/` helper module (about 80 LOC) could provide `paired_compare(before, after) -> rescued, broken, mcnemar_cc` plus `pass_rate_with_cost` and `within_arm_spread`. Both proposed modules could reuse it, and the learner would practice the notes' reporting habits instead of reporting a net percentage.
- [my inference] Building a "buggy first implementation" into the project (for example, deeper candidate lists silently changing the no-pin ranking, or a sticky chunk dropped) lets the learner experience "a gain that shrank under review" directly.

### Gaps
- No note reports confidence intervals. Only McNemar (retrieval-changes) is given as a significance test. Variance elsewhere is shown as ranges.

---

## Q4. Existing scaffolding in `examples/` and concept pages that fit

### Takeaway
The repo already has four standard-library-only Python examples with a mock or replay mode and one LangGraph notebook with stubbed model steps. `first-agent` (injectable `chat` callable, Ollama live mode, `--replay`) is the natural base for a control-routing module. `langgraph-orchestration` (conditional edges, `interrupt` for human approval, no API key needed) is the base for the alert/research-loop graph. No retrieval example exists yet, so a retrieval module would be new code.

### Cited Findings
- `examples/first-agent`: a local model (Ollama `qwen2.5:3b`) proposes tool calls; the program validates, runs, and appends results; `MAX_TURNS=6`; `--replay` prints a recorded run with no Ollama needed. Python 3.9+, standard library only. — [examples/first-agent/README.md](../../examples/first-agent/README.md); `run(question, chat, max_turns, on_event)` accepts any `chat` function — [examples/first-agent/agent.py](../../examples/first-agent/agent.py)
- `examples/react-trace`: a "scripted illustration, no LLM call". Fixed Python rules choose passages and stopping (strict vs eager reading rules; "insufficient evidence" outcomes). A test compares the README output block with a fresh run. — [examples/react-trace/README.md](../../examples/react-trace/README.md)
- `examples/langgraph-orchestration`: a notebook rebuilding the Lecture 5 calendar workflow. "You don't need a model API key"; model steps are "simple Python stand-ins". Section 6 pauses for human approval using `InMemorySaver`, `interrupt`, and `Command`. Pinned with uv (langgraph 1.2.25). — [examples/langgraph-orchestration/README.md](../../examples/langgraph-orchestration/README.md); imports seen in `langgraph_orchestration.ipynb`.
- `examples/fail-closed-critic`: `lab.py selftest` / `report` / `run`, with recorded `results.jsonl` and fixed-seed injected failures (25%). This is a pattern for "recorded results + injected failures + selftest". — [examples/fail-closed-critic/README.md](../../examples/fail-closed-critic/README.md)
- `examples/queue-risky-step`: `queue_rule.py demo` / `selftest`, standard library only. It models a guard rule (run / ask / queue). — [examples/queue-risky-step/README.md](../../examples/queue-risky-step/README.md)
- Concept pages that frame these notes:
  - [workflows-vs-agents](../../concepts/workflows-vs-agents.md): Lecture 6's "Where does the control flow lie?" spectrum.
  - [structured-output-and-validation](../../concepts/structured-output-and-validation.md): shape, meaning, authority.
  - [agent-harness-design](../../concepts/agent-harness-design.md): what the harness decides.
  - [workflow-composition-patterns](../../concepts/workflow-composition-patterns.md): evaluator-optimizer needs a criterion and a stopping rule, as cited by cheap-model-first.
  - [learning-and-selecting-tools](../../concepts/learning-and-selecting-tools.md): tool gating.
  - [evaluating-tool-use](../../concepts/evaluating-tool-use.md).
  - [evaluation-uncertainty-and-cost](../../concepts/evaluation-uncertainty-and-cost.md).
  - [lexical-dense-and-hybrid-retrieval](../../concepts/lexical-dense-and-hybrid-retrieval.md): BM25 / DPR / ColBERT table; RRF "merges *ranks*"; cross-encoder rerank as a second stage; `ERR-42` vs "OOM" example.
  - [retrieval-evaluation-and-grounding](../../concepts/retrieval-evaluation-and-grounding.md): Hit@k, Recall@k, MRR/nDCG, unanswerable cases.
  - [agentic-retrieval-and-stopping](../../concepts/agentic-retrieval-and-stopping.md).
  - [retrieval-units-and-indexing](../../concepts/retrieval-units-and-indexing.md).
  - [context-engineering](../../concepts/context-engineering.md).
  - [prefill-decode-and-kv-cache](../../concepts/prefill-decode-and-kv-cache.md): schema prefill cost, cited by two-stage routing.
  - [durable-execution-and-retries](../../concepts/durable-execution-and-retries.md).
  - Each note's "Course connections" header lists these. Headings were verified with grep.
- STUDY_GUIDE question paths that already group these notes: "Diagnosing missing evidence" (RAGFlow), "Selective context", "Retrieval and stopping", and the control-flow reading route step 4 (choosing-fixed-workflow). — [STUDY_GUIDE.md](../../STUDY_GUIDE.md) (lines 29, 65, 157–173, 223–227)

### Inferences
- [my inference] Module A (control) can extend `first-agent`'s `run(question, chat)` signature. Add a `StubChat` keyed on message content and a router/gating layer before the loop. Keep the `--replay`/`--live` dual mode and the README "recorded output block checked by test" convention from react-trace.
- [my inference] The research loop (gemini note) and alert approval (alert note) fit the `langgraph-orchestration` notebook's style. The research-loop logic is small enough to implement in plain Python too, so LangGraph should be optional rather than a hard dependency.
- [my inference] Module B (retrieval) should follow the fail-closed-critic shape: `selftest` / `report` / `run --live`, a recorded JSONL of "logged turns", and fixed seeds.

### Gaps
- I did not open the notebook cells beyond imports. I did not check whether `examples/` has a shared test runner or CI requirement beyond per-example tests. The AGENTS.md MIT license for `examples/` applies to new code.

---

## Q5. Lecture guides each note links to

### Takeaway
The control notes cluster on Lectures 1, 5 and 6 (workflows vs agents, LangGraph, design patterns), with 4 (tool use), 2 (inference), 15 (combined graders) and 17 (wrong action/report) for specific notes. The retrieval notes cluster on Lecture 3, and the context notes on Lectures 2 and 6 (context engineering, context-management patterns). One note (cheap-model-first-escalation) links only concept pages.

### Cited Findings
Extracted by grepping each note file for `lectures/*.md` links:
- alert-investigation: 01, 02, 03, 04, 05 — [file](../../field-notes/alert-investigation.md)
- pdf-document-extraction: 01 (compound systems and control; slide 56) — [file](../../field-notes/pdf-document-extraction.md)
- auditor-event-extraction: 01 (tool use; compound systems and control) — [file](../../field-notes/auditor-event-extraction.md)
- choosing-fixed-workflow-over-plan-first-agent: 06 (Parts 1–3; PDF pp. 9–12, 17–18, 32–54) — [file](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
- fixed-workflow-or-model-decision: 06 (Part 1), 09 (optimization: "what benefits are we looking for") — [file](../../field-notes/fixed-workflow-or-model-decision.md)
- agent-owns-one-step-parser-pipeline: 01c (workflow and agent examples), 05 (open-source harnesses; harness changes results; failures visible), 06 (Part 1; Pi case study), 17 (wrong action; wrong report) — [file](../../field-notes/agent-owns-one-step-parser-pipeline.md)
- two-stage-intent-routing-and-dynamic-tool-gating: 02 (inference, slides 119–148), 04 (tool use) — [file](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
- cheap-model-first-escalation: no lecture file links; concept pages only (workflow-composition-patterns, feedback-grounded-revision, structured-output-and-validation, evaluation-uncertainty-and-cost, durable-execution-and-retries). It mentions "Lecture 5's discussion of retries versus waits" without a link. — [file](../../field-notes/cheap-model-first-escalation.md)
- gemini-langgraph-research-agent: 05 (Part 3 LangGraph; agent-loop edge decision) — [file](../../field-notes/gemini-langgraph-research-agent.md)
- html-slide-layout-checks: 15 (combine graders; p. 23 "All must pass"; p. 16 prescriptive tests), 06 (Part 1, p. 12) — [file](../../field-notes/html-slide-layout-checks.md)
- ragflow-hybrid-retrieval: 03 (Parts 2, 3, 5; slide 49 RRF) — [file](../../field-notes/ragflow-hybrid-retrieval.md)
- qmd-local-hybrid-search-for-agents: 03 (four-stage view; chunking; contextual retrieval; hybrid search and reranking; who decides when to search; Part 5; slides 49–50), 04 (MCP host-client-server) — [file](../../field-notes/qmd-local-hybrid-search-for-agents.md)
- retrieval-changes-measured-on-logged-turns: 03 (hybrid search and reranking; what a better retriever means; BM25 baseline), 13 (keep testing distinct from optimization) — [file](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- course-pdfs-parsed-once-for-agents: 06 (Part 4 context management; memory offloading; context isolation p. 69); also Lecture 2 slides 166–167 via a direct PDF link — [file](../../field-notes/course-pdfs-parsed-once-for-agents.md)
- context-read-comparison-validity: 05 (evaluate the task you actually have), 06 (observation masking) — [file](../../field-notes/context-read-comparison-validity.md)
- code-specs-for-agent-assisted-development: 02 (context engineering, slides 163–171), 06 (Part 4; pp. 59, 64, 69, 70) — [file](../../field-notes/code-specs-for-agent-assisted-development.md)
- openwrt-directory-selection: 02 (context engineering; context rot, slides 163–164) — [file](../../field-notes/openwrt-directory-selection.md)
- skill-layering: 07 (skill files for selective loading), 06 (Part 4) — [file](../../field-notes/skill-layering.md)

### Inferences
- [my inference] A control module's README should point at Lecture 6 Part 1, Lecture 5 Part 3, and Lecture 1 "compound systems and control". A retrieval module should point at Lecture 3 Part 3 (slide 49 RRF; slide 50 cross-encoder), and its context part at Lecture 2 (context engineering) and Lecture 6 Part 4.

### Gaps
- I did not open the lecture files themselves to confirm anchors resolve. The links are as written in the notes.

---

## Q6. Candidate project modules covering these 18 notes

### Takeaway
Two modules, each runnable on a laptop in `--stub` (deterministic, no network) and `--live` (Ollama or a hosted API) modes, cover the mechanisms and evaluation habits of all 18 notes. **Module A, "Who decides the next step?"**, is a travel/ops assistant harness: router, tool gating, fixed dispatch, escalation, a capped reflection loop, and validators at the edges. **Module B, "What reaches the prompt?"**, is a hybrid retrieval and context lab: BM25/bigram + vector + RRF variants, a qmd-style chunker and blend, a logged-turn replay with rescued/broken + McNemar, and a context-delivery validity check. Each item below is my design proposal grounded in the cited notes, not something the notes built.

### Cited Findings
(The mechanisms each exercise reproduces, with their sources.)

**Module A: control-placement harness (about 4 parts × ≤300 LOC)**

- **A1, two-stage router + tool gating:**
  - Stage-1 regex with a greeting length cap and a price-inquiry exclusion; Stage-2 stub classifier (`[:200]` input, 1.0 s `wait_for`, JSON regex, CHAT fallback); `tool_map` with schema-token counting. Include a COMPOSITE label and the negation false positive ("I don't want to log an expense"). — [two-stage-intent-routing](../../field-notes/two-stage-intent-routing-and-dynamic-tool-gating.md)
  - Add a multi-label handoff short-circuit and parallel intent workers with allowlisted tools, instead of a ReAct loop. — [choosing-fixed-workflow § The current workflow](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
  - Exercise: compare monolithic vs gated per-case latency (simulated by token count) using per-case-averaged p50/p95, then raw-run p95. This mirrors the author's own open question. — [choosing-fixed-workflow § Observed results, § Limits](../../field-notes/choosing-fixed-workflow-over-plan-first-agent.md)
- **A2, cheap-first escalation with a structural check and a budget:**
  - The structural check covers line count, digits per line, and currency symbols. Escalate once if time remains. Run an offline replay over a JSONL of recorded (duration, pass, tokens) per call, with budgets of 30, 40 and 45 s. Report pass rate *and* cost per attempted scan, including failures. Add a worst-case cost calculator (rate limit × slots). — [cheap-model-first-escalation](../../field-notes/cheap-model-first-escalation.md)
  - Include a "wrong meaning passes the check" case, so the learner sees shape vs meaning. — [structured-output-and-validation](../../concepts/structured-output-and-validation.md)
- **A3, a capped reflection loop and a bounded evidence-check loop:**
  - A LangGraph or plain-Python `generate_query → fan-out → reflect → (is_sufficient OR count>=2) → finalize` graph with a scripted reflection stub. The 5 proposed routing tests become pytest cases, including the empty-fan-out case. — [gemini-langgraph](../../field-notes/gemini-langgraph-research-agent.md)
  - Variant: the PDF-extraction "model picks next check" loop over the fictional report's 4 uncertainty types, with an action allowlist, a step limit, "no new evidence" stopping, and human-review output. — [pdf-document-extraction](../../field-notes/pdf-document-extraction.md)
  - Variant: the slide checker with geometry (1280×720, the 32 px out-of-bounds case), overlap treated as evidence only, and a 3-attempt stop. — [html-slide-layout-checks](../../field-notes/html-slide-layout-checks.md)
- **A4, decisions at the edges:**
  - Alert flow: code maps alert→skill (whole Markdown file loaded), passes known params forward vs lets the model re-derive them (a stub that mis-fills a param shows the difference), a verifier on values, and a human approval gate (LangGraph `interrupt` as in `langgraph-orchestration`). — [alert-investigation](../../field-notes/alert-investigation.md)
  - Eval cases check evidence/params, analysis, and action justification separately. — [alert-investigation § Current review and next step](../../field-notes/alert-investigation.md)
  - Parser-pipeline-style post-run validator: ignore the agent's self-reported new/fix and recompute it; reject a forbidden output type; treat exit 0 with a failed `stopReason` as failure; flag fixture text under 50 characters; run a "CI check vs production signal" disagreement scenario. — [agent-owns-one-step](../../field-notes/agent-owns-one-step-parser-pipeline.md)
  - Auditor-style field extraction (a URL-embedded `fileid-123`) with a golden set across 3–4 synthetic upstream formats. This shows a shape-valid but meaning-wrong record (host ID vs file ID). — [auditor-event-extraction](../../field-notes/auditor-event-extraction.md)
  - "Reminder vs block" toggle: a stub model that ignores an appended reminder but is stopped by a blocking check. — [fixed-workflow-or-model-decision § A reminder from code did not move the decision](../../field-notes/fixed-workflow-or-model-decision.md)
  - "Move a step back": a duplicate-name check that the model asks the user about, versus a code read filtered by name. — [fixed-workflow-or-model-decision § What moved steps to the model](../../field-notes/fixed-workflow-or-model-decision.md)

**Module B: retrieval and context lab (about 4 parts × ≤300 LOC)**

- **B1, hybrid retrieval with fusion variants:**
  - Keyword ranker: `rank_bm25` [BM25Okapi](https://raw.githubusercontent.com/dorianbrown/rank_bm25/master/README.md) or character bigrams with a title boost.
  - Vector ranker: a stub (hashed bag-of-words or bigram cosine) or, in live mode, a local embedding model.
  - Fusion: plain RRF k=60; K-truncated-before-fusion RRF with a stable keyword-first tie-break (unit test `[A,F,B,C,G]`); qmd weighted RRF (original ×2, bonus +0.05 / +0.02, top 40) with the A/B/C worked example as a test; and qmd's position-aware blend (75/25, 60/40, 40/60) with a property test that rank 1 cannot be displaced.
  - Sources: [retrieval-changes](../../field-notes/retrieval-changes-measured-on-logged-turns.md), [qmd](../../field-notes/qmd-local-hybrid-search-for-agents.md), [lexical-dense-and-hybrid-retrieval](../../concepts/lexical-dense-and-hybrid-retrieval.md)
  - Contrast with RAGFlow's weighted-score fusion, where the UI weight is not applied at candidate fusion for non-Infinity engines, and the 0.2 threshold and Top cutoffs. — [ragflow](../../field-notes/ragflow-hybrid-retrieval.md)
- **B2, chunker + query set:**
  - qmd break-point chunker (base-score table, squared-distance decay, fence skipping, 2,700/405/600 characters) and the `title: … | text: …` prefix. — [qmd § 2, § 3](../../field-notes/qmd-local-hybrid-search-for-agents.md)
  - RAGFlow-style query set: exact ID `INC-4821`, a paraphrase, a cross-chunk question, and an unanswerable question. Report Hit@k / Recall@k / MRR, and show the unanswerable query still scoring ≥ 0.75 under the blend. — [ragflow § How to evaluate a change](../../field-notes/ragflow-hybrid-retrieval.md); [qmd § Fusion weights, the bonus, and the blend](../../field-notes/qmd-local-hybrid-search-for-agents.md); [retrieval-evaluation-and-grounding](../../concepts/retrieval-evaluation-and-grounding.md)
- **B3, logged-turn replay:**
  - A synthetic `logged_turns.jsonl` with a cited page per turn and sticky follow-ups. Replay K=3/4/5, question-framing strip (vector half only), and a stub page router that pins ≤ 2 pages.
  - Report rescued/broken + McNemar with continuity correction (tests: 31/16 gives 4.17, 40/12 gives 14.02).
  - Ship a deliberately buggy "deeper candidate list" path, so the no-pin ranking changes and the gain shrinks under review, plus the "output independent of retrieval depth" invariance test.
  - Show token cost per K (input tokens ≈ chunk text), so that "a cost cut is also a retrieval change."
  - Source: [retrieval-changes](../../field-notes/retrieval-changes-measured-on-logged-turns.md)
- **B4, context delivery:**
  - Parse-once library with `list` / `toc` / `get` / `render` and `<page N>` / `<visual>` markers, plus actionable error messages. — [course-pdfs-parsed-once](../../field-notes/course-pdfs-parsed-once-for-agents.md)
  - Path-scoped instruction attachment (always-on file + `applyTo` globs + read/skip directory list + one-time directory summaries). — [openwrt-directory-selection](../../field-notes/openwrt-directory-selection.md)
  - Layered skills (entry → stage → skill files), with a counter of how many bytes enter context per stage and how many files change on a skill update (the author's proposed metric). — [skill-layering § Limits and open questions](../../field-notes/skill-layering.md)
  - Spec-first context: a module spec file that tells the stub agent about an existing mutex interface, so it does not create a duplicate. — [code-specs](../../field-notes/code-specs-for-agent-assisted-development.md)
  - Validity harness: compare one-round vs two-round reads under a tool-output truncation cap. The scorer rejects runs where model-visible output was truncated. In live mode, report within-arm spread across ≥ 3 runs per arm and count failed and setup runs with their cost. — [context-read-comparison-validity](../../field-notes/context-read-comparison-validity.md)

### Inferences
- [my inference] Coverage map. Module A covers alert-investigation, pdf-document-extraction, auditor-event-extraction, choosing-fixed-workflow, fixed-workflow-or-model-decision, agent-owns-one-step, two-stage-routing, cheap-model-first, gemini-langgraph, and html-slide-layout-checks (all 10 control notes). Module B covers ragflow, qmd, retrieval-changes, course-pdfs, context-read-comparison-validity, code-specs, openwrt, and skill-layering (all 8 context notes). The two modules share one `eval/` helper (paired rescued/broken + McNemar, pass-rate-with-cost, within-arm spread) and one `StubLLM` with scripted responses keyed by prompt pattern.
- [my inference] Interview framing per module. A: "Where should this decision live, and how would you enforce it?" (block vs remind; validator vs approval; who measures success). B: "Your RAG answer is wrong. Was the source missing, not retrieved, not in the prompt, or misused? How would you prove a retrieval change helped?" (rescued/broken, proxy bias, held-out set, re-measure after review).
- [my inference] Each exercise should print a "source type" banner distinguishing the field note's measured numbers (quoted, private) from the learner's synthetic results, following AGENTS.md.
- [my inference] The live mode can reuse first-agent's Ollama `/api/chat` call (`qwen2.5:3b`, temperature 0, seed 1). The monolithic-vs-gated tool false-positive comparison and the query-framing embedding effect are the two experiments most worth running live, because stubs would just encode the answer.

### Gaps
- Line counts per part are estimates. Nothing was implemented or run for this research.
- Whether a 3B local model reproduces the monolithic-tool false positives ("Is 1,500 yen expensive…") at a visible rate is untested. The note's 4.6% baseline came from a different (flagship) model on 500 private synthetic queries.
- `rank_bm25` is an extra dependency. A standard-library BM25 (about 30 LOC) would keep the repo's "standard library only" convention used by first-agent, fail-closed-critic, and queue-risky-step.
