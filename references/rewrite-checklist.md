# Prompt Rewrite Checklist

Use this checklist before rewriting a prompt and again after the rewrite.

## 1. Trigger and scope

- Can the model tell what this prompt is for in one pass?
- If this is a skill, does the `description` say both **what it does** and **when to use it**?
- Is the prompt trying to solve a prompt problem that is really a retrieval, tool, or data problem?

## 2. Role and objective

- Is the model’s role clear?
- Is the main objective stated in one or two sentences?
- Are there hidden secondary goals that should become explicit?

## 3. Context and parameters

- Does the prompt include the context actually needed to do the job?
- Are important terms defined?
- Are there ambiguous parameters like “short,” “professional,” “safe,” or “high quality” that need operational definitions?

## 4. Conflicts and duplication

- Do any instructions conflict?
- Are the same rules repeated in different wording?
- Are important rules buried under low-value prose?

## 5. Output contract

- Does the prompt specify the required output shape?
- Does it define section order, schema, citation format, or length when those matter?
- Does it say whether to include headings, bullets, code blocks, or JSON only?

## 6. Examples

- Is zero-shot enough?
- If not, would 1-5 examples materially improve format, tone, or routing?
- Are examples realistic, diverse, and consistently formatted?
- Could a large rule list be replaced by a few canonical examples?

## 7. Tool usage

- Does the prompt define when a tool must be used?
- Does it define prerequisite lookups before action?
- Does it define fallback behavior for empty or partial results?
- Does it define when permission is required before side effects?

## 8. Completion criteria

- Does the prompt define what counts as done?
- Does it require all requested items to be covered or marked blocked?
- Does it prevent the model from stopping after only part of the task?

## 9. Verification

- Does the prompt require a correctness check?
- Does it require a formatting check?
- For coding work, does it require a relevant verification step such as tests, build, or a lightweight sanity check?
- For research, does it require grounding or citation checks?

## 10. Grounding and citations

- If facts matter, does the prompt define what sources may be used?
- Does it say how to handle conflicting evidence?
- Does it distinguish supported facts from inference?

## 11. Verbosity and packaging

- Does the prompt control verbosity in a measurable way?
- Does it specify how much explanation to include in the final answer?
- Does it avoid large code dumps unless explicitly requested?

## 12. Progressive disclosure

- Is the main prompt carrying too much detail?
- Can bulky examples, templates, or reference material move into linked files?
- If this is a skill, is the main `SKILL.md` short enough to activate efficiently?

## Rewrite decision rule

If a section does not improve activation, correctness, format control, grounding, or completion behavior, remove it.
