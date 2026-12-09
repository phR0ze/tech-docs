# Software Factory <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

A ***software factory*** is the machinery around a fleet of AI coding agents that turns a backlog into
working software. Work comes in from an issue tracker, agents plan, build, test and review in isolated
sandboxes, and pull requests come out. Humans set policy and step in only at key decisions. A single
coding agent is not a factory; the factory is the intake, sandboxes, loops and gates around the agents.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Light vs dark factories](#light-vs-dark-factories)
  - [Building blocks](#building-blocks)
  - [Evaluation criteria](#evaluation-criteria)
- [Commercial](#commercial)
  - [Factory products](#factory-products)
  - [Cloud agents](#cloud-agents)
  - [Platforms and infrastructure](#platforms-and-infrastructure)
- [Open Source](#open-source)
- [Field Reports](#field-reports)
- [Shortlist](#shortlist)

## Overview
The term dates back to 1968, but in the AI-agent sense it was popularized in 2025-2026 by Factory.ai,
Steve Yegge's Gas Town and OpenAI's Symphony. It's also called an ***agent factory***, since the unit of
work is an agent run rather than a developer session.

**Caveats**
* The space is young and noisy: most comparison articles are vendor blogs ranking their own product
* GitHub stars measure attention, not production use
* Skeptics argue most published "factories" are just parallel agents bolted onto an existing process

### Light vs dark factories
* ***Dark factory*** - humans set goals, agents plan, build, test and ship, and nobody reads the diff.
  Named after the manufacturing "lights-out factory"; level 5 on Dan Shapiro's five-level scale
* ***Light factory*** - humans still own the judgment calls upstream in specs and architecture

Most teams run light factories. Dark factories tend to accumulate ***comprehension debt***, and at least
one public lights-off experiment was shut down after three months because the codebase degraded.

### Building blocks
Teams building factories independently keep converging on the same primitives:
* **Intake/triggers** - issues, labels, Slack, webhooks or cron feed work into the factory
* **Sandboxes** - each agent runs in an isolated git worktree, container or microVM
* **Context** - specs, memory and repo knowledge carried across stages
* **Orchestration** - a coordinator dispatches work to parallel agents through gated stages
* **Governance** - approval gates, short-lived credentials, spend caps and audit trails
* **Evals** - measuring cost per PR, merge rate and quality to tune models and configuration

### Evaluation criteria
Useful dimensions when comparing options:
* Workflow orchestration and where humans approve
* Issue tracker and source control integration depth
* Execution infrastructure: local vs cloud, sandbox isolation, self-hosting
* Model and harness choice (any agent vs vendor-locked)
* Evals, metrics and cost visibility
* Security model: credentials, network policy, data control

## Commercial

### Factory products
Prebuilt factories you configure rather than build.

| Product            | Notes                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------- |
| Warp Factories     | Factory-as-code, any model/harness, evals and self-improvement; early access Aug 2026 |
| Factory.ai         | Specialized "Droids" coordinated across the SDLC; "Missions" split work across agents |
| Devin              | Cognition's autonomous engineer; a manager Devin delegates to parallel worker Devins  |
| 8090               | Governed "SDLC control plane" aimed at regulated enterprises                          |
| Augment Cosmos     | Coordinates agents across a team from spec to verification                            |
| GitLab Duo Agents  | Agents with full GitLab context (issues, MRs, pipelines) opening MRs under guardrails |
| Atlassian Rovo Dev | Plans, writes and reviews code with Jira and Bitbucket context                        |
| Blitzy             | Orchestrates thousands of agents over multi-hour runs from a repo and spec            |

### Cloud agents
Hosted agents that take an issue and return a PR; building blocks for assembling your own factory.
* OpenAI Codex cloud
* GitHub Copilot coding agent
* Cursor Cloud Agents
* Google Jules
* AWS Kiro
* Claude Managed Agents
* Linear coding sessions (runs Claude Code or Codex against an issue)

### Platforms and infrastructure
* **Cloudflare ADLC** - Cloudflare's ***Agent Development Lifecycle*** (Aug 2026) is a blueprint for
  replacing the traditional SDLC with an automated factory, built on its own primitives:
  `@cloudflare/ci` on Workflows, Sandboxes, the Project Think agents SDK, and short-lived task-bound
  credentials with policy enforced at the network and harness layers
* **Coder** - self-hosted dev environments for agents with spend controls and audit logs
* **Modal**, **DigitalOcean Managed Agents** - sandboxed runtimes for agent workloads at scale

## Open Source
The most notable open source factories, by GitHub stars (December 2026).

| Stars | Project        | License    | Notes                                                                     |
| ----- | -------------- | ---------- | ------------------------------------------------------------------------- |
| 143k  | gstack         | MIT        | Claude Code setup of 23 role tools (CEO, eng manager, QA, ...)            |
| 95k   | OpenHands      | MIT        | Self-hosted control center; label an issue and it opens a PR              |
| 60k   | Multica        | unclear    | Agents pick up issues like teammates and hand back for review             |
| 28k   | Symphony       | Apache-2.0 | OpenAI's open spec and Elixir reference; the tracker is the control plane |
| 19k   | Gas Town       | MIT        | Steve Yegge's "Mayor" dispatching 20-30 parallel agents                   |
| 11k   | Open SWE       | MIT        | LangChain's async agent triggered from Slack, Linear or GitHub            |
| 10k   | Superplane     | unclear    | Orchestrates backlog, CI, review and approvals around agents              |
| 6k    | gh-aw          | MIT        | GitHub Agentic Workflows: markdown compiled to locked-down Actions        |
| 2k    | Fabro          | MIT        | Rust "dark software factory" for expert engineers                         |
| 1k    | Attractor      | Apache-2.0 | StrongDM's spec for building your own factory agent; unmaintained         |
| < 1k  | Mastra Factory | Apache-2.0 | Factory server with an intake-to-done board; TypeScript                   |

Other notable projects include Gas City, Fusion, Optio, Cyrus, Vercel's eve template, DoorDash's
Agentic Orchestrator and Warp's `oz-for-oss` control plane.

## Field Reports
Published write-ups from companies running factories make useful reference designs:
* **Stripe Minions** - about 1,300 PRs a week with no human-written code; engineers still review
* **Uber** - AI tools on 70% of PRs, 34% cost cut from model routing and context work
* **Augment** - median time to merge from 11.2 to 3.1 hours across 17,200 PRs
* **Vercel AI SDK** and **Mastra** - factory authors 25-35% of merged PRs
* **Cloudflare Astro** - open issues cut from about 200 to 30
* **Warp (WarpBench)** - cost per PR cut from about $80 to $30 by switching the default model
* **StrongDM** - dark factory validated by scenarios against cloned third-party services

## Shortlist
Candidates for a deeper comparison:
* **Commercial** - Warp Factories, Factory.ai, Devin
* **Platform blueprint** - Cloudflare ADLC
* **Open source** - OpenHands, Symphony, Gas Town, gh-aw, Fabro, Mastra Factory

**References**
* [Awesome Software Factories](https://github.com/pranshuchittora/agent-qa-software-factories-20261031)
* [Software Factories, Light and Dark - Addy Osmani](https://addyosmani.com/blog/software-factories/)
* [The Five Levels - Dan Shapiro](https://danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)
* [Warp Factories - TechCrunch](https://techcrunch.com/2026/08/18/warps-new-system-is-an-out-of-the-box-software-factory-for-ai-development/)
* [Cloudflare ADLC - InfoQ](https://www.infoq.com/news/2026/09/cloudflare-adlc-agents/)
* [Cloudflare Agents Week recap](https://blog.cloudflare.com/agents-week-review-august-2026)
* [Best Software Factory Platforms - Mastra](https://mastra.ai/articles/best-software-factory)
* [Background Agents summit recap - Ona](https://ona.com/stories/background-agents-summit)
