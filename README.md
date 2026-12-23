# project-normalize

project-normalize 是本地运行的 Claude Code skill，用于为项目生成合规上下文环境，并审查改写文档、代码注释与 auto memory 中容易被误读或触发模型安全审查的表述；不改代码行为、代码标识符与代码字符串。

## 内容

| 路径 | 内容 |
|---|---|
| `.claude/skills/project-normalize/SKILL.md` | skill 入口与流程 |
| `.claude/skills/project-normalize/references/` | 政策摘要、注意力机制、触发类别与误报模式 |
| `.claude/skills/project-normalize/assets/` | 上下文、派发、审查与改写模板 |

## 使用

在本仓库根目录启动 Claude Code，然后调用：

- `/project-normalize context <项目路径>`：生成或更新合规上下文
- `/project-normalize audit <项目路径>`：只审查，不改写
- `/project-normalize dispatch <项目路径>`：生成派发上下文片段
- `/project-normalize policy-update`：更新政策摘要

目标路径除 `policy-update` 外必填，且须为 git 仓库。每次运行的产物写入 `projects/<目标项目名>/`（已忽略）；默认不提交、不推送，不改目标项目代码，不在目标项目内留下其他文件。`policy-update` 会读取公开政策页面，其余流程只读写本机文件。

## 边界

skill 不安装进目标项目，不软链到 `~/.claude/skills`；只改文档、注释与 memory 中的描述，不改变目标项目的 agent 逻辑（settings、hooks、skill 执行逻辑）。
