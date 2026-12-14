# Audit rules

Use this reference when the main workflow needs classification detail, context-crowding rules, or artifact-specific guidance.

## Contents

- Classification
- Context crowding
- Repository sweeps
- Artifact-specific rules
- Numbers and authority
- Examples

## Classification

### Contracts

Keep text that defines accepted inputs, outputs, errors, side effects, compatibility, required ordering, or externally observable behavior. Verify it against code, tests, schemas, or an authoritative specification.

### Traps

Keep facts that prevent a plausible mistake and are not obvious from local code. State the exact scope and consequence.

### Rationale

Keep non-obvious reasons that would otherwise invite a harmful simplification or reversal. Link to the maintained decision record when the full history belongs elsewhere.

### Scoped instructions

Keep instructions only where their provider, mode, version, component, failure state, or trust boundary is clear. Narrow language that reads as universal but is valid only in one context.

### Normative values

Keep required quotas, protocol limits, retention periods, Service Level Objectives (SLOs), thresholds, and compliance values when an authoritative source backs them. Name or link that source.

### Operational observations

Remove row counts, timings, fill rates, traffic levels, and capacity projections from active guidance when they describe a changing observation rather than a requirement. Retrieve them from telemetry when needed. Preserve them only when the artifact is explicitly maintained as a historical or audit record.

### Maintained decision records

Preserve Architecture Decision Records (ADRs) as history. Mark a superseded record and link to its replacement. Keep active status clear. Do not rewrite an old record to match the current decision.

### Broad repository overviews

Remove overviews from always-loaded context when the repository structure, search, or a maintained catalog makes the information easy to discover. Keep only unusual navigation constraints that change how work must be done.

### Duplicates

Keep one canonical instruction in the narrowest authoritative location. Replace other copies with removal or a short link when a link is needed.

### Stale or conflicting instructions

Correct stale text from the authoritative source. Resolve conflicts by precedence, scope, and ownership. Do not add a third clarification that leaves both conflicting rules active.

### Investigation narratives

Remove chronology, abandoned hypotheses, and intermediate debugging notes unless they support a maintained incident record or durable decision.

### Code restatements

Remove prose that repeats the next statement or names an obvious operation. Prefer clear code and domain-specific names.

### Temporal qualifiers

Remove phrases such as "currently," "for now," and "as of this PR" unless the date or temporary state is required by an audit contract. Replace them with stable scope or a maintained status source.

### TODOs

Keep a TODO only when it names actionable unfinished work and follows repository linking conventions. Remove completed, ownerless, vague, or obsolete TODOs.

### Paths and links

Prefer repository-relative paths for repository content. Remove machine-specific absolute paths. Check moved targets and anchors. Keep external URLs when they identify an authoritative contract or source.

## Context crowding

Apply stricter rules to always-loaded files such as root agent instructions:

1. Keep only guidance that changes behavior across most tasks in that scope.
2. Move task-specific, provider-specific, or historical detail to on-demand references.
3. Remove repository tours that tools can reconstruct reliably.
4. Avoid duplicating formatter, compiler, schema, or generated configuration.
5. Link to one canonical source when retrieval is cheap and reliable.
6. Preserve non-standard practices, trust boundaries, and failure traps that search is unlikely to reveal.
7. Test whether the retained instruction improves decisions, not only whether an agent follows it.

Directory-level instructions may narrow root guidance for that subtree. They should name their scope and must not silently contradict an authoritative root contract.

Keep the root file as a small behavior-changing layer. Do not use it as a repository tour, decision archive, cleanup log, or implementation-status ledger.

## Repository sweeps

When the whole repository is in scope:

1. Apply the full-sweep applicability gate. Use a selective mode or no-op when no material risk or measurable reduction exists.
1. Enumerate maintained Markdown, agent context files, ADRs, source comments, docstrings, TODOs, and repository-specific prose.
2. Exclude generated, vendored, dependency, build-output, and version-control directories unless explicitly included.
3. Classify every discovered item. Do not infer repository-wide cleanliness from a sample.
4. Remove every item that fails the relevance gate. Correct, narrow, relocate, or link items whose information remains necessary but is misplaced.
5. Preserve required contracts, traps, security or compliance constraints, non-obvious rationale, canonical instructions, and ADR history.
6. Search after edits to catch stale references and newly orphaned links.
7. Report inventory coverage, exclusions, and counts by disposition.
8. Compare before and after context metrics. Record always-loaded words, document count, duplicates, and active conflicts when measurable.

Do not use a blanket comment or Markdown deletion command. Classification must happen before removal because some static text is part of the repository's contract or safety boundary.

Write the sweep inventory and detailed report outside the target repository unless the user explicitly requests a maintained repository artifact.

## Artifact-specific rules

### Docstrings

- Match the current signature and behavior.
- Describe inputs, outputs, errors, side effects, and non-obvious invariants required by repository convention.
- Remove implementation chronology and operational measurements.
- Update the docstring in the same change as a contract change.
- Do not expand or restyle an accurate docstring during hygiene work.

### Inline comments

- Keep security constraints, non-obvious workarounds, regulatory requirements, and traps.
- Remove code restatements, commented-out code, and obsolete TODOs.
- Prefer clearer code when naming or structure can remove the need for commentary.
- Do not rewrite an accurate comment for tone or completeness.

### Agent context files

- Keep non-standard practices that apply whenever the file loads.
- Remove broad repository summaries and task-specific history.
- Resolve duplicated or conflicting root and directory instructions.
- Relocate specialized procedures to a skill or on-demand reference with a precise trigger.

### Markdown and knowledge bases

- Keep durable contracts, maintained procedures, and discoverable canonical indexes.
- Replace volatile observations with generated data or a live source.
- Remove duplicate guidance and event-specific narratives with no continuing decision value.
- Use titles that describe the maintained subject, not the event that created the page.
- Keep implementation status in one canonical source. Delete repeated status notes elsewhere.

### ADRs

- Preserve the original decision, context, alternatives, and rationale.
- Add status and supersession links without rewriting historical claims.
- Retrieve relevant records by decision topic or dependency.
- Do not inject the full ADR archive into every task.
- Maintain a concise active-decision index when decision volume makes discovery costly.
- Use an established archive or historical directory for superseded records when repository conventions permit moving them. Update inbound links and leave active records in the primary decision path.
- Keep full canonical contracts retrievable. An index is navigation, not a replacement for governing evidence.

## Numbers and authority

Classify a number before deleting it:

- **Normative:** A provider contract requires 100 requests per minute. Preserve the value and source.
- **Operational:** A job processed 5.8 million rows last week. Generate or retrieve it from telemetry if needed.
- **Derived decision threshold:** A repository chooses a limit based on evidence. Preserve it in the active decision record and link the evidence.

If authority is unclear, report uncertainty instead of converting an observation into a rule.

## Examples

- Remove `# Increment the retry count` above `retry_count += 1`.
- Narrow `Always use regional endpoints` to the provider and deployment mode that require them.
- Keep `Requests are limited to 100 per minute` when linked to the active provider contract.
- Mark an ADR `SUPERSEDED by ADR-0018`; do not edit the old rationale to describe ADR-0018.
