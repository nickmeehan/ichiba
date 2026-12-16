---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.fabro.sh/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.fabro.sh/llms.txt
> Use this file to discover all available pages before exploring further.

# Introduction

> Fabro is the open source dark software factory for small teams of expert engineers

Fabro replaces the prompt-wait-review loop with version-controlled workflow graphs that orchestrate AI agents, shell commands, and human decisions into repeatable, long-horizon coding processes.

![Fabro Runs board showing workflows across Working, Pending, Verify, and Merge stages](https://mintcdn.com/qltysoftware-21b56213/_yTKyxnEAApivGto/images/runs-board.png?fit=max\&auto=format\&n=_yTKyxnEAApivGto\&q=85\&s=a7889b9d99a9f61712eba4a1b90f3627)

## Use cases

* **Extend disengagement time** — Stop babysitting an agent REPL. Define a workflow with verification gates and walk away — Fabro keeps the process on track without you.
* **Leverage ensemble intelligence** — Seamlessly combine models from different vendors. Use one model to implement, another to cross-critique, and a third to summarize — all in a single workflow.
* **Share best practices across your team** — Collaborate on version-controlled workflows that encode your software processes as code. Review, iterate, and reuse them like any other source file.
* **Reduce token bills** — Route cheap tasks to fast, inexpensive models and reserve frontier models for the steps that need them. CSS-like stylesheets make this a one-line change.
* **Improve agent security** — Run agents in cloud sandboxes with full network and filesystem isolation. Keep untrusted code off your laptop and out of your production environment.
* **Run agents 24/7 at scale** — Fabro's API server queues and executes runs continuously in cloud sandboxes. Close your laptop — workflows keep running across as many concurrent runs as your infrastructure allows.
* **Guarantee code quality** — Layer deterministic verifications — test suites, linters, type checkers, LLM-as-judge — into your workflow graph. Failures trigger fix loops automatically.
* **Inspect every run** — Query durable event streams, checkpoints, conclusions, and stage outputs to understand what happened and improve the workflow.
* **Specify in natural language** — Define requirements as natural-language specs and let Fabro generate — and regenerate — implementations that conform to them.

> [card] [Why Fabro?](https://docs.fabro.sh/getting-started/why-fabro.md)
>
> The problems Fabro solves for AI-assisted software teams.

> [card] [Quick Start](https://docs.fabro.sh/getting-started/quick-start.md)
>
> Install Fabro and run your first workflow in minutes.

> [card] [Workflows](https://docs.fabro.sh/core-concepts/workflows.md)
>
> Learn how workflow graphs orchestrate agents, commands, and human gates.

> [card] [Agents](https://docs.fabro.sh/core-concepts/agents.md)
>
> Understand how Fabro configures and runs LLM agents within workflows.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.