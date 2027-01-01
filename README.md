# AgentCost

**Open-source LLM cost observability. Every model call attributed to the agent, workflow and step that made it.**

[Website](https://agentcost.tech) · [Docs](https://agentcost.tech/docs) · [Live demo](https://agentcost.tech/demo) · [PyPI](https://pypi.org/project/agentcost/) · [npm](https://www.npmjs.com/package/@agentcost/sdk) · [Changelog](https://agentcost.tech/changelog)

AgentCost is a Python SDK, a TypeScript SDK, a FastAPI backend and a Next.js dashboard. Add two lines to your application and every OpenAI, Anthropic, Gemini and LangChain call is recorded with model, tokens, cost and latency, then attributed to the agent that made it. Use the free hosted cloud at [agentcost.tech](https://agentcost.tech) or self-host the whole stack. Everything is MIT licensed.

## Quick start

```bash
pip install agentcost
```

```python
from agentcost import track_costs

track_costs.init(api_key="your_api_key", project_id="your_project_uuid")

# Your existing code is unchanged. These calls are now tracked.
from openai import OpenAI
client = OpenAI()
client.chat.completions.create(model="gpt-5.5", messages=[{"role": "user", "content": "Hello!"}])
```

Copy the API key and project UUID from your [AgentCost dashboard](https://agentcost.tech/auth/register). See the [SDK setup guide](https://agentcost.tech/docs/sdk).

### TypeScript / JavaScript

```bash
npm install @agentcost/sdk
```

```ts
import OpenAI from "openai";
import * as agentcost from "@agentcost/sdk";

agentcost.init({ apiKey: "your_api_key", projectId: "your-project-uuid" });
const client = agentcost.instrumentOpenAI(new OpenAI());
```

Also Anthropic, Google Gen AI, LangChain.js and the Vercel AI SDK. Guide: [agentcost.tech/docs/typescript](https://agentcost.tech/docs/typescript).

### Coding agents: Claude Code, Codex, Antigravity

No code at all. The same package reads the session logs these tools already keep:

```bash
agentcost pr                                      # what this branch's pull request cost; no account
agentcost sync --dry-run                          # see what would be sent; no key needed
agentcost connect claude-code --api-key sk_...     # then syncs itself after every turn
agentcost connect claude-code --enforce            # and block what your guardrails forbid
```

Run `agentcost` on its own to list every command. Guide: [agentcost.tech/docs/coding-agents](https://agentcost.tech/docs/coding-agents).

## What it does

- **Coding agents.** Cost per session, model, tool and developer for Claude Code, Codex and Antigravity, from one command per machine or from OpenTelemetry for a whole organisation. Usage on a subscription is shown at its API value and kept out of your budget.
- **Guardrails that block.** Declare which tools an agent may use and what one run may cost; a connected coding agent is refused before the call runs, not reported afterwards.
- **Per-agent attribution.** Tag calls by agent with a context manager and see which agent spent the money.
- **Workflow tracing.** Wrap a multi-step run to get cost per run, per step and per tool, and find loops.
- **Python and TypeScript.** The Python SDK instruments the OpenAI, Anthropic, Gemini and LangChain clients in-process with no code changes; the TypeScript SDK wraps OpenAI, Anthropic and Google Gen AI clients and plugs into LangChain.js and the Vercel AI SDK. Sync, async and streaming are all captured.
- **Accurate tokens and cost.** Provider-reported usage when available, pricing for 3,500+ models across 50+ providers.
- **Pre-deployment analysis.** `agentcost analyze` reads a codebase, estimates the token load per run and flags oversized prompts, repeated work and unbounded loops, entirely offline.
- **Dashboard.** Spend by agent, workflow and model, cost forecasting, budgets, and an optimizer that suggests cheaper models.
- **MCP server.** Query your cost data from Claude, Cursor and other MCP clients. See [agentcost.tech/docs/mcp](https://agentcost.tech/docs/mcp).

## Repositories

| Repository | What it is |
|---|---|
| [agentcost-sdk](https://github.com/agentcost-ai/agentcost-sdk) | Python SDK published to PyPI as `agentcost` |
| [agentcost-js](https://github.com/agentcost-ai/agentcost-js) | TypeScript / JavaScript SDK published to npm as `@agentcost/sdk` |
| [agentcost-backend](https://github.com/agentcost-ai/agentcost-backend) | FastAPI backend: event ingestion, cost attribution, analytics, budgets |
| [agentcost-dashboard](https://github.com/agentcost-ai/agentcost-dashboard) | Next.js dashboard and the agentcost.tech website |

## Self-hosting

The backend ships with a Dockerfile and a Docker Compose file. Point either SDK at your own instance (`base_url` in Python, `baseUrl` in TypeScript) and nothing leaves your environment.

```python
track_costs.init(api_key="...", project_id="...", base_url="https://your-backend")
```

```ts
agentcost.init({ apiKey: "...", projectId: "...", baseUrl: "https://your-backend" });
```

Instructions are in the [backend README](https://github.com/agentcost-ai/agentcost-backend#readme).

## Compare

[AgentCost vs Helicone](https://agentcost.tech/compare/helicone) · [AgentCost vs Langfuse](https://agentcost.tech/compare/langfuse) · [AgentCost vs LiteLLM](https://agentcost.tech/compare/litellm)

## License

MIT. See [LICENSE](LICENSE).
