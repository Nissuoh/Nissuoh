<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-light.svg" alt="Nissuoh, founder of SAMI and creator of Skipper, Frankfurt, Germany. A row of ten council seats: nine vote yes, one vetoes. One veto sends the work back." width="100%">
</picture>

</div>

I'm building two things: [**Skipper**](https://github.com/skipper-organisation), an open-source team app for Claude Code, and [SAMI](https://sami-agent.com), a desktop IDE where a council of AI models votes on every stage before code ships.
AI models can write code. The hard part is trusting it: in SAMI a council votes, in Skipper a person gives the final approval.
I'm also studying AI Engineering at Masterschool.

## Now building

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skipper-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/skipper-mark-light.svg">
  <img src="assets/skipper-mark-light.svg" alt="Skipper logo: an S-shaped route with a blue start dot and a goal dot" width="96" height="96">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skipper-name-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/skipper-name-light.svg">
  <img src="assets/skipper-name-light.svg" alt="Skipper, team app for Claude Code" width="100%">
</picture>

**An open-source team app for Claude Code.** It runs a team of real Claude Code sessions as visible roles on one shared board.

- **Roles you can see.** Every role is a real Claude Code session in its own terminal.
- **One shared board.** Tasks, pages and approvals in one place.
- **Limits and a final say.** Resource limits per machine and account. A person gives the final approval.
- **Native and open.** Rust with egui, for Windows, MIT license. Skipper makes no model calls itself.

