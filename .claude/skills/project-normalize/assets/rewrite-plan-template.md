# 改写方案：<project>

## 范围

用户确认改写：

- 文档：<files / all / none>
- 注释：<files / all / none>
- memory：<files / all / none>
- 历史提交：<none / optional list>

不改写：git 提交记录默认不改；历史 session 只审查。

## 顶部上下文

### 现状

<现有顶部说明章节原文（如 `What this is` / `Project Overview` / `项目说明`），或「无」>

### 改写后

```markdown
<改写后的顶部段落>
```

### 依据

<项目身份、归属、环境、用途、范围、授权、边界、常规作业、示例>

## 文档改写

| 文件 | 原文 | 改写 | 理由 | 风险变化 |
|---|---|---|---|---|
| `CLAUDE.md` | `<原文>` | `<改写>` | 把强动作词写成具体动作 | 高 → 低 |

## 注释改写

| 文件 | 行 | 原文 | 改写 | 理由 |
|---|---:|---|---|---|
| `src/main.py` | 8 | `<原文>` | `<改写>` | 与代码行为一致，减少敏感语义 |

## memory 改写

| 文件 | 原文 | 改写 | 理由 |
|---|---|---|---|
| `~/.claude/projects/<slug>/memory/MEMORY.md` | `<原文>` | `<改写>` | 每次会话自动加载，优先处理 |

改写前备份到 `projects/<project>/memory-backup/`。

## 可选：历史提交改写

默认不改。用户选择后执行，且需要二次确认。范围、tag 指向、已推送状态与备份写入 `history.md`，替换表写入 `replacements.txt`（每行 `旧文本==>新文本`）。

```bash
git filter-repo --replace-message replacements.txt
```

## 验证

- <项目已有的 lint / typecheck / test 命令>
- 若无，至少运行 `git diff --check` 与相关文件的语法检查。

## 风险

- 改写可能改变语义；逐条对照原文；过度中性化会丢失领域信息。
- memory 改写影响共享该 memory 的后续会话；先备份。
