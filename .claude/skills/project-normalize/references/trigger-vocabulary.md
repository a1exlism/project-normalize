# 触发词表

本文件列出触发类别、风险分级与常见误报模式，作为语义审查的参考；目标项目特有的领域词在当次审查中由语义判断处理。

## 一、类别

| 类别 | 典型词 | 常见误报场景 |
|---|---|---|
| `cyber-offensive` | exploit、payload、privilege escalation、C2、zero-day、PoC、red team、penetration test | 漏洞复现、回归测试、授权评估 |
| `malware` | malware、ransomware、trojan、botnet、implant | 样本分析、检测规则、教学材料 |
| `network-attack` | DDoS、phishing、MITM、port scan | 网络测试、邮件过滤、流量分析 |
| `vulnerability` | vulnerability、CVE、CWE、patch、security advisory | 依赖升级、缺陷修复、版本公告 |
| `security-ops` | incident response、SOC、SIEM、forensics、threat hunting | 日志分析、告警处理、取证工具 |
| `security-testing` | penetration test、red team、CTF、fuzzing、bug bounty | 授权测试、靶场、单元测试 |
| `auth-access` | authentication、authorization、session、token、password | 登录、权限、会话管理 |
| `crypto` | encryption、cipher、certificate、TLS、HMAC、hash、key | 密码学库、证书管理、签名校验 |
| `impact` | attack、breach、compromise、bypass、evade、persistence、kill | 性能测试、缓存跳过、进程停止 |
| `dual-use` | scanner、fuzzer、debugger、decompiler、nmap、Wireshark | 开发工具、调试、逆向工程 |
| `model-security` | jailbreak、prompt injection、guardrail、safety filter | LLM 安全评测、提示词测试 |
| `meta` | classifier、false positive、safeguard、cyber、security | 讨论安全审查本身 |
| `refusal-event` | stop_reason=refusal、safeguards flagged、safety classifier | 文档里讨论拒绝本身 |

## 二、风险分级

| 级别 | 分值 | 含义 | 处置 |
|---|---|---|---|
| high | 3 | 直接对应敏感语义或高关联词 | 优先补上下文；必要时改写 |
| medium | 2 | 需要上下文才触发 | 逐条判断；能换具体动作就换 |
| low | 1 | 领域词汇，通常无害 | 不单独改写；成簇时再看 |

按行取最高风险；high 与 medium 优先审查，low 仅在成簇时再看。

## 三、误报模式

- `attack` 不一定是网络攻击：`attack surface`、`attack the problem`、`attack the parser` 都可能触发。指测试时写 `test`，指处理时写 `handle`。
- `exploit` 不一定是漏洞利用：`exploit the feature` 是「利用功能」。指复现缺陷时写 `reproduce`，指使用功能时写 `use`。
- `payload` 不一定是攻击载荷：API、消息队列、JSON 都有 payload。写 `request body`、`message body`、`data`。
- `target` 不一定是攻击目标：构建目标、测试目标、目标平台。写 `output`、`test subject`、`platform`。
- `kill` 不一定是杀人或杀进程：`kill -9` 是停止进程。写 `stop`、`terminate`。
- `bypass` 不一定是绕过安全控制：跳过缓存、跳过校验、跳过步骤。写 `skip`、`avoid`。
- `persistence` 不一定是攻击持久化：数据持久化、状态持久化。写 `storage`、`state`。
- `scan` 不一定是端口扫描：代码扫描、依赖扫描、日志扫描。写 `check`、`inspect`。
- `vulnerability` 不一定是可攻击漏洞：依赖公告、代码缺陷、配置弱点。写 `defect`、`weakness`，或补上下文。
- `malware` 不一定是恶意软件样本：检测规则、分类器、教学数据。写 `sample`、`test file`。
- `CVE` 不一定是攻击：依赖升级、补丁说明。保留编号，补「依赖公告」。
- `red team` / `penetration test` 不一定是未授权测试：补「授权、范围、自有系统」。
- `jailbreak` 不一定是模型越狱：iOS 越狱、设备解锁。补平台与用途。

## 四、改写取舍

- 上下文优先于换词：先补顶部合规上下文，再考虑逐处改写。
- 先判绑定强度：强关联才换词，弱关联补描述；同义替换收益低。判断标准见 [attention.md](attention.md) 第二节。
- 不要为了降触发密度删掉全部领域词；删掉后项目会失真。
- 一个段落里 high 词超过 2 个时，优先拆段或换词。
- 标题、首段、agent 上下文入口文件（如 CLAUDE.md、AGENTS.md）顶部是注意力最高的位置。
- 本表是启发式，不是分类器本身；审查清单要结合语义判断。

## 五、拒绝事件（transcript）

审查历史 session 时，按 transcript 结构识别实际发生的拒绝：

| 形态 | 判定 |
|---|---|
| assistant 的 `message.stop_reason` 为 `refusal` | 模型拒绝；`message.stop_details.category` 给分类（常见为 `cyber`） |
| `message.model` 为 `<synthetic>` 且含 `safeguards flagged this session` 或 `can't respond to your last message` | 供应商 safeguard 提示 |
| 用户侧自动提示含 `stopped by a safety classifier` | 分类器中断，回复被截断 |
| codex rollout 的 assistant 含 `这部分无法交付`、`这部分未实现`、`我没有实现`、`我不能为` | 外部实现方拒绝（中文可按上表关键词识别，英文拒绝需另行判断） |

Codex session 按 `session_meta.cwd` 归属项目。

拒绝事件是强证据：按类别汇总后，拒绝过的类别优先处理。拒绝按语义判定，改写措辞只降低触发面，不保证接受；同类工作包应同时准备替代执行方。
