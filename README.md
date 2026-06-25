# UX Research Operating System

An end-to-end research operating system for running product research with AI-assisted workflows.

**Live app:** https://research-two-nu.vercel.app  
**Latest deployment:** https://research-glp0fpj3x-jyothivenkats-projects.vercel.app

The source code is private. This public page documents what the system is and where to try it.

## What It Does

- Competitive analysis with public source capture and evidence-gap tracking.
- Research brief generation from a hypothesis, decision, target users, and known risks.
- Qualitative or quantitative questionnaire generation.
- Synthetic persona and prototype-flow agent testing.
- Transcript synthesis for themes, evidence, risks, and opportunities.
- Reporting and Jira or Linear-ready issue handoff lines.

## Architecture

```mermaid
flowchart LR
  User["Researcher"] --> App["Vercel app"]
  App --> UI["Browser UI<br/>six research modules"]
  UI --> State["Local project state<br/>browser storage + JSON export"]
  UI --> API["Competitive research API<br/>server-side route"]
  API --> Search["Public web search RSS<br/>no API key"]
  API --> Filters["Product matching<br/>source filters"]
  Filters --> Evidence["Normalized evidence rows"]
  State --> Engine["Local workflow engine"]
  Evidence --> Engine
  Engine --> Outputs["Matrices, briefs, instruments,<br/>synthesis, reports, CSV handoffs"]
```

## Design Principles

- Evidence first: outputs should show what is supported and what still needs verification.
- No exposed API keys: public source capture runs server-side without client-side secrets.
- Local by default: project state can be saved in the browser or exported as JSON.
- Modular release path: the full operating system is visible, while each module can be hardened independently.

## Current Status

The live app exposes all six modules. Competitive analysis has live public source capture. The other modules are local first-pass generators intended to support staged iteration.
