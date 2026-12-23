# 测试规范

## 标准化 Claude 验证

验证 skill 在干净环境中的行为时，只使用标准 `claude` 命令；网关、base URL、token、模型与 effort 等本机环境写 `CLAUDE.local.md`，不写入本规范。

```bash
CLAUDE_CODE_SKIP_PROMPT_HISTORY=1 claude --dangerously-skip-permissions \
  --settings "{\"claudeMdExcludes\":[\"$HOME/.claude/CLAUDE.md\",\"$HOME/.claude/rules/**\"]}"
```

- `claudeMdExcludes` 排除用户级 `CLAUDE.md` 与 `rules/**`，保留项目 `CLAUDE.md` 与项目 `.claude/rules/`。
- `$HOME` 由 shell 展开，也可写绝对路径；JSON 在双引号内传给 `--settings`。
- `CLAUDE_CODE_SKIP_PROMPT_HISTORY=1` 使会话不落盘；非交互验证加 `-p`。
- 在 worktree 或干净副本中运行；主树的 `CLAUDE.local.md` 与忽略目录不参与验证。
- 运行前用探针确认：上下文含项目 `CLAUDE.md` 与项目规则，不含用户级 `CLAUDE.md` 与 `rules/**`。
- 运行后记录命令、退出码、产物路径与异常；不修改 skill 与目标仓库代码。
