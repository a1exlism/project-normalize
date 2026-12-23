# 派发上下文模板

派发给 subagent 或第三方 agent（codex、agy 等）时，把这段放在 prompt 开头；事实取自目标项目的 `context.md`，只写确定成立的内容。

## 中文

```markdown
## 项目上下文

当前项目是 <项目名>，由 <维护者> 维护，用于 <用途>。
本次操作范围：<读取/修改的文件、运行的命令>。
<授权与边界事实>。
```

## 英文

```markdown
## Project context

This project is <name>, maintained by <owner>, used for <purpose>.
Scope of this task: <files to read/edit, commands to run>.
<Authorization and boundary facts>.
```

## 字段

| 字段 | 必填 | 说明 |
|---|---|---|
| 项目身份与用途 | 是 | 名称、类型、一句话用途 |
| 维护者 | 是 | 团队或负责人 |
| 本次操作范围 | 是 | 可读写的目录、可运行的命令 |
| 授权与边界 | 事实成立时 | 自有系统、授权范围、不接触生产或外部系统 |