**Status:** in development. Skipper lives in its own organization, [skipper-organisation](https://github.com/skipper-organisation). The documentation is open in [skipper-organisation/skipper](https://github.com/skipper-organisation/skipper); the source follows with the first release.

[![GitHub: skipper-organisation](https://img.shields.io/badge/GitHub-skipper--organisation-0B6B60?style=flat-square&logo=github&logoColor=white&labelColor=17404F)](https://github.com/skipper-organisation)
[![Discord: join](https://img.shields.io/badge/Discord-join-0B6B60?style=flat-square&logo=discord&logoColor=white&labelColor=17404F)](https://discord.gg/9kggrpKCvQ)
[![X: @Skipper_OS](https://img.shields.io/badge/X-@Skipper__OS-0B6B60?style=flat-square&logo=x&logoColor=white&labelColor=17404F)](https://x.com/Skipper_OS)

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sami-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/sami-logo-light.png">
  <img src="assets/sami-logo-light.png" alt="SAMI logo: a brain, the left half organic and the right half a circuit board" width="96" height="96">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sami-name-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/sami-name-light.svg">
  <img src="assets/sami-name-light.svg" alt="SAMI, AI council desktop IDE" width="100%">
</picture>

**A desktop IDE where a council of AI models reviews and votes on every stage before code ships.**

- **Adversarial Consensus.** Up to 10 models from different providers vote at every stage. A single veto sends the work back, and dissent is recorded, not hidden.
- **Five stages, all replayable.** Every stage, vote and artifact is stored and can be replayed.
- **Verification gate.** Type checks, linting and tests across six ecosystems, with autonomy levels L1 to L3 and guards against destructive commands.
- **Built end to end.** 470,000+ lines of original code, including 10,000+ automated tests.

**Status:** in development.

[![SAMI: sami-agent.com](https://img.shields.io/badge/SAMI-sami--agent.com-0B6B60?style=flat-square&labelColor=17404F)](https://sami-agent.com)
[![X: @SAMI_Agent_](https://img.shields.io/badge/X-@SAMI__Agent__-0B6B60?style=flat-square&logo=x&logoColor=white&labelColor=17404F)](https://x.com/SAMI_Agent_)

</td>
</tr>
</table>

**How SAMI works:** five stages, each ending in a council vote.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stages-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stages-light.svg">
  <img src="assets/stages-light.svg" alt="Five stages in a row: Understand and Contract, Plan, Build, Harden, Acceptance. Each stage ends in a yes or no vote by up to ten models. In the Build stage one model vetoes, and the work loops back into the stage." width="100%">
</picture>

</div>

## Toolbox

**AI**<br>
![Multi-model orchestration](https://img.shields.io/badge/Multi--model_orchestration-0B6B60?style=flat-square&labelColor=17404F)
![Agentic workflows](https://img.shields.io/badge/Agentic_workflows-0B6B60?style=flat-square&labelColor=17404F)
![LLM pipelines](https://img.shields.io/badge/LLM_pipelines-0B6B60?style=flat-square&labelColor=17404F)
![LangChain](https://img.shields.io/badge/LangChain-0B6B60?style=flat-square&logo=langchain&logoColor=white&labelColor=17404F)
![LangGraph](https://img.shields.io/badge/LangGraph-0B6B60?style=flat-square&logo=langgraph&logoColor=white&labelColor=17404F)
![Hybrid retrieval](https://img.shields.io/badge/Hybrid_retrieval-0B6B60?style=flat-square&labelColor=17404F)

**Software**<br>
![Python](https://img.shields.io/badge/Python-0B6B60?style=flat-square&logo=python&logoColor=white&labelColor=17404F)
![FastAPI](https://img.shields.io/badge/FastAPI-0B6B60?style=flat-square&logo=fastapi&logoColor=white&labelColor=17404F)
![Flask](https://img.shields.io/badge/Flask-0B6B60?style=flat-square&logo=flask&logoColor=white&labelColor=17404F)
![SQL](https://img.shields.io/badge/SQL-0B6B60?style=flat-square&labelColor=17404F)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-0B6B60?style=flat-square&logo=sqlalchemy&logoColor=white&labelColor=17404F)
![TypeScript](https://img.shields.io/badge/TypeScript-0B6B60?style=flat-square&logo=typescript&logoColor=white&labelColor=17404F)
![Next.js](https://img.shields.io/badge/Next.js-0B6B60?style=flat-square&logo=nextdotjs&logoColor=white&labelColor=17404F)
![Electron](https://img.shields.io/badge/Electron-0B6B60?style=flat-square&logo=electron&logoColor=white&labelColor=17404F)
![Rust](https://img.shields.io/badge/Rust-0B6B60?style=flat-square&logo=rust&logoColor=white&labelColor=17404F)
![egui](https://img.shields.io/badge/egui-0B6B60?style=flat-square&labelColor=17404F)

**Infrastructure**<br>
![Low-latency systems](https://img.shields.io/badge/Low--latency_systems-0B6B60?style=flat-square&labelColor=17404F)
![HPC](https://img.shields.io/badge/HPC-0B6B60?style=flat-square&labelColor=17404F)
![Windows Server](https://img.shields.io/badge/Windows_Server-0B6B60?style=flat-square&labelColor=17404F)
![Active Directory](https://img.shields.io/badge/Active_Directory-0B6B60?style=flat-square&labelColor=17404F)
![Docker](https://img.shields.io/badge/Docker-0B6B60?style=flat-square&logo=docker&logoColor=white&labelColor=17404F)
![nginx](https://img.shields.io/badge/nginx-0B6B60?style=flat-square&logo=nginx&logoColor=white&labelColor=17404F)
![Self-healing ops](https://img.shields.io/badge/Self--healing_ops-0B6B60?style=flat-square&labelColor=17404F)

**Web3**<br>
![Solana smart contracts](https://img.shields.io/badge/Solana_smart_contracts-0B6B60?style=flat-square&logo=solana&logoColor=white&labelColor=17404F)

## Before

On site in Frankfurt: IT rollouts, high-performance hardware and server infrastructure for enterprise and finance clients.

## Let's talk

Open to exceptional engineers for a CTO-track role, and to investors who want to walk through the architecture.

<a href="https://www.linkedin.com/in/nissuoh/"><img alt="LinkedIn: nissuoh" src="https://img.shields.io/badge/LinkedIn-nissuoh-0B6B60?style=flat-square&labelColor=17404F" height="28"></a>
<a href="https://sami-agent.com"><img alt="SAMI: sami-agent.com" src="https://img.shields.io/badge/SAMI-sami--agent.com-0B6B60?style=flat-square&labelColor=17404F" height="28"></a>

<br>

<div align="center">
<sub>Frankfurt, Germany. The hero, the card headers and the diagram are hand-written SVG files in this repository.</sub>
</div>
