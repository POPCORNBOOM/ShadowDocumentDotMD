# ShadowDocument.md

[中文说明](./README_zh.md)

`shadow-document` is an agent skill for preserving project-specific intent that does not live clearly in code.

It creates and maintains a `.shadow/` mirror tree at the repository root, where each important source file can have a matching thought record such as:

```text
src/core/useCoreStore.ts
.shadow/src/core/useCoreStore.ts.md
```

The goal is simple: when a fresh agent enters a codebase, it should not have to guess the hidden design philosophy behind critical files.

## Why this exists

Most agents are good at reading code, but weak at preserving the unwritten rules behind that code.

They can easily:

- simplify abstractions that were intentionally not simple
- rename concepts that carry project-specific semantics
- refactor boundaries that encode product philosophy
- overwrite custom design intent with generic "best practices"

`shadow-document` exists to stop that drift.

It does not try to summarize the repository.
It records only the high-value ideas that a new agent would likely miss from code alone.

## What the skill does

When the skill is used, the agent should:

1. Ensure the repository root contains a `.shadow/` directory.
2. Detect whether the file it is reading or changing is important enough to deserve a shadow note.
3. Read the matching `.shadow/...md` file before modifying important code.
4. Decide whether to create, keep, update, or remove the matching shadow note.
5. Write concise thought records that preserve design philosophy, semantic constraints, and architectural intent.

This is not a file summary system.
This is a memory layer for non-obvious intent.

## What belongs in `.shadow`

Good shadow notes capture things like:

- why an abstraction exists
- what should not be "simplified"
- which naming decisions are semantically loaded
- what architectural boundary must stay intact
- what tradeoff was chosen and why
- what future agents must preserve before extending the file

Bad shadow notes include:

- line-by-line summaries
- obvious code descriptions
- repeated type or function listings
- generic engineering advice
- low-signal documentation fluff

## Trigger timing

This skill is meant to trigger in a focused way, not everywhere.

It is most useful when an agent is:

- reading or changing `core`, `store`, `domain`, `interface`, or boundary code
- working on files with non-obvious semantics
- introducing a new abstraction with custom project intent
- refactoring code that future agents might incorrectly "clean up"

It should not aggressively trigger for every small bugfix or obvious CRUD file.

## Example

Suppose a project has this file:

```text
src/core/useCoreStore.ts
```

The code may look like a normal state store, but its real purpose may be deeper:

- it is the only place allowed to normalize user intent
- it separates "document truth" from "UI convenience state"
- certain field names are intentionally domain-facing and must not be renamed

That should be preserved in:

```text
.shadow/src/core/useCoreStore.ts.md
```

So a new agent does not walk in, flatten the abstraction, and accidentally break the product model while believing it is doing a harmless cleanup.

## Expected effect

With `shadow-document` in place, a repository becomes more resilient to agent turnover.

Instead of depending on one long-lived agent memory, the project stores its critical unwritten ideas near the code they govern.

That means:

- new agents ramp faster
- refactors stay aligned with original intent
- subtle domain semantics survive handoffs
- important files gain lightweight thought guardrails without becoming bloated docs

## Repository contents

- `shadow-document/SKILL.md`: the reusable skill definition
- `shadow-document/agents/openai.yaml`: UI metadata for environments that support it
- `.shadow/`: the mirror memory directory created and maintained per repository

## Positioning

`shadow-document` is intentionally small and strict.

It is not:

- a knowledge base
- a design doc generator
- a repository summarizer
- a changelog system

It is a focused guardrail for preserving the hidden intent behind important code.
