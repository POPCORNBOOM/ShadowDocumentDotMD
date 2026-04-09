# ShadowDocument.md

![Title](./title_flat.png)

[中文说明](./README_zh.md)

`shadow-document` is a skill for keeping multiple coding agents aligned on the same project's design philosophy and core intent.

It writes the hidden design intent behind important files into a persistent partial mirror directory, `.shadow/`, so the project no longer depends on any single agent's temporary memory.

For example:

```text
src/core/useCoreStore.ts
```

The corresponding shadow file is:

```text
.shadow/src/core/useCoreStore.ts.md
```

## Why use it

Different agents are easily influenced by their current context, which leads to different interpretations of implementation philosophy and design intent.

- one over-simplifies
- one pursues abstraction purity
- one ignores project-specific semantics

`shadow-document` is essentially a thought unifier. It helps you preserve what should stay preserved without turning the repository into heavy documentation. It also avoids making agents spend too many tokens reading and writing large design documents.

## Best for

- large or long-lived projects
- collaboration across multiple agents, models, or threads
- codebases with strong domain semantics
- systems with strict boundaries
- developers who want lower mental overhead and smoother vibe coding

## How it works

Before changing an important file, the agent checks the matching `.shadow/...md` note.

After the change, it updates that note only if the real design intent changed.

The note should capture things like:

- why this abstraction exists
- what must not be "cleaned up"
- which semantic boundary must stay intact

It should not become a file summary.

## How to start

1. Download shadow-document
2. Copy `shadow-document/` into `~/.agent/skills/`, `~/.codex/skills/`, or `~/.claude/skills/` to enable it globally, or copy it into a specific project to enable it locally

## What you get

- fewer refactor and design conflicts
- more stable preservation of project intent
- a more relaxed LLM-assisted development experience
