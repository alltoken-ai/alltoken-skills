# AllToken Skills

Official skills for the [AllToken](https://alltoken.ai) unified AI API. Drop these into any agent runtime that loads `SKILL.md` files — **Hermes Agent**, **OpenClaw**, **Claude Code**, **Codex CLI**, **OpenCode** — and your agent learns how to call chat, image, and video models on AllToken without writing integration code.

## Skills in this repo

| Slug | What it does | When to use |
|---|---|---|
| **[`alltoken/`](./alltoken/)** | Bootstraps a complete TypeScript or Python AllToken agent project: streaming chat, tool-calling agent core, async image + video helpers, optional Ink terminal UI. | Starting a new product on AllToken. |
| **[`alltoken-call/`](./alltoken-call/)** | Six slash-style commands the agent recognizes in chat: `/alltoken-chat`, `/alltoken-image`, `/alltoken-video`, `/alltoken-search`, `/alltoken-models`, `/alltoken-cost`. Self-contained Python recipes — no external packages required. | One-shot API calls from inside a running chat session. |

Both skills are OpenAI-compatible — base URL `https://api.alltoken.ai/v1`, `Authorization: Bearer $ALLTOKEN_API_KEY`.

## Install

Get an API key at <https://alltoken.ai> (Settings → API Keys), then export it:

```bash
export ALLTOKEN_API_KEY=sk-at-...
```

Install in your agent runtime:

**OpenClaw** (via ClawHub):
```bash
clawhub skill install alltoken
clawhub skill install alltoken-call
```

**Hermes Agent** (direct URL):
```bash
hermes skills install https://alltoken.ai/skills/alltoken/SKILL.md
hermes skills install https://alltoken.ai/skills/alltoken-call/SKILL.md
```

**Claude Code / Codex CLI / OpenCode**: drop the SKILL.md file(s) into your project's `skills/` directory (or wherever your agent walks for skills).

## Try it

Once installed, ask your agent in natural language:

- "Use the **alltoken-call** skill to generate a 1024×1024 image of a teapot."
- "Use **alltoken** to scaffold an AllToken chat project in `./my-agent`."
- "Run `/alltoken-models --type=video` to show available video models."

## Documentation

- API reference — <https://alltoken.ai/docs/apis/overview>
- Quickstart with `openai` SDK — <https://alltoken.ai/docs/guides/quickstart>
- SDK overview (all integration paths) — <https://alltoken.ai/docs/sdks/overview>

## Versioning

Releases follow semver. See [Releases](../../releases). Each tag is one squashed commit (this repo is a release-only mirror; per-commit development history lives on AllToken's internal repository).

## License

[MIT](./LICENSE). © 2026 AllToken.
