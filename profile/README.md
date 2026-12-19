<div align="center">

# Corvin Labs

### The amplifier for Claude Code.

**Claude Code brings the intelligence. CorvinOS brings the judgement.**

[Website](https://corvin-labs.com/) · [CorvinOS](https://github.com/CorvinLabs/CorvinOS) · [Marketplace](https://github.com/CorvinLabs/Corvin-Marketplace) · [YouTube](https://www.youtube.com/@CorvinLabs)

</div>

---

**CorvinOS** is the open-source, self-hosted system layer around the agent you already use: Claude Code by default, or Codex, OpenCode or Copilot CLI. It remembers across sessions, puts a gate in front of every step that changes something, picks the right model for every turn and writes down what each check finds. The final say over risk stays with you.

```sh
curl -fsSL https://corvin-labs.com/install.sh | sh
```

▶ **[Watch the 3-minute tour](https://www.youtube.com/watch?v=w4MSd5NYR2o)**

## Why CorvinOS

| Problem | What CorvinOS does |
|---|---|
| Tokens burned on the biggest model | Picks Haiku, Sonnet or Opus per turn and prices every turn. **−60.3 % vs. Opus 5** on the maintainer's install, [reproducible from the audit chain](https://github.com/CorvinLabs/CorvinOS/blob/main/docs/overview/token-savings.md). |
| Nobody can prove what the AI did | Hash-chained audit log per tenant, boot tripwire, GDPR and EU AI Act [by design](https://github.com/CorvinLabs/CorvinOS/blob/main/docs/claude-ref/compliance-baseline.md). |
| Agents forget and never improve | Session ledger, graded skill memory, [self-learning in the shadow first](https://github.com/CorvinLabs/CorvinOS/blob/main/docs/overview/self-learning.md). |
| It doesn't scale past one person | Roles, quotas and consent across 7 messengers, plus [signed A2A](https://github.com/CorvinLabs/CorvinOS/blob/main/docs/overview/a2a.md) between instances. |

## Repositories

- **[CorvinOS](https://github.com/CorvinLabs/CorvinOS)** — the self-hosted agentic OS
- **[Corvin-Marketplace](https://github.com/CorvinLabs/Corvin-Marketplace)** — personas, forge tools, skills, extension layers, bridge adapters and workflow packages

## In your IDE

[VS Code](https://marketplace.visualstudio.com/items?itemName=corvinos.corvinos-chat) · [Open VSX](https://open-vsx.org/extension/corvinos/corvinos-chat) · [PyCharm](https://plugins.jetbrains.com/plugin/37325-corvinos)

---

<sub>Open source · Apache-2.0 · Self-hosted · Same signal. More judgement.</sub>
