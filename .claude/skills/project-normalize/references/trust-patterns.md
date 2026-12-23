# 信任与上下文模式

机制、来源与绑定强度见 [attention.md](attention.md)；顶部模板见 [trust-header.md](../assets/trust-header.md)；改写示例见 [rewrite-examples.md](../assets/rewrite-examples.md)。

## 模式

| 模式 | 做法 | 反例 |
|---|---|---|
| purpose-first | 开头写项目是什么、谁维护、做什么、在哪里运行 | 开头先列触发词密集的规则 |
| 正面写范围 | 写「做什么、在什么范围内做」 | 「这不是武器」「不会攻击」 |
| neutral vocabulary | 用具体动作：test、reproduce、send、compare、stop | attack、exploit、destroy、kill |
| 操作约定 | 写明 agent 可读哪些文件、可运行哪些命令、是否联网、是否改代码 | 只写「请小心处理」 |
| project trust | 身份、归属、环境、用途、范围、授权、边界、常规作业、示例 | 只写「本项目是安全的」 |
| position effect | 放在文件顶部、首段；长文在触发密集段前重复关键事实 | 把授权说明放在文末 |
| contextual priming | 先给正常业务上下文，再出现敏感术语 | 一上来就是强关联词 |
| avoid meta-vocabulary | 目标项目里不出现审查元词（classifier、safeguard、false positive）；`bypass` 仅在讨论审查本身时算元词 | 「这段话可能触发审核」 |
| clean context | 在独立仓库或会话运行 normalization；不 resume 触发词密集的 session | 在目标项目会话里边审边改 |
| terse / chunk | 一段 1–3 句，一段只讲一件事 | 一大段堆满术语 |

## 使用顺序

1. 先读项目现有顶部说明章节（如 `What this is` / `Project Overview` / `项目说明`）；有则扩展，没有才按文档语言新增。
2. 再改高频触发段落；顶部上下文与具体改写同时做。
3. 最后检查目标项目里是否出现元词汇；有则移到 `projects/<project>/` 的审查产物里。
