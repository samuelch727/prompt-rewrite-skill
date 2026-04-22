# Provider Notes

This skill is **OpenAI-first**, but the rewrite should usually remain compatible with Anthropic and Gemini unless the user explicitly wants provider-specific wording.

## OpenAI-first defaults

Prefer these patterns by default:

- Put critical instructions early.
- Separate prompt parts with Markdown headings and, when helpful, XML-style tags.
- Use a clear structure for reusable prompts: identity, instructions, examples, context.
- Start zero-shot; add few-shot examples when format or behavior is unstable.
- Use explicit output contracts when structure matters.
- For agents, add tool rules, dependency checks, completeness rules, verification loops, and grounding/citation rules only when they fix a real failure mode.
- Prefer the smallest prompt that passes evals.

## Anthropic compatibility notes

These patterns usually transfer well:

- Be clear and direct.
- XML tags are especially useful when mixing instructions, context, and examples.
- A few relevant, diverse examples are often better than large rule lists.
- Tell the model what to do instead of only what not to do.
- For long-document tasks, structured documents and quote-first grounding can help.
- Avoid bloating prompts with every edge case; use canonical examples instead.

## Gemini compatibility notes

Keep these differences in mind:

- Gemini responds well to direct, concise instructions.
- Use one consistent structure throughout the prompt.
- Define ambiguous parameters explicitly.
- Few-shot examples are often very helpful, but keep their formatting highly consistent.
- Avoid excessive “old-school prompt engineering” clutter; simplify when possible.
- For very large context blocks, it can help to place the specific question or instruction after the data and anchor it to the provided material.

## Cross-provider compromise pattern

When the prompt should work well across providers, this is a strong default:

1. Markdown headings for human readability
2. Short XML-style blocks only for strict contracts or nested context
3. Concise, explicit instructions
4. 1-5 diverse examples only when needed
5. Exact output contract
6. Explicit verification / completion rules for agentic tasks

## When to go provider-specific

Use provider-specific wording only when the user asks for it or when evals show a clear benefit. Otherwise, prefer a portable structure.
