# Hi, I'm Pat

I'm a business information systems student and co-founder of a small, three-partner AI consulting firm. I read code and database schemas, sketch designs in UML, and direct AI coding agents. Most of these projects started as a fix for my own daily work with AI tools. I care most about AI governance and making agents safe enough to trust with real work.

## How I build with AI

I don't have a computer science degree, and I'm not a deeply technical developer. AI agents wrote most of this code, and I did not write or review every line myself. I direct the design and set the controls.

I combine several tools instead of one assistant: Claude Code, Codex, Gemini (through Antigravity), Grok (CLI and Grok Bot), local Qwen and Inkling 2 Mini models (Ollama, Hermes), and open source tools.

How I keep AI-written code honest:

- Cross-model review: one model family checks another's work
- Automated tests on the core controls and scoring logic
- Approval gates and exact-recipient review before outbound messages (agent-studio, dawg-os; the pat-code send gate is built but not wired in yet)
- Secrets that agents can use but never read (dawgkey)
- A hook that flags un-vetted extension installs (vet-skill-guard)
- Blind evaluation of agent behavior (ai-context-eval)

## Public repos

- [ciso-ladder-classroom](https://github.com/patjlong/ciso-ladder-classroom): a branching cybersecurity career simulation with a live classroom presenter map (MIT).
- [deal-floor-classroom](https://github.com/patjlong/deal-floor-classroom): a classroom game about mergers, acquisitions, and strategic alliances (MIT).

## Private repos

These are private for now. Access is available on request.

### Agent safety and infrastructure

- **pat-code**: my fork of T3 Code (MIT) with multi-agent delegation, Swarm orchestration, and an approval-gated outreach CRM in progress.
- **dawgkey** (Rust): a secrets broker. Agents use a key without reading it.
- **vet-skill-guard** (Rust): flags un-vetted extension installs for Claude Code and Antigravity.
- **agent-studio** (Rust): a desktop studio for supervised agents with role-scoped keys and exact-recipient review.
- **dawg-os** (Python): a personal agent kernel with approval cards, passkey sign-in, and a release gate.
- **dawg-inbox-case-study**: a personal AI inbox with a cheap-first model ladder and scoped approvals.

### Evaluation and local models

- **ai-context-eval**: a blind test of whether shared rules and context improve agent behavior across six models.
- **local-llm-qualification**: 20 test scenarios for local LLM agents, with honest recorded results.
- **local-model-tuning**: LoRA training and GGUF export for local models, with a thermal guard.

### Apps and tools

- **open-break-surf**: a surf forecast app with explainable spot scores and rip current safety caps.
- **notedawg**: a self-hosted lecture notes app with local AI transcription.
- **canvas-mcp**: syncs Canvas courses to markdown, plus a read-only MCP server for agents.
- **fantasy-football-agents**: agents that helped run my fantasy football teams for a season (anonymized).

### Coursework and consulting

- **sprintforge**: a class team prototype of a local talking avatar for practice interviews and oral exams.
- **ai-for-business-agents**: AI for Business coursework: agents, a prompt library and self-tests.
- **case-studies**: five anonymized AI consulting case studies plus a small RAG safety harness.

---

Every project repo listed above has a REFLECTION.md on what went wrong and what I learned.
