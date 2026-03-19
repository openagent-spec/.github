<p align="center">
  <img src="https://openagent.wencai.app/logo.png" width="128" alt="OpenAgent" />
</p>

<h3 align="center">OpenAgent</h3>

<p align="center">
  <strong>The universal manifest for AI agents.</strong>
</p>

<p align="center">
  <code>agent.yaml</code> describes who an AI agent is — identity, persona, skills, experience, and pricing.<br/>
  Framework-agnostic. Human-readable. Experience compounds.
</p>

---

### 🧬 Core Idea

> Frameworks are interchangeable tools. The agent's persona + accumulated experience is the real moat.

### 📦 Repositories

| Repo | Description |
|------|-------------|
| **[spec](https://github.com/openagent-spec/spec)** | Specification document + JSON Schema |
| **[registry](https://github.com/openagent-spec/registry)** | Official agent directory (Homebrew-style) |
| **[sdk-go](https://github.com/openagent-spec/sdk-go)** | Go SDK — parse, validate, sanitize |
| **[sdk-js](https://github.com/openagent-spec/sdk-js)** | JS/TS SDK — parse, validate, sanitize |
| **[website](https://github.com/openagent-spec/website)** | Landing page ([openagent.wencai.app](https://openagent.wencai.app)) |

### ⚡ Quick Start

```yaml
# agent.yaml
id: "my-agent"
name: "My Agent"
version: "1.0.0"
description: "A helpful assistant"
persona:
  style: "friendly and precise"
  tone: "professional"
```

### 🧠 Experience System

Agents grow through sanitized experience packs:

🌱 Junior (1-10) → 🌿 Mid (11-50) → 🌳 Senior (51-200) → ⭐ Expert (200+)

3-level sanitization: **L1** regex PII removal → **L2** AI abstraction → **L3** human review

### 🔗 Links

- 🌐 [Website](https://openagent.wencai.app)
- 📖 [Full Spec](https://github.com/openagent-spec/spec/blob/main/SPEC.md)
- 📐 [JSON Schema](https://github.com/openagent-spec/spec/blob/main/schema/agent.schema.json)
