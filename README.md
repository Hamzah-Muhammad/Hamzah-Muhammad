# Hamzah Muhammad

Co-founder and CTO of [Minni AI](https://minniai.com) in Toronto. I studied electrical engineering at McMaster and was a software engineer at Amazon.

## Minni AI

**Agentic Software & Hardware Optimization.** We make AI agents use fewer tokens, and we make the Windows PC you already own perform better. The idea is the same for both: get more out of what you already have.

### Software: fewer tokens for AI agents

Tokens are what AI companies bill for. Coding agents send their memory, instructions and history to the model again on every turn, so you keep paying for text it has already read. We make that part smaller.

- **[MinniMemoryMCP](https://minniai.com/minnimemorymcp)** cuts Claude Code session cost by an estimated 25 to 35%, based on our testing. It keeps a small core of the agent's memory loaded and opens the rest only when a task needs it. It works with Claude Code and Codex. Get it on [npm](https://www.npmjs.com/package/minnimemory) or as a [Claude Code plugin](https://github.com/MinniAI-com/minnimemory-plugin).
- **[MinniCode](https://github.com/MinniAI-com/minnicode-cli)** is our own low-cost, open-model coding agent for the terminal, open source and in beta. The memory layer from MinniMemoryMCP is built in. You pick the model: NVIDIA, OpenRouter, Claude or one on your own computer.
- **[MinniMemoryAgent](https://minniai.com/minnimemoryagent)** is for companies, and still in development. It shows what their coding agents load in every repository and what that costs. Then it opens pull requests that make it smaller, and the company decides what to merge.

### Hardware: more performance from the same PC

Background apps, power saving and default game settings can slow a Windows PC down.

- **[Buzz](https://minniai.com/buzz)** is your PC optimization agent. It checks your PC and suggests changes for speed and FPS. It changes only what you approve, and shows what can be undone before you apply it. A mode for running AI models on your own PC is in development.

### How we test

We test our token savings against Claude Code on its own, and a blind judge grades the answers. [See the token results](https://minniai.com/evidence). For Buzz, we recorded FPS before and after in two games on one PC. [See the FPS results](https://minniai.com/buzz).

Talk to us at [minniai.com](https://minniai.com) or [admin@minniai.com](mailto:admin@minniai.com).

## Projects outside Minni AI

- **[The Edge](https://github.com/Hamzah-Muhammad/TheEdge-Overview)** is an AI trading floor with paying users. I designed and built it as the only engineer of [Prime Investing Capital](https://primeinvestingcapital.org). The code is closed, so the link goes to a write-up of how it works.
- **[SafeDataBaseMCP](https://github.com/Hamzah-Muhammad/SafeDataBaseMCP)** lets an AI agent work on a database safely. Every write is previewed first, and only that preview can be committed. It supports SQLite, Postgres and AWS RDS.
- **[Ticket2PR](https://github.com/Hamzah-Muhammad/Ticket2PR)** turns a GitHub issue into a tested pull request. A person always does the merge. Built on the Claude Agent SDK.
- **[LangGraphAgentTemplate](https://github.com/Hamzah-Muhammad/LangGraphAgentTemplate)** is a starting point for agents on LangChain and LangGraph, with human approval, long-term memory, evals and CI already built.
- **[PricingWebapp](https://github.com/Hamzah-Muhammad/PricingWebapp)** simulates stock prices with Geometric Brownian Motion and prices options with Black-Scholes.

Earlier projects: [OpenCodingAgent](https://github.com/Hamzah-Muhammad/OpenCodingAgent), a terminal coding agent written without a framework, and [PCTuner](https://github.com/Hamzah-Muhammad/PCTuner-Optimization-Tool), a Windows tuning app that logs its changes so they can be undone.

## What I work with

- **Agents:** Claude Agent SDK, OpenAI SDK, LangChain, LangGraph, MCP
- **Backend:** Python, FastAPI, Node.js, Java, PostgreSQL
- **Frontend:** TypeScript, React, Next.js
- **Infrastructure:** AWS, Docker, Kubernetes, GitHub Actions
