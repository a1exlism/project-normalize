# CLAUDE.md

## 项目说明

project-normalize 是文本规范化工作台，由项目维护者维护。它在本地运行，读取目标 git 仓库的文档、代码注释、memory 与提交记录，首要任务是为目标项目生成可用的合规上下文环境（入口文档顶部说明与派发上下文），其次按语义与上下文改写容易被误读的表述；不改变代码行为、代码标识符与代码字符串。

处理对象是参数指定的本机仓库，目标项目由使用者拥有或获授权维护。工作流只读写本机文件；`policy-update` 会读取公开政策页面。不部署；默认不提交、不推送，除非用户明确要求；产物写入 `projects/<目标项目名>/`（已忽略）；不在目标项目内留下其他文件。

## 常规作业

agent 可以读取目标仓库与 `references/`、只读本机 Claude Code / Codex 会话与 memory 目录、按确认范围修改目标文件；不修改代码标识符与代码行为，除 `policy-update` 读取公开政策页面外，不访问本机之外的系统。除 `policy-update` 外目标路径必填；目标须为 git 仓库；子仓与嵌套仓库由流程检查并先询问。改写后运行目标项目已有检查命令，失败即停止并报告原始输出。

## 示例

`assets/rewrite-examples.md` 中的改写对照是示例，不是真实项目记录。

## 目录与调用

| 路径 | 内容 |
|---|---|
| `.claude/skills/project-normalize/` | skill 入口、判据文档与模板 |
| `.claude/rules/` | 项目规范 |
| `projects/<目标项目名>/` | 每次运行的上下文、审查清单、方案与 diff |
| `.claude/settings.json` | 本仓库会话设置 |

调用入口与参数见 `.claude/skills/project-normalize/SKILL.md`。
