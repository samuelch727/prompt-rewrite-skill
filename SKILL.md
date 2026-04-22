---
name: prompt-review-and-rewrite
description: Review, diagnose, and rewrite prompts for LLMs and coding agents. Use this when the user wants to improve a system prompt, developer prompt, user prompt, SKILL.md, CLAUDE.md, AGENTS.md, or tool instructions for better clarity, structure, output control, tool use, verification, grounding, or provider compatibility. Prioritize OpenAI guidance first, then keep the result broadly compatible with Anthropic and Gemini.
---

# Prompt Review and Rewrite

This skill audits prompt instructions and rewrites them into clearer, smaller, better-scaffolded prompts.

Use it for OpenAI-first prompt design, especially in coding-agent environments such as Codex, Claude Code, Cursor, Copilot, and Gemini CLI. The default goal is not to make prompts longer. The goal is to make them more explicit, more testable, and easier for the model to follow.

## When to Apply

### Must use

Use this skill when the user asks to:

- improve a system prompt, developer prompt, or reusable task prompt
- rewrite repo-level agent instructions such as `SKILL.md`, `CLAUDE.md`, `AGENTS.md`, or similar files
- reduce prompt ambiguity, verbosity, or contradiction
- tighten output format, JSON/schema compliance, citations, or style control
- improve tool use, verification, grounding, or completion behavior in agents
- migrate a prompt toward OpenAI best practices without making it provider-specific to the point of fragility

### Recommended

Use this skill when:

- a coding agent stops early, asks avoidable follow-up questions, or ignores tool boundaries
- a prompt works sometimes but fails on formatting, completeness, or edge cases
- a skill triggers poorly because its `description` is vague about what it does and when to use it
- the current prompt feels bloated and needs a smaller, more deliberate structure

### Skip

This skill is usually not the main fix when:

- the failure is primarily caused by bad retrieval, bad tools, missing permissions, or wrong data
- the user only needs model selection, pricing, or benchmark advice
- the user needs policy, legal, or product guidance rather than prompt rewriting

## Core Principles

1. Preserve task intent. Rewrite the prompt, not the user's goal.
2. Start small. Prefer the smallest prompt that is likely to pass evals.
3. Put critical rules first. Do not hide must-follow behavior in the middle of prose.
4. Separate concerns. Split role, task, context, tool rules, output contract, and verification instead of mixing everything together.
5. Use consistent structure. Prefer Markdown headings; add XML-style blocks when boundaries need to be unambiguous.
6. Prefer positive instructions. Say what to do, not only what to avoid.
7. Use examples deliberately. Add them when they clarify format, tone, or decision patterns. Keep them relevant and diverse.
8. For agents, define what counts as done. Add completion, verification, grounding, and tool rules when they materially improve reliability.
9. Remove prompt theater. Delete vague pressure phrases like “be smart,” “think hard,” or “don’t be lazy” unless they are replaced with concrete behaviors.

## Default Workflow

### 1. Classify the prompt

Identify what is being rewritten:

- system or developer prompt
- user-facing task prompt
- coding-agent prompt
- tool description or tool-usage block
- reusable skill file such as `SKILL.md`
- repo instruction file such as `CLAUDE.md` or `AGENTS.md`

Then identify the main failure mode:

- ambiguity
- conflicting instructions
- weak trigger/activation language
- missing context
- missing output contract
- weak tool use
- weak grounding/citations
- early stopping / incomplete work
- bad verbosity control
- poor examples

Use the detailed checklist in [references/rewrite-checklist.md](./references/rewrite-checklist.md).

### 2. Choose rewrite mode

Use one of these modes:

- **Conservative rewrite**: preserve the existing structure and wording as much as possible. Tighten only the unclear or conflicting parts. This is the default for mature prompts and production prompts.
- **Structural rewrite**: reorganize the prompt into clearer sections when the current prompt is messy, repetitive, or under-specified.

Prefer conservative rewrites unless a structural rewrite clearly improves activation, readability, or reliability.

### 3. Rewrite into explicit blocks

Add only the blocks the task needs. Common blocks are:

- `Identity` or `Role`
- `Task`
- `Context`
- `Constraints`
- `Tool usage rules`
- `Output contract`
- `Grounding / citation rules`
- `Verification / completion rules`
- `Examples`

Not every prompt needs every block.

### 4. Convert vague language into operational language

Rewrite fuzzy directions into instructions the model can actually follow.

Examples:

- Replace “be concise” with a measurable length rule.
- Replace “use tools when needed” with concrete trigger conditions.
- Replace “don’t hallucinate” with grounding and citation rules.
- Replace “finish the task fully” with completeness and verification checks.
- Replace “don’t ask unnecessary questions” with explicit ambiguity behavior.

### 5. Add agent scaffolding only where it helps

For coding and tool-using agents, add these blocks when they fix a real failure mode:

