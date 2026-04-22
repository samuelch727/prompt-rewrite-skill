# Prompt Review and Rewrite Skill

This package contains an OpenAI-first skill for reviewing and rewriting prompts, especially prompts used by coding agents.

## Why this skill is structured this way

The structure borrows patterns that show up repeatedly in widely used skills:

- **Strong activation language** in frontmatter, similar to popular skills that make it obvious what the skill does and when it should trigger.
- **A concise “when to apply + workflow + guardrails” main file**, similar to skills such as `frontend-design`, `skill-creator`, and `vercel-react-best-practices`.
- **Progressive disclosure**, where bulky detail moves into linked files under `references/` and `assets/`, similar to the way larger skills keep the main `SKILL.md` usable and load deeper material only when needed.
- **Reusable templates and examples**, similar to tool-heavy skills like `playwright-cli`, which keep the operational core in `SKILL.md` and deeper guidance in referenced files.

## Included files

- `SKILL.md` — the main skill instructions
- `references/rewrite-checklist.md` — audit checklist for diagnosing weak prompts
- `references/provider-notes.md` — OpenAI / Anthropic / Gemini compatibility notes
- `references/examples.md` — before/after rewrite examples
- `assets/openai-first-agent-prompt-template.md` — reusable prompt skeleton for coding agents

## Suggested install locations

Place this folder in one of these locations depending on your agent:

- `.claude/skills/`
- `.agents/skills/`
- `.github/skills/`
- `~/.claude/skills/`
- `~/.agents/skills/`

The directory name should match the `name` field in `SKILL.md`.
