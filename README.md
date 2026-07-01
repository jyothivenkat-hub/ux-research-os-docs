# UX Research Operating System

End to end research OS with AI agents: perform competitive analysis, generate briefs and questionnaires, convert transcripts to research reports, and track Jira or Linear-ready issues from one connected workflow.

**Live app and product overview:** https://research-two-nu.vercel.app  
**Production deploy:** verified July 1, 2026

The source code is private. This public page documents what the system is and where to try it, while the Vercel app now includes a landing page that explains the product before the live demo workspace.

## What It Does

- Public product landing page with the Vercel link, product explanation, and live demo entry point.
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
