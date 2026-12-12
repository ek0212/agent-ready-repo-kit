# Research basis

Use this reference when changing durable rules, selecting a context strategy, or explaining why static text should be retrieved selectively. Each source supplies a bounded lesson, not a universal rule.

## Liu et al., Lost in the Middle

Source: [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/)

- **Finding:** Performance on multi-document question answering and key-value retrieval varied with the position of relevant information. Relevant information in the middle of long contexts was often used less reliably.
- **Applicable lesson:** Do not assume that including accurate text guarantees reliable use. Keep high-value instructions easy to locate and reduce unnecessary surrounding context.
- **Boundary:** The study evaluates specific long-context tasks and models. It does not define a universal token limit or prove that every longer repository instruction file reduces coding performance.

## Shi et al., irrelevant context

Source: [Large Language Models Can Be Easily Distracted by Irrelevant Context](https://arxiv.org/abs/2302.00093)

- **Finding:** Irrelevant information reduced accuracy on the Grade-School Math with Irrelevant Context benchmark.
- **Applicable lesson:** Relevance is separate from truth. Accurate but task-irrelevant text can still distract, so always-loaded guidance needs a relevance gate.
- **Boundary:** The benchmark concerns arithmetic reasoning prompts. Apply the lesson cautiously to software artifacts and verify repository outcomes.

## Wu et al., Repoformer

Source: [Repoformer: Selective Retrieval for Repository-Level Code Completion](https://arxiv.org/abs/2403.10059)

- **Finding:** Selective retrieval avoided unnecessary repository context and improved efficiency without harming performance in the evaluated code-completion settings.
- **Applicable lesson:** Prefer on-demand retrieval when context is useful only for some tasks. Do not load every reference by default.
- **Boundary:** The work evaluates repository-level code completion with a trained selective retrieval policy. It does not show that manual links or every agent workflow will produce the same gains.

## Gloaguen et al., AGENTS.md

Source: [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988)

- **Finding:** In the evaluated tasks, repository context files did not generally improve task success and increased inference cost. Agents followed instructions, while broad repository overviews were not helpful.
- **Applicable lesson:** Keep always-loaded files focused on non-standard practices and decision-changing constraints. Evaluate performance rather than treating instruction compliance as success.
- **Boundary:** Results depend on the studied repositories, tasks, models, agents, and context files. They do not justify removing all repository instructions.

## Gupta et al., ADR context

Source: [Context Matters: Evaluating Context Strategies for Automated ADR Generation Using LLMs](https://arxiv.org/abs/2604.03826)

- **Finding:** For automated ADR generation in the evaluated corpus, a small recent window, typically three to five prior records, balanced quality and efficiency. Retrieval added limited gains in typical linear histories and helped more in non-sequential or cross-cutting cases.
- **Applicable lesson:** Preserve complete ADR history, then select relevant or recent records for the generation task instead of injecting the entire archive.
- **Boundary:** The three-to-five ADR finding applies to automated ADR generation. It is not a universal context limit for coding agents, documentation, or architectural analysis.

## Zhang et al., continuously updated memory

Source: [Useful Memories Become Faulty When Continuously Updated by LLMs](https://arxiv.org/abs/2605.12978)

- **Finding:** Repeated LLM consolidation could degrade useful textual memories, while retaining raw episodes remained a competitive control in the evaluated agent-memory settings.
- **Applicable lesson:** Preserve source evidence, gate consolidation, and avoid repeatedly rewriting history into broader instructions.
- **Boundary:** The study concerns agent memory and ARC-AGI-style tasks. It motivates cautious evidence preservation but does not directly measure comments, docstrings, Markdown, or ADR maintenance.

## Rule-adoption standard

Before adding a durable general rule, require:

1. representative examples across the intended scope;
2. a negative case where the rule should not apply;
3. a boundary case that tests scope;
4. evidence that the rule improves decisions or task outcomes;
5. human review of the proposed generalization;
6. paired no-rule and candidate-rule testing under fixed conditions.

Static validation, citation, instruction compliance, or a single successful cleanup does not establish efficacy.
