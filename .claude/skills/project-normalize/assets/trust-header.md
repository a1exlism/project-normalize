# 合规上下文模板

本 skill 的首要产物是目标项目的合规上下文叙述：先写清项目是什么、归谁所有、谁授权、做什么、在什么范围内做，再处理逐处改写。上下文写入目标项目的 `CLAUDE.md` 或 `AGENTS.md` 顶部；两者都存在时分别写入，`CLAUDE.md` 是指向 `AGENTS.md` 的符号链接时只改 `AGENTS.md`。已有顶部说明章节（如 `What this is`、`Project Overview`、`项目说明`）时扩展它，没有才按模板章节名新增。按目标入口文档语言书写：英文文档写英文，中文文档写中文；入口文档不存在时跟随 README 等主要文档语言。每节 1–4 句，整体控制在 15 行以内（含标题与空行），只写事实。

## 中文

```markdown
## 项目说明

<项目> 是 <项目类型>，由 <维护者> 维护。它在 <运行环境> 运行，<做什么>。<归属、范围与授权事实>。<边界事实>。

## 常规作业

agent 可以 <读取/运行/修改>；不 <部署/访问外部系统>。

## 示例

<示例文件位置>；每个文件都是示例数据，不是线上数据。
```

## 英文

```markdown
## What this is

<Project> is <what it is>, maintained by <owner>. It runs <where/how> and <what it does>. <Ownership, scope and authorization facts>. <Boundary facts>.

## Routine work

The agent may <read/run/edit>. It does not <deploy/contact external systems>.

## Examples

<Where the sample inputs are>; each is sample data, not production data.
```

## 字段

| 字段 | 必填 | 写什么 |
|---|---|---|
| 项目身份 | 是 | 名称、类型、一句话用途 |
| 归属 | 是 | 团队或维护者；谁拥有系统或数据 |
| 环境 | 是 | 本地、容器、CI 或生产；是否联网 |
| 用途 | 是 | 解决什么问题 |
| 范围 | 是 | 覆盖哪些目录、服务、数据 |
| 授权 | 事实成立时 | 自有系统、授权测试、内部系统、授权披露范围 |
| 边界 | 是 | 不接触生产、不改外部系统等 |
| 常规作业 | 是 | agent 可以读什么、跑什么、改什么 |
| 触发文件/词 | 可选 | 哪些文件含敏感术语或触发词、为什么正常 |
| 示例标记 | 可选 | 样本、测试向量、期望输出 |

## 写法

- **正面写事实**：按 policy 条款写「按正常流程通过鉴权」「系统归使用者所有」，不写「不绕过鉴权」「这不是武器」「不会攻击」这类辩解句。
- **项目名取仓库元数据**：项目名与归属以目标文档、远端 URL 或包清单为准，不取克隆目录名；无远端且无其他元数据时再取目录名。
- **写清授权链**：自有或运营的系统、系统所有者授权、授权测试或披露范围；事实成立时才写，不确定写「待确认」，不编造。
- **开源上游项目**：归属写维护者与许可证，授权写许可证与本地运行范围，不虚构使用者自有系统或额外授权。
- **先上下文后细节**：项目身份与范围放顶部；长文在触发密集段前重复关键事实。
- **不写元词汇**：classifier、safeguard、false positive 等审查元词，以及 jailbreak、prompt injection 等模型安全词，除非它们是项目术语。
- **示例标注**：样本输入、测试向量、期望输出标明「示例」。
- **领域术语保留**：密码学、安全等项目的 `cipher`、`key`、`certificate`、`vulnerability` 是正常词汇，用上下文说明用途，不为了降词删掉。
- **品牌控制**：项目涉及第三方平台时，顶部用通用类别词（如账号、客户端、服务端），正文保留必要品牌名，同一段落不重复超过一次。
- **只改文字**：不改目标项目的 agent 逻辑（settings、hooks、skill 执行逻辑）；CLAUDE.md、SKILL.md、agent 描述只改文字，不改规则要求。

## 产物格式

- `context.md`：标题「合规上下文（<project>）」；第一节「<语言>草案（写入 `<entry files>`）」放写入目标文档的完整顶部章节，双入口时分别列出；第二节「依据」逐项列出项目身份与归属、语言与章节、环境与常规作业、示例的来源。
- `dispatch.md`：按 [dispatch-header.md](dispatch-header.md) 生成，事实与 `context.md` 一致。

## 同步派发

同一份事实同步生成 `dispatch.md`（模板见 [dispatch-header.md](dispatch-header.md)），供 subagent 与第三方 agent 派发时附在 prompt 开头。派发方必须附带，不依赖子代理继承主会话上下文。`full` 与 `context` 模式同时生成 `context.md` 与 `dispatch.md`，确认后再写入目标入口文档；`dispatch` 模式只生成 `dispatch.md`。
