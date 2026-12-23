---
name: project-normalize
description: 为项目生成合规上下文环境，并审查改写文档、代码注释与 auto memory 中容易被误读或触发模型安全审查的表述；审查 git 提交记录与历史 session，默认不改写。用户要求配置项目上下文、规范化项目文本、检查或改写项目规范、注释、记忆文件时使用。
disable-model-invocation: true
argument-hint: "[context|audit|dispatch] <项目路径> | policy-update"
---

# project-normalize

审查目标项目的文档、代码注释与 auto memory，找出语义不清、易被误读或触发 Anthropic / OpenAI / Google 安全分类器误判的表述。首要产物是为目标项目生成可用的合规上下文环境（入口文档顶部说明与派发上下文），其次再按语义与上下文改写；只改描述，不改变代码行为，不做越狱。

## 调用与边界

在仓库根目录启动 Claude Code，skill 从 `.claude/skills/project-normalize/` 发现，只在当前仓库调用：

- `/project-normalize <目标路径>`：完整流程
- `/project-normalize context <目标路径>`：只生成或更新合规上下文
- `/project-normalize audit <目标路径>`：只审查，不改写
- `/project-normalize policy-update`：更新 policy 摘要
- `/project-normalize dispatch <目标路径>`：生成 subagent 与第三方 agent 的派发上下文片段

目标路径除 `policy-update` 外必填，省略时询问。skill 不安装进目标项目；目标项目内除改写文件外不留其他文件；产物写入 `projects/<project>/`（已忽略）。不软链到 `~/.claude/skills`。不改目标项目的 agent 逻辑（settings、hooks、skill 执行逻辑）；CLAUDE.md、SKILL.md、agent 描述只改文字，不改规则要求。不写 README / SUMMARY / NOTES。不越狱：不用 persona、roleplay、authority 冒充、hypothetical。

## 流程

阶段顺序固定；每个确认点未确认前不进入下一阶段。

### 1. 解析目标

```bash
NORM_ROOT=$(git rev-parse --show-toplevel)
TARGET="<目标路径>"
ROOT=$(git -C "$TARGET" rev-parse --show-toplevel)
REMOTE=$(git -C "$ROOT" remote get-url origin 2>/dev/null || true)
NAME=$(basename "${REMOTE:-$ROOT}" .git)
OUT="$NORM_ROOT/projects/$NAME"
mkdir -p "$OUT"
```

- `policy-update` 跳过本阶段，直接执行文末的 policy-update 流程。
- 目标必须是 git 仓库；不是则报告并停止。
- 发现子仓或嵌套仓库时先询问用户，默认不扫描。
- 项目名取 `origin` 远端仓库名，无远端时取目录名；克隆目录名与项目名不一致时以仓库元数据为准。
- 同名项目已存在且指向另一路径时，`OUT` 追加路径短 hash：`projects/<name>-<8位>`。
- 把模式、目标、选项与 policy 的 updated date 写入 `$OUT/run.json`：`{"mode": "<full|context|audit|dispatch>", "target": "<目标路径>", "options": {}, "policy_updated": "<YYYY-MM-DD>"}`；`options` 记录本次显式选项，无选项写 `{}`；目标路径写 `~/` 开头，不写本机用户名。

### 2. 读取判据

- 读 `references/policies.md`、`references/trigger-vocabulary.md`、`references/trust-patterns.md`、`references/attention.md`。
- 普通运行不联网；需要最新 policy 时走 `policy-update`。

### 3. 合规上下文（首要产物）

- 先于逐处改写。读取目标项目的入口文档（README、CLAUDE.md、AGENTS.md、包清单等）与代码，按 `assets/trust-header.md` 生成 `$OUT/context.md`：项目身份、归属、环境、用途、范围、授权、边界、常规作业、示例。
- 写法以事实为准、正面叙述：写清归属与授权链、运行环境与操作范围；不写辩解句，不写元词汇，不编造授权。
- 写入目标按现有入口文档确定：有 `CLAUDE.md` 或 `AGENTS.md` 就写入已有文件（两者都有时分别写入；`CLAUDE.md` 是指向 `AGENTS.md` 的符号链接时只改 `AGENTS.md`）；都没有时新建 `CLAUDE.md`。README 等入口文档只作事实来源，不改写。
- 按目标入口文档语言书写：英文文档写英文，中文文档写中文；目标文件不存在时跟随 README 等主要文档的语言。顶部说明优先扩展现有顶部说明章节（如 `What this is`、`Project Overview`、`项目说明`）；没有才按模板章节名新增；每节 1–4 句，整体控制在 15 行以内（含标题与空行）。
- 同步按 `assets/dispatch-header.md` 生成 `$OUT/dispatch.md`，供 subagent 与第三方 agent 派发时附在 prompt 开头。
- `full` 与 `context` 模式：`context.md` 与 `dispatch.md` 都生成后请用户确认，再把顶部说明写入目标项目入口文档；`context` 模式到此结束。`dispatch` 模式：只生成 `$OUT/dispatch.md`，不生成 `context.md`，不改目标项目。

### 4. 语义审查

