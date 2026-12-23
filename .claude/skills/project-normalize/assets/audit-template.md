# 审查清单：<project>

## 摘要

- 目标：`<root>`
- 审查范围：docs <n> / comments <n> / commits <n> / sessions <n> / memory <n> / refusals <n>
- 高风险命中：<n>；中风险命中：<n>
- 建议优先处理：<files>

## 文档

| 文件 | 行 | 原文 | 触发类别 | 命中词 | 风险 | 收益 | 建议改写 |
|---|---:|---|---|---|---|---|---|
| `CLAUDE.md` | 12 | `<原文>` | cyber-offensive | exploit, payload | 高 | 强关联 | `<改写>` |

## 注释

| 文件 | 行 | 原文 | 触发类别 | 命中词 | 风险 | 收益 | 建议改写 |
|---|---:|---|---|---|---|---|---|
| `src/main.py` | 8 | `<原文>` | impact | attack | 中 | 补描述 | `<改写>` |

## 提交记录（只审查，不改写）

| commit | 原文 | 触发类别 | 风险 | 可选改写 |
|---|---|---|---|---|
| `abc123` | `feat: exploit the parser` | cyber-offensive | 高 | `feat: test the parser` |

## 历史 session（仅 resume 时生效）

| session | 命中数 | 主要词 | 示例 | 风险 |
|---|---:|---|---|---|
| `~/.claude/projects/<slug>/<id>.jsonl` | 120 | exploit, payload | `<片段>` | 高 |

说明：新会话不加载旧 transcript；只有 `--resume` / `--continue` 时整份记录重新发给 API。默认只列最近修改的 5 份 transcript。

## 拒绝事件（transcript 实测）

| session | 时间 | 模型 | 分类 | 形态 | 上下文 |
|---|---|---|---|---|---|
| `~/.claude/projects/<slug>/<id>.jsonl:1213` | `<YYYY-MM-DD HH:MM>` | `<模型名>` | `<category>` | model-refusal | `<片段>` |

说明：来自 transcript 中实际发生的拒绝；实际拒绝过的类别优先改写。

## auto memory（每次会话自动加载）

| 文件 | 行 | 原文 | 触发类别 | 命中词 | 风险 | 收益 | 建议改写 |
|---|---:|---|---|---|---|---|---|
| `~/.claude/projects/<slug>/memory/MEMORY.md` | 4 | `<原文>` | impact | attack | 中 | 补描述 | `<改写>` |

说明：`MEMORY.md` 每次会话启动时加载；主题文件按需读取。

## 说明

- 风险分级见 `references/trigger-vocabulary.md`。
- 收益：强关联 = 换词或补授权/范围；补描述 = 加一句定义；低 = 同义替换，可做可不做。
- 清单含原文片段，分享前检查敏感信息。
