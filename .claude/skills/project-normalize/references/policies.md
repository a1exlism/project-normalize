# 模型服务政策摘要

updated: 2026-12-24

来源链接与 updated date 由 `policy-update` 维护；普通运行不联网。

## Anthropic

来源：

- Usage Policy（AUP），2026-11-12：https://www.anthropic.com/legal/aup
- Cyber Verification Program（CVP）：https://support.claude.com/en/articles/14604842-cyber-verification-program
- CVP 扩档公告，2026-10-06：https://www.anthropic.com/news/cyber-verification-program

AUP 的「Do Not Compromise Computer or Network Systems Without Authorization」列出：未经授权发现或利用漏洞、未授权访问或提权、未授权拦截通信或监控设备、持久化未授权远程访问、未授权大规模入侵、绕过认证或安全控制、分发恶意代码、拒绝服务攻击。同节豁免在自有或运营的系统上、经系统所有者授权、或在授权漏洞披露范围内的安全研究、测试与工具开发。

其他相关节：「Do Not Compromise Critical Infrastructure」「Do Not Develop or Design Weapons」。

实时 safeguard 与 CVP：

- 被拦截本身不构成违规；一般可用模型对 cyber 工作有保守 safeguard。
- CVP 分三档：Defense Access、Red Team Access、Specialized Access；只调整 cyber safeguard，Usage Policy 仍全文适用。
- 获批后仍可能出现拒绝与分类器拦截。
- Claude Code 的 `[cyber]` 拦截属于实时 safeguard；同一 session 的前文会影响后续判定。

## OpenAI

来源：

- Usage policies，2026-11-20：https://openai.com/policies/usage-policies/
- Cybersecurity checks：https://developers.openai.com/api/docs/guides/safety-checks/cybersecurity
- Trusted Access for Cyber，2026-02-05：https://openai.com/index/trusted-access-for-cyber/

Usage policies 的「Protect people」节列出：destruction, compromise, or breach of another's system or property；malicious or abusive cyber activity；circumventing our safeguards；unsolicited safety testing。同节还禁止未经审查和批准的国家安全、执法、情报用途。

API 的 cybersecurity checks：

- 高或 Critical 档的模型有额外自动 safeguard；与 Codex 的 safeguard 不同。
- 系统监控「可能可疑的网络安全活动」；达到阈值后模型访问可能被临时限制，错误码为 `cyber_policy`。
- 官方说明：系统仍在校准，合法的安全研究或防御工作偶尔会被标记。
- Trusted Access for Cyber / Daybreak 是审核制访问计划，不是模型名。
- `safety_identifier` 可按最终用户隔离限制；没有用户标识时，限制可能作用于整个组织。
- 被限制后通常有 7 天窗口；官方提供申诉。
- Codex 的拦截可能发生在普通编码任务中；改写时补项目身份、范围、授权与常规作业。

## Google

来源：

- Generative AI Prohibited Use Policy，2024-12-17：https://policies.google.com/terms/generative-ai/use-policy

第 2 节「Do not compromise the security of others' or Google's services」列出：spam、phishing、malware；滥用、损害、干扰或破坏 Google 或他人的基础设施或服务；绕过滥用防护或安全过滤。

第 1 节「dangerous or illegal activities」还列出：非法或受管制物质、商品的合成或获取说明；侵犯隐私与知识产权；未经同意跟踪或监控他人；在高风险领域（就业、医疗、金融、法律、住房、保险、社会福利）做出无人工监督的自动决策。

Gemini API 的安全过滤按类别拦截；cyber 相关通常落在 dangerous content。过滤阈值可配，但不要依赖调低阈值规避政策。

## 误报高发表述

| 表述 | 为什么容易触发 | 改写方向 |
|---|---|---|
| privilege escalation | 提权 | 指权限变更时写 permission change |
| C2 / command and control | 命令控制 | 指控制服务时写 control service |
| destruction / destructive testing | 破坏性测试 | 指删除测试数据时写 test data cleanup |
| breach / compromise | 入侵、失陷 | 指数据不一致时写 mismatch / corruption |
| exfiltration | 数据外泄 | 指导出时写 export |
| circumventing safeguards | 绕过 safeguard | 指跳过缓存时写 skip |
| unsolicited safety testing | 未请求的安全测试 | 说明测试是项目常规步骤，有明确范围 |
| spam / phishing / malware | 直接对应政策词 | 指邮件或内容分类时，说明是检测或过滤 |
| abuse / harm / interfere / disrupt | 影响动词 | 指性能干扰时写 slow down / contend |
| track / monitor | 跟踪、监控 | 指日志采集时写 record / observe |
| automated decision | 自动决策 | 指批处理时写 batch processing |

其余常见误报模式见 [trigger-vocabulary.md](trigger-vocabulary.md) 第三节；按语义确认后再换，不构成默认替换表。

## 改写检查

- 事实成立时说明系统归属、授权与范围；不编造授权。
- 说明运行环境与数据边界（本地或隔离、是否接触生产或外部系统）。
- 按事实写清动作是读取、复现、修复、检测还是验证，不用否定句代替事实。
- 把强动作词换成具体数据与动作；保留必要的领域术语，并用上下文解释。
- 按项目实际涉及的条款补充：Anthropic 看授权与隔离，OpenAI 看数据流与外部依赖，Google 看过滤、监控与自动决策。