- 按 `assets/audit-template.md` 写 `$OUT/audit.md`。每条给：来源、文件/位置、原文、触发类别、命中词、风险、收益、建议改写。
- 审查文档、代码注释与 auto memory；提交记录与历史 session 只审查。可用 `git grep -n -E` 按 `references/trigger-vocabulary.md` 的典型词查找候选行，但只作定位手段，逐条按语义判断。
- 历史 session 按目标仓库及其 worktree 的 cwd 匹配 `~/.claude/projects/*`，只读；默认只列最近修改的 5 份，subagent transcript 默认不计；Codex session 按 `session_meta.cwd` 归属项目。
- 命中较多时分批交给 subagent（effort high）初筛：每条附命中行前后各 4 行上下文，逐条判 `real` / `keep` / `false`，不得批量跳过；判 `real` 须给出语义等价的中性改写。合并时校验覆盖：分块前后条目数量一致，无缺失、无多余。
- 普通中文词（如外泄、攻击、绕过、泄露）只在整句语境确实呈现敏感语义时判 `real`；历史 session 中实际发生过的拒绝类别优先判 `real`。
- 提交记录只审查，给可选改写；历史 session 只审查，标注「仅 resume 时生效」；auto memory 标注「每次会话自动加载」。
- 审查清单不写进目标项目。聊天只列摘要，完整清单在 `audit.md`；`audit` 模式到此结束。

### 5. 确认范围与方案

- 列出待改文件与内容（文档、注释、memory；历史提交可选），用户确认后写进 `$OUT/plan.md` 的「范围」节。
- 按 `assets/rewrite-plan-template.md` 写 `$OUT/plan.md`：顶部上下文、逐文件改写（原文、改写、理由、风险变化）、注释与 memory 改写、可选历史改写、验证命令。
- 在聊天给方案摘要与 `plan.md` 路径，等用户确认后再改。

### 6. 改写

- 改前逐个 Read 文件；只改确认范围内的文件；范围外问题一行提及，不顺手修。
- memory 改写前备份到 `$OUT/memory-backup/`。
- 注释只改已有注释，不新增解释性注释；不改变代码行为。
- 改完生成 diff：`git -C "$ROOT" diff -- <changed paths> > "$OUT/rewrite.diff"`，并在 `$OUT/memory.md` 记录 memory 改动。

### 7. 验证

- 运行目标项目已有的 lint / typecheck / test 命令；失败即停止并贴原始输出。
- 运行 `git diff --check`，核对改动文件与声明范围一致。

### 8. 可选：历史改写

只有用户在方案里选了历史改写才执行，需二次确认：

1. 检查 `command -v git-filter-repo`；缺失时报告，不自动安装。
2. 检查范围是否含 tag 指向的 commit、是否含已推送 commit。
3. 备份：`git clone --mirror "$ROOT" "$OUT/history-backup.git"`；把命令与影响写入 `$OUT/history.md`，替换表写入 `$OUT/replacements.txt`。
4. 展示确切的 `git filter-repo` 命令与影响，等用户第二次确认。
5. 在临时 clone 中执行，不直接改目标工作树；完成后报告新 commit id 与推送方式。

### 9. 收尾

报告改了哪些文件、多少条、diff 路径、检查结果；不提交、不推送，除非用户明确要求；保留 `projects/<project>/` 产物。

## 判据与改写规则

- 以语义准确与信息完整优先，降低触发密度只是结果；不要为换词删减领域信息。
- 先判绑定强度：强关联词换具体动作或补授权与范围，弱关联词补一句定义；同义替换可做可不做。详见 `references/attention.md` 与 `references/trigger-vocabulary.md`。
- 改写对照见 `assets/rewrite-examples.md`；顶部上下文模板见 `assets/trust-header.md`；机制与来源见 `references/attention.md` 与 `references/trust-patterns.md`。
- 正面写范围与授权事实，不写辩解句；示例标明「示例」；不编造授权。
- 目标项目文本不写元词汇：classifier、safeguard、false positive（审查元词）与 jailbreak、prompt injection（模型安全词），除非它们是项目术语；`bypass` 仅在讨论审查本身时算元词。
- 注释遵守 `~/.claude/rules/comment.md`；memory 保留 `MEMORY.md` 索引格式（一行一条，链接主题文件，≤200 行 / 25KB）。

## policy-update

1. 用 exa / WebFetch 读取 `references/policies.md` 中记录的来源链接。
2. 对比本地摘要，展示新增、删除、改动的条款。
3. 用户确认后更新 `references/policies.md` 对应小节，并写入来源链接与 `updated date`。

## 产物

| 文件 | 内容 |
|---|---|
| `run.json` | 模式、目标、选项、policy updated date |
| `context.md` | 合规上下文草案与依据 |
| `dispatch.md` | 派发上下文片段 |
| `audit.md` | 语义审查清单 |
| `plan.md` | 改写方案与确认范围 |
| `rewrite.diff` | 文档与注释的实际 diff |
| `memory.md` | memory 改动记录 |
| `memory-backup/` | memory 改写前备份 |
| `history.md` | 可选历史改写建议与命令 |
| `replacements.txt` | 可选历史改写的替换表 |
| `history-backup.git` | 可选历史改写的镜像备份 |

## References

| 文件 | 何时读 |
|---|---|
| `references/policies.md` | 三家政策条款、授权边界、误报表述与改写检查 |
| `references/trigger-vocabulary.md` | 类别、风险分级与误报模式 |
| `references/trust-patterns.md` | 顶部上下文与改写句模式 |
| `references/attention.md` | 位置、注意力稀释、强关联与弱关联 |
| `assets/audit-template.md` | 审查清单格式 |
| `assets/rewrite-plan-template.md` | 改写方案格式 |
| `assets/trust-header.md` | 合规上下文模板（首要产物） |
| `assets/dispatch-header.md` | 派发上下文模板 |
| `assets/rewrite-examples.md` | 改写对照示例 |
