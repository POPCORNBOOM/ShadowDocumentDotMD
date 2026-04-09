# ShadowDocument.md

![Title](./title_flat.png)

[English README](./README.md)

`shadow-document` 是一个让多个 coding agent 在同一项目里保持设计哲学/思想一致的 skill。

它把重要文件背后的隐藏设计意图写进持久化的不完全镜像目录 `.shadow/`，不再依赖某一个 agent 的临时记忆。

例如：

```text
src/core/useCoreStore.ts
```

对应的 shadow 文件是：

```text
.shadow/src/core/useCoreStore.ts.md
```

## 为什么用它

不同 agent 很容易受当前上下文影响，导致在实现设计哲学和思想上存在差异

- 一个过度简化
- 一个追求抽象纯度
- 一个忽略项目私有语义

`shadow-document` 本质上是一个思想统一器。它帮你守住该守住的东西，同时不把仓库变成厚重文档。也不会让 agent 耗费过多 token 在读写大型说明文档上

## 最适合

- 大体量或长期维护项目
- 多 agent / 模型 / 线程协作
- 领域语义很强的代码库
- 边界需要严格保持的系统
- 想降低心智负担、轻松 vibe coding 的开发者

## 怎么工作

agent 在修改重要文件前，先看对应的 `.shadow/...md`。

改完之后，只有在底层设计意图真的变化时，才更新那份 note。

note 应该记录的是：

- 这个抽象为什么存在
- 哪些东西不能被“顺手清理”
- 哪条语义边界必须保持

它不应该变成文件总结。

## 如何开始

1. 下载 shadow-document
2. 复制 `shadow-document/` 到 `~/.agent/skills/`, `~/.codex/skills/` 或 `~/.claude/skills/` 以全局生效，或复制到特定项目中以在该项目生效

## 你会得到什么

- 更少的重构逻辑设计冲突
- 更稳的项目意图保留
- 更轻松的 LLM 辅助开发体验
