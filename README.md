# Hamzah Muhammad

Co-founder and CTO of [Minni AI](https://minniai.com) in Toronto. Former Amazon software engineer.

Minni AI makes software that cuts the token spend of AI coding agents, and an app that makes the Windows PC you already own faster.

## Minni AI

| Product | What it does |
|---|---|
| [MinniCode](https://github.com/MinniAI-com/minnicode-cli) | Our open source, low-cost, open-model coding agent for the terminal, in beta. You pick the model: NVIDIA, OpenRouter or Claude on your own key, or a model on your own computer. It reads your code, makes the change, runs the tests and opens pull requests. |
| [MinniMemoryMCP](https://minniai.com/minnimemorymcp) | Splits the memory of Claude Code and Codex into a small part that always loads and files that load only when a task needs them. It cuts Claude Code session cost by an estimated 25 to 35%, based on our testing. On [npm](https://www.npmjs.com/package/minnimemory) and as a [Claude Code plugin](https://github.com/MinniAI-com/minnimemory-plugin). |
| [MinniMemoryAgent](https://minniai.com/minnimemoryagent) | For companies, in development. Shows what your coding agents load every turn in each repository and what it costs. Then it keeps that in order with pull requests that a person on your side merges. |
| [Buzz](https://minniai.com/buzz) | Your PC optimization agent for Windows. It checks your PC, changes only what you approve, and shows what can be undone before you apply it. |

We test our memory savings against Claude Code on its own, and a blind judge checks the answers. [See the results](https://minniai.com/evidence).

Talk to us at [minniai.com](https://minniai.com).

## Also building

[Prime Investing Capital](https://primeinvestingcapital.org) is an AI trading floor with paying users. Prediction engines scan for stock setups, and each user gets their own AI trading persona, portfolio review and options flow.

## Open source

| Project | What it does |
|---|---|
| [SafeDataBaseMCP](https://github.com/Hamzah-Muhammad/SafeDataBaseMCP) | An MCP server for databases. Reads run right away. A write is previewed in a transaction that gets rolled back, and only that preview can be committed. SQLite, Postgres or AWS RDS. |
| [OpenCodingAgent](https://github.com/Hamzah-Muhammad/OpenCodingAgent) | An open source terminal coding agent on DeepSeek V4 through NVIDIA. Edits files, runs shell and git, opens PRs. Locked to one folder and refuses to read secrets files. |
| [Ticket2PR](https://github.com/Hamzah-Muhammad/Ticket2PR) | Give it a GitHub issue, get a pull request back. Built on the Claude Agent SDK. It never merges, and the tests make sure of that. Desktop app and CLI. |
| [LangGraphAgentTemplate](https://github.com/Hamzah-Muhammad/LangGraphAgentTemplate) | A starting point for agents on LangChain and LangGraph 1.x. Five workflow modes, human approval, long term memory, context compaction, evals and CI come built in. You add the prompt, tools and eval cases. |
| [PricingWebapp](https://github.com/Hamzah-Muhammad/PricingWebapp) | A stock price simulator using Geometric Brownian Motion and Black Scholes pricing, in a trading terminal style UI. Node and React. |
| [PCTuner](https://github.com/Hamzah-Muhammad/PCTuner-Optimization-Tool) | A Windows desktop app that applies PC performance tweaks. It logs every change so it can be undone, and makes a restore point first. |
| [The Edge overview](https://github.com/Hamzah-Muhammad/TheEdge-Overview) | How The Edge, Prime Investing Capital's trading floor, was built and how it fits together. The source is closed. |

## Stack

| Area | Tools |
|---|---|
| Agents | Claude Agent SDK, OpenAI SDK, LangChain, LangGraph, MCP |
| Backend | Python, FastAPI, Node.js, Java, PostgreSQL |
| Frontend | TypeScript, React, Next.js |
| Infra | AWS, Docker, Kubernetes, GitHub Actions |
