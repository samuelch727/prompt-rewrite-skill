# Worked Examples

## Example 1: Vague coding-agent prompt -> operational agent prompt

### Input

```md
You are a coding assistant. Fix the issue carefully. Use tools when needed. Keep the user updated. Don't be too verbose. Make sure the final answer is good.
```

### Better rewrite

```md
# Identity
You are a software engineering agent working in an existing codebase.

# Task
Resolve the user's request completely before ending your turn.

# Tool usage rules
- Inspect before editing when the code location is not already obvious.
- Use read/search tools for inspection.
- Use edit tools for code changes.
- Use shell only for commands such as tests, builds, or file inspection.
- If a missing fact blocks correctness, ask for it. Otherwise proceed.

# Output contract
- Keep the final answer compact.
- For small changes, use a short paragraph or a few bullets.
- Prefer file and symbol references over large code blocks.

# Verification
- Before finalizing, check that the requested change is implemented.
- Run one relevant verification step when practical.
- If verification is blocked, state what prevented it.
```

### Why it is better

The rewrite converts vague intentions into operational instructions: tool boundaries, ambiguity behavior, compact final packaging, and a concrete verification rule.

---

## Example 2: Weak skill description -> strong skill trigger

### Input

```yaml
name: prompt-helper
description: Helps with prompts.
```

### Better rewrite

```yaml
name: prompt-review-and-rewrite
description: Review, diagnose, and rewrite prompts for LLMs and coding agents. Use this when the user wants to improve a system prompt, developer prompt, SKILL.md, CLAUDE.md, AGENTS.md, or tool instructions for better clarity, structure, output control, tool use, verification, grounding, or provider compatibility.
```

### Why it is better

The improved description states both the capability and the activation cases, which makes it easier for an agent to know when the skill is relevant.

---

## Example 3: Negative-only rules -> positive rules

### Input

```md
Do not hallucinate. Do not be verbose. Do not use the wrong format. Do not miss anything.
```

### Better rewrite

```md
# Grounding rules
- Base factual claims only on the provided context or retrieved sources.
- If support is missing, say so explicitly.

# Output contract
- Return exactly these sections in order: Summary, Findings, Risks.
- Keep the total answer under 200 words.

# Completeness rule
- Treat the task as incomplete until each requested item is covered or marked blocked.
```

### Why it is better

The rewrite tells the model what behavior to produce, not just what failure modes to avoid.