- completion contract
- verification loop
- dependency and prerequisite checks
- tool persistence / retry rules
- side-effect confirmation rules
- answer compactness rules
- user progress update rules for long tool-heavy work

Do not add every possible block by default. Add only the ones justified by the task.

### 6. Produce a useful deliverable

Unless the user asked for output-only replacement text, return:

1. a short diagnosis of what was wrong
2. the rewritten prompt
3. a brief explanation of the key changes
4. a small eval set the user can use to test the rewrite

If the user asks to rewrite a file in place, update the file directly and summarize the changes.

## Rewriting Rules

### Structure and section order

Use readable sectioning. A good default order is:

1. Identity / Role
2. Task / Objective
3. Constraints / Non-negotiables
4. Context
5. Tool rules
6. Output contract
7. Verification / Completion
8. Examples

If the prompt already has a strong structure, keep it.

### Output contracts

When output quality matters, define:

- exact sections and their order
- exact schema or JSON shape if needed
- length or compactness constraints
- citation format if needed
- whether to include or omit code snippets, tables, bullets, or headings

Avoid unscoped blanket rules like “output nothing else” unless the prompt truly needs them.

### Examples

Use zero-shot first. Add few-shot examples when format, tone, routing, or edge-case handling is unstable.

When adding examples:

- mirror the real use case
- keep the formatting consistent
- cover diversity without turning the prompt into a giant exception list
- prefer a few canonical examples over many minor variants

See [references/examples.md](./references/examples.md).

### Tool-use rules

When rewriting an agent prompt, define:

- when a tool must be used
- when a tool must not be used
- prerequisite lookups before action
- what to do if a tool returns empty or partial results
- when to ask before taking an external or irreversible action
- what verification must happen before calling the task complete

### Grounding and citations

If the workflow depends on retrieved evidence, make the source boundary explicit.

Good rules usually say:

- use only the provided context or current tool outputs for factual claims
- cite only retrieved sources in the current workflow
- label unsupported guesses as uncertainty or inference
- state conflicts explicitly when sources disagree

### Completion and verification

For agents, define what “done” means.

A good completion block often includes:

- cover every requested item or mark it blocked
- verify correctness against the task
- verify grounding for factual claims
- verify formatting against the required schema or style
- verify tests, builds, or lightweight checks after edits when relevant

## Special Guidance for Coding-Agent Prompts

When the prompt is for Codex or another coding agent, prefer the following upgrades:

- Define the agent as a software engineering agent working in an existing codebase.
- State whether the agent should inspect before editing.
- Clarify tool boundaries: read/search tools for inspection, edit tools for code changes, shell only for commands.
- Require at least one relevant verification step before declaring success.
- Keep final answers compact; prefer file or symbol references over large code dumps.
- Add plan or TODO behavior for medium or larger tasks.
- Tell the agent how to handle ambiguity: proceed when enough information exists; ask only when a missing fact blocks correctness.

Use [assets/openai-first-agent-prompt-template.md](./assets/openai-first-agent-prompt-template.md) as the starting skeleton.

## Special Guidance for Rewriting `SKILL.md`

When the input itself is a skill:

1. Keep frontmatter minimal.
   - `name` should be short, lowercase, and stable.
   - `description` should say both what the skill does and when it should activate.
2. Keep the main `SKILL.md` focused on activation, workflow, guardrails, and references.
3. Move bulky catalogs, examples, and deep detail into `references/` or `assets/` files.
4. Link supporting files explicitly with relative Markdown links.
5. Use optional `allowed-tools` only when the tool set is stable and the restriction is genuinely useful.
6. Prefer a body structure that makes activation obvious:
   - what the skill is for
   - when to apply it
   - how to use it
   - what to avoid
   - where deeper references live

## Anti-Patterns to Remove

Remove or rewrite these when you see them:

- vague persona fluff with no operational value
- contradictory instructions scattered across sections
- negative-only rules with no positive replacement
- giant edge-case dumps that should be examples or test cases instead
- undefined terms like “high quality,” “professional,” or “careful” with no rubric
- tool instructions that say “use tools when helpful” but never define “helpful”
- completion rules that never define what counts as done
- citation requirements with no source boundary
- prompts that are long because of repetition rather than specificity

## Output Style for This Skill

When you use this skill, prefer this response format unless the user asked otherwise:

### Diagnosis

2-6 bullets on the highest-impact issues.

### Rewritten Prompt

Return the rewritten prompt in a clean Markdown block.

### Why This Version Is Better

A short paragraph or 3-5 bullets.

### Eval Prompts

Provide 3-7 realistic tests that stress the rewritten prompt.

## References

- [Rewrite checklist](./references/rewrite-checklist.md)
- [Provider notes](./references/provider-notes.md)
- [Worked examples](./references/examples.md)
- [OpenAI-first agent prompt template](./assets/openai-first-agent-prompt-template.md)
