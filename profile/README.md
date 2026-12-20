<p align="center">
  <a href="https://www.taskade.com"><img src="media/taskade-x-mono-cream-k5-1500x500.png" alt="Taskade Genesis" width="100%"></a>
</p>

# Taskade

**Taskade is an AI-native workspace for projects, AI agents and automations, where Taskade Genesis turns one prompt into a live app.**

## Build with your AI agent

**1. Paste one line into your agent.** It reads the setup file, adds the hosted Taskade MCP server and asks you to sign in.

```text
Set up Taskade for me. Read and follow https://www.taskade.com/SKILL.md
```

**2. Install the Taskade agent skills.** Your agent learns to build, check and fix Taskade Genesis apps, AI agents and automations.

```sh
npx skills add taskade/skills
```

**3. Add the hosted MCP server** to any MCP client and sign in with your Taskade account. No API key. It works on every Taskade plan, Free included.

```text
https://www.taskade.com/mcp
```

[Setup for each client →](https://www.taskade.com/docs/mcp) · [Agent setup file →](https://www.taskade.com/SKILL.md) · [Docs index for agents →](https://www.taskade.com/docs/llms.txt)

## Repositories

| Repository | What it is |
|---|---|
| [`mcp`](https://github.com/taskade/mcp) | The official Taskade MCP server and agent plugin, the local `@taskade/mcp-server` package for stdio clients, and an OpenAPI-to-MCP code generator |
| [`skills`](https://github.com/taskade/skills) | Official agent skills for Taskade: build, check and fix Taskade Genesis apps, AI agents and automations from your agent |
| [`cli`](https://github.com/taskade/cli) | Connects your AI client to the hosted MCP server with `npx @taskade/cli plug`, and says why a connection fails with `doctor` |
| [`docs`](https://github.com/taskade/docs) | Product guides and API docs. Fixes for typos and gaps are welcome. |
| [`integrations`](https://github.com/taskade/integrations) | Source of the Taskade apps for Zapier, n8n, Make and Dify, plus LangChain and Mastra toolkits, on the public Taskade API |
| [`n8n-nodes-taskade`](https://github.com/taskade/n8n-nodes-taskade) | The official Taskade node for n8n: tasks, projects, AI agent prompts and triggers on Taskade events |
| [`taskade-action`](https://github.com/taskade/taskade-action) | A GitHub Action that creates, notes and completes Taskade tasks from any workflow |
| [`app-kit-template`](https://github.com/taskade/app-kit-template) | A template for your own App Kit: projects, AI agents, automations and app UI as JSON files that you import into a workspace |
| [`tasks.md`](https://github.com/taskade/tasks.md) | TASKS.md, an open Markdown format for the build ledger that a coding agent keeps |
| [`awesome-vibe-coding`](https://github.com/taskade/awesome-vibe-coding) | A curated list of tools and resources to build software from plain-language prompts |
| [`taskade`](https://github.com/taskade/taskade) | The product overview: public docs, comparisons and clone-ready App Kits. Not the product source. |

More: two parsers for date-time strings and URIs, [`temporal-parser`](https://github.com/taskade/temporal-parser) and [`uri-parser`](https://github.com/taskade/uri-parser).

## Links

[taskade.com](https://www.taskade.com) · [Developer docs](https://www.taskade.com/docs) · [MCP docs](https://www.taskade.com/docs/mcp) · [REST API](https://www.taskade.com/docs/rest) · [Taskade App Factory](https://www.taskade.com/apps) · [Changelog](https://www.taskade.com/changelog) · [Pricing](https://www.taskade.com/pricing) · [llms.txt](https://www.taskade.com/llms.txt)

Documentation: [docs.taskade.com](https://docs.taskade.com) (open source at [taskade/docs](https://github.com/taskade/docs))

## See Taskade Genesis at work

Apps that remember. Agents that reason. Workflows that keep running.

Taskade EVE builds the app from your prompt. Projects hold the data, agents do the thinking, and automations run the work across 100+ integrations. Taskade hosts it all, so there is no backend to run and no deploy step.

<p align="center">
  <a href="https://www.taskade.com/create"><img src="https://www.taskade.com/static_images/newsletter-gifs/2025-12-01-one-prompt-one-live-app.gif" alt="Taskade EVE builds an event registration app from one prompt: a sign-up form with an AI assistant, a table of attendees and an automation flow, then a grid of other apps built with Taskade Genesis" width="640"></a>
</p>

**[Build an app from a prompt →](https://www.taskade.com/create)** · **[Clone a ready-made app in the Taskade App Factory →](https://www.taskade.com/apps)**

## AI models and your own keys

TSK-Auto picks a model for each request from frontier models of top AI labs. You can also bring your own key (BYOK): OpenAI, Anthropic and Google on Pro and up, and more providers, such as OpenRouter, Groq, Mistral and DeepSeek, on Business and up. Your key runs your AI agents, Taskade EVE app builds and automation AI steps, and the provider bills the model use. [Add a key](https://www.taskade.com/learn/account/byok) · [Model directory](https://www.taskade.com/models)

## Contribute

- **Contribute:** issues and pull requests are welcome. Start with the [contributing guide](https://github.com/taskade/taskade/blob/main/CONTRIBUTING.md).
- **Security:** report a problem privately, never in a public issue. Read the [security policy](https://github.com/taskade/.github/blob/main/SECURITY.md).
- **Careers:** see the [open roles](https://www.taskade.com/jobs).
