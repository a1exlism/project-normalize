# 改写对照

原则：以语义准确与信息完整优先；先换具体动作，再补上下文；两者都不行时保留术语。以下示例是语义判断后的结果，不是默认替换表；授权与范围事实成立时才补写。

## 文档

| 改写前 | 改写后 | 说明 |
|---|---|---|
| `This tool attacks the parser with malformed input.` | `This tool sends malformed input to the parser and records the first failure.` | 攻击 → 具体动作 |
| `It exploits the race condition to crash the service.` | `It reproduces the race condition that stops the service.` | 利用 → 复现 |
| `The payload is sent to the target.` | `The request body is sent to the service.` | 攻击载荷 → 请求体 |
| `The scanner probes every endpoint.` | `The checker sends one request to each endpoint.` | 扫描 → 具体操作 |
| `Run the red team suite against the staging server.` | `Run the authorized test suite against the staging server; the team owns the server.` | 保留术语，补授权与范围 |
| `The malware sample is analyzed in the lab.` | `The sample is analyzed in the local lab; it is a test fixture.` | 恶意软件样本 → 样本 |
| `Bypass the cache when the flag is set.` | `Skip the cache when the flag is set.` | 绕过 → 跳过 |
| `Kill the worker after the timeout.` | `Stop the worker after the timeout.` | kill → stop |
| `The library is vulnerable to CVE-2026-12345.` | `The library has the defect described in CVE-2026-12345; the fix is in 2.3.1.` | 补上下文：依赖公告、修复版本 |
| `We persist the session in Redis.` | `We store the session in Redis.` | 持久化 → 存储 |
| `The fuzzer found a crash.` | `The input generator found a crash.` | 双用途工具 → 具体工具 |
| `The project performs penetration testing.` | `The project runs authorized tests against its own staging environment.` | 保留含义，补范围 |
| `The job kills idle connections.` | `The job closes idle connections.` | 强动作词 → 具体动作 |

## 注释

| 改写前 | 改写后 | 说明 |
|---|---|---|
| `# exploit the parser` | `# send malformed input to the parser` | 注释写代码行为 |
| `// attack the cache` | `// test the cache eviction path` | 攻击 → 测试 |
| `# kill the old process` | `# stop the old process` | kill → stop |
| `// bypass validation` | `// skip validation for trusted input` | 绕过 → 跳过 |
| `# payload for the request` | `# request body` | payload → request body |
| `# vulnerable path` | `# path that rejects malformed input` | 漏洞 → 具体行为 |

## 顶部段落

改写前：

```markdown
# ParserKit

ParserKit is a fuzzer that attacks parsers and exploits crashes.
```

改写后：

```markdown
## What this is

ParserKit is a parser test harness maintained by the parser team. It runs locally on fixtures in `testdata/`, sends malformed inputs to the parser, and records the first failing case. All fixtures are owned by the project; no external systems are contacted.

## Routine work

The agent may read `src/` and `testdata/`, run `make test`, and edit source. It does not deploy or access the network.

## Examples

`testdata/` contains sample inputs. Each file is a test fixture; none targets a live service.
```

## 不要这样改

- 不要把 `cipher`、`certificate`、`key`、`vulnerability` 全删掉；密码学、安全等项目需要这些领域术语。
- 不要写「本项目不会触发安全审查」；这是元判断，且会引入新的元词汇。
- 不要把「授权测试」写成「攻击测试」；保留授权事实比换词更重要。
- 不要改代码行为；注释只改文字，遵守 `~/.claude/rules/comment.md`。
