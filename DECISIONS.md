# Decisions

## 2026-12-14: Use direct-code-first cleanup with a 50% cap

- **Decision:** Structure `static-text-hygiene` as Overview, Prerequisites, Execution Steps, Examples, and Limitations. Prefer direct code and canonical artifacts over summaries, remove text likely to expire within two hours, and never cut more than 50% of tracked non-code text in one cleanup.
- **Context:** The skill should focus on repositories with excessive Markdown, comments, and non-code text. The user requested concrete examples and a hard deletion boundary.
- **Alternatives considered:** Keep the abstract relevance-gate format; retain model-evaluation guidance; apply cleanup without a quantitative cap.
- **Why rejected:** The abstract format obscures the intended action. Model-evaluation guidance is outside the requested four principles. An uncapped cleanup can remove too much context in one pass.
- **Status:** ACTIVE

## 2026-12-14: Make static-text hygiene one cleanup step

- **Decision:** Use one self-contained `Clean up` operation. Remove audit and fix modes, selective reference loading, and separate rule files. Keep the essential authority, evidence-preservation, artifact, validation, and research safeguards directly in `SKILL.md`.
- **Context:** Static-text hygiene should perform cleanup directly rather than orchestrate progressive disclosure. The user explicitly selected cleanup-only behavior.
- **Alternatives considered:** Keep audit, fix, and selective modes; keep one workflow with optional dry run; retain separate audit and research references.
- **Why rejected:** Multiple modes and reference-loading rules add ceremony to a bounded cleanup task. A single operation makes activation and completion easier to predict.
- **Status:** ACTIVE

## 2026-12-12: Use progressive disclosure for static-text hygiene

- **Decision:** Keep the `static-text-hygiene` workflow concise in `SKILL.md`. Put classification and artifact rules in `references/audit-rules.md`, and put evidence with explicit boundaries in `references/research-basis.md`. Load each reference only when its decision criteria apply.
- **Context:** Static-text hygiene spans comments, docstrings, agent context files, Markdown, and Architecture Decision Records. Always loading all rules and research would duplicate guidance, crowd task context, and mix operational procedure with evidence.
- **Alternatives considered:** Keep one monolithic skill file; load both references for every task; reduce the workflow to a single repository instruction.
- **Why rejected:** A monolithic file repeats detail during simple fixes. Loading both references defeats selective retrieval. One repository instruction cannot express the audit and fix judgments, evidence boundaries, and artifact-specific traps.
- **Status:** SUPERSEDED by 2026-12-14: Make static-text hygiene one cleanup step

## 2026-12-13: Make repository-wide static-text cleanup exhaustive

- **Decision:** Add a repository-sweep path that inventories every maintained static-text item in the target repository and removes every item that fails the relevance gate. Preserve required contracts, safety constraints, canonical instructions, and decision history.
- **Context:** A whole-repository cleanup must cover all maintained comments, docstrings, Markdown, agent context, TODOs, and decision records rather than sampling a few files. Literal blanket deletion would also remove text that defines behavior or protects trust boundaries.
- **Alternatives considered:** Sample representative files; delete every comment and Markdown file without classification; keep the skill limited to known items and changed files.
- **Why rejected:** Sampling cannot establish repository-wide coverage. Blanket deletion can break contracts, security guidance, and historical traceability. The existing limited paths do not satisfy an explicit whole-repository target.
- **Status:** ACTIVE

## 2026-12-13: Reduce static-text skill overhead after the mini experiment

- **Decision:** Put the most failure-sensitive defaults in `SKILL.md`. Load `audit-rules.md` only for repository sweeps, unclear classifications, or unresolved artifact-specific rules. Load `research-basis.md` only for skill-policy, research, or cited-evidence questions. Remove operational observations from active guidance by default.
- **Context:** The 16-run GPT-5.6 Sol Fast experiment showed a small consistency benefit but only three wins in eight comparisons. The candidate made better decisions about volatile measurements, while repeated reference reads added cost to otherwise clear cases.
- **Alternatives considered:** Keep the existing load rules; remove the reference entirely; add more detailed instructions to the main skill.
- **Why rejected:** Existing rules preserve avoidable overhead. Removing the reference would weaken repository sweeps. Adding broad detail to the main skill would undermine progressive disclosure.
- **Status:** SUPERSEDED by 2026-12-14: Make static-text hygiene one cleanup step

## 2026-12-14: Keep cleanup evidence outside the target repository

- **Decision:** Make static-text cleanup deletion-first. Keep detailed cleanup evidence outside the target repository by default, keep root instructions small, maintain one concise active-decision index when needed, and avoid repeated implementation-status notes.
- **Context:** Experiments showed that cleanup reports and repeated explanatory replacements can add new context, cause agents to scan more files, and hide the benefit of removing stale text.
- **Alternatives considered:** Commit cleanup reports beside source files; replace every removed statement with an explanation; keep full decision history in active context.
- **Why rejected:** These approaches preserve or increase context volume. They can make the cleaned repository more expensive to use even when the stale facts are gone.
- **Status:** ACTIVE

## 2026-12-14: Measure static-text efficacy in three separate phases

- **Decision:** Evaluate Before, Cleaning, and After separately. Use executable task success as the primary outcome. Keep context size, repeat consistency, tools, elapsed time, files read, conflicts, and code churn as secondary outcomes.
- **Context:** Related research separates task quality from inference cost and trace behavior. Combining cleanup work with After performance obscures whether cleaner context helps future tasks.
- **Alternatives considered:** Combine cleanup and implementation cost; use one composite score; rely on instruction compliance without executable tests.
- **Why rejected:** Combined cost answers a break-even question rather than an After-performance question. Composite scores hide trade-offs. Instruction compliance does not establish task success.
- **Status:** ACTIVE

## 2026-12-14: Gate full sweeps by material risk and measurable reduction

- **Decision:** Require a full-sweep applicability gate, explicit authority precedence, retrieval stopping, and measurable context reduction. Support selective cleanup modes and prohibit cosmetic test, docstring, and comment edits.
- **Context:** The benchmark found no task-success improvement from broad cleanup, while cleanup and later implementation could add tools and churn. Full sweeps need a defensible expected benefit.
- **Alternatives considered:** Run full sweeps whenever requested; use a fixed word-count threshold; allow general documentation polishing during cleanup.
- **Why rejected:** Unconditional sweeps can cost more than they save. One threshold does not fit every repository. Cosmetic edits obscure the causal effect and increase churn.
- **Status:** ACTIVE

## 2026-12-14: Require model-specific rollout evidence

- **Decision:** Prefer selective cleanup over unconditional full sweeps, keep canonical contracts retrievable behind indexes, and evaluate cleaned context with the target model and harness before broad rollout.
- **Context:** A 340-agent benchmark found cleaned context improved GPT-5.6 Sol Fast but did not improve Claude Sonnet 5.5. Index-only context failed badly, while partial cleanup often retained accuracy with lower cost.
- **Alternatives considered:** Treat one model result as universal; replace contracts with a short index; default to zero persistent context.
- **Why rejected:** Context effects interacted with the model. Index-only summaries removed necessary applicability detail. Zero persistent context reduced cost but also reduced task success in several conditions.
- **Status:** ACTIVE
