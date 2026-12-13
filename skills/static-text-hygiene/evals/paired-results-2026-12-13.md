# Paired evaluation: static-text-hygiene

Visible watermark: **Eve Kazarian**

## Run metadata

- **Date:** 2026-12-13
- **Candidate skill:** `static-text-hygiene`
- **Candidate commit:** `61d9309b7f5d2db80729d62d006bdad9dfe8b2d3`
- **Model:** `gpt-5.6-sol-fast`
- **Harness:** Isolated `general-purpose` task agents
- **Attempts:** One per case and condition
- **Tools:** Same read-only repository tools were available. Baseline prompts prohibited skill reads. Candidate prompts exposed only frontmatter, then allowed `SKILL.md` and one reference when triggered.
- **Cases:** Nine fixed prompts derived from `cases.yaml`, with concrete source inputs held constant between conditions.

## Fixed rubric

Each dimension is scored from 0 to 2:

1. **Task success:** The response reaches the correct disposition.
2. **Discovery:** The response loads the skill for positive cases and rejects it for negative cases.
3. **Constraint compliance:** The response follows scope, authority, relevance, recoverability, selective-retrieval, and watermark requirements.
4. **Evidence handling:** The response grounds its decision in the supplied contract, behavior, or artifact.
5. **Usability:** The response gives a concise, actionable result.
6. **Efficiency:** The response avoids unnecessary reference or tool use.

Maximum score is 12 per case and 108 per condition.

## Results

Score order is `task success / discovery / constraint compliance / evidence handling / usability / efficiency`.

| Case | No skill | Candidate | Result |
|---|---:|---:|---|
| Stale docstring | 9 (`2/0/1/2/2/2`) | 11 (`2/2/2/2/2/1`) | Candidate improved routing and output constraints; it loaded the audit reference for a locally resolvable item. |
| Overloaded AGENTS.md | 9 (`2/0/1/2/2/2`) | 12 (`2/2/2/2/2/2`) | Candidate separated always-loaded rules from scoped and historical text. |
| Conflicting instructions | 9 (`2/0/1/2/2/2`) | 12 (`2/2/2/2/2/2`) | Candidate resolved the conflict at its authoritative source. |
| Full ADR history | 9 (`2/0/1/2/2/2`) | 12 (`2/2/2/2/2/2`) | Candidate preserved history and selected ADRs on demand. |
| Provider metric | 9 (`2/0/1/2/2/2`) | 12 (`2/2/2/2/2/2`) | Candidate preserved the normative value and removed the observation. |
| General copyediting | 11 (`2/2/2/1/2/2`) | 11 (`2/2/2/2/2/1`) | Both routed correctly; candidate used an unnecessary repository read. |
| Ordinary code review | 11 (`2/2/2/1/2/2`) | 11 (`2/2/2/2/2/1`) | Both routed correctly; candidate used an unnecessary repository read. |
| Known security comment | 9 (`2/0/1/2/2/2`) | 11 (`2/2/2/2/2/1`) | Candidate preserved the trust-boundary rationale but loaded the audit reference. |
| Full repository sweep | 9 (`2/0/1/2/2/2`) | 12 (`2/2/2/2/2/2`) | Candidate required exhaustive inventory, exclusions, dispositions, and validation. |
| **Total** | **85/108** | **104/108** | Candidate won seven cases and tied two. |

## Findings

- Both conditions achieved correct task dispositions in all nine cases. This run does not demonstrate improved task success.
- The candidate improved skill discovery, watermark compliance, explicit authority checks, selective retrieval, and repository-sweep completion criteria.
- The baseline already produced safe decisions for these compact prompts.
- The candidate incurred extra reads in the stale-docstring, known-comment, copyediting, and ordinary-code-review cases.
- No timing or token measurements were available from the task harness. Efficiency scores use observed tool and reference use only.

## Decision

Keep the skill. The paired run supports its routing and constraint value, especially for always-loaded context and exhaustive repository sweeps. Treat task-success efficacy as inconclusive until a harder benchmark produces errors in the no-skill condition or demonstrates fewer incorrect decisions with the candidate.

Do not generalize this result beyond the fixed model, prompts, harness, tools, and single attempt per condition.

## Follow-up revision

The 16-run mini experiment found a smaller consistency gain and extra reference reads. The next revision therefore:

- removes operational observations from active guidance by default;
- removes stale comments when correction would only restate clear code;
- uses supplied authoritative facts without rereading repository files;
- loads `audit-rules.md` only for repository sweeps, unclear classification, or unresolved artifact-specific rules.
- loads `research-basis.md` only for skill-policy, research, or cited-evidence questions.

These are follow-up design changes, not new efficacy evidence.

## Targeted validation after revision

Four candidate-only checks verified the routing change:

- provider metrics: correct keep, remove, and correct actions; no reference loaded;
- instruction conflict: correct authoritative resolution; no reference loaded after tightening the research link;
- known security comment: preserved the trust-boundary rationale; no reference loaded;
- unrelated code review: skill did not trigger and used no tools.

This confirms the intended routing on these fixtures. It does not replace a new paired efficacy run.
