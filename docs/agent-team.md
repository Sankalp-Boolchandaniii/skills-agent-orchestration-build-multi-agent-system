# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that builds Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; breaks the work into phases, assigns non-overlapping file scopes, delegates tasks, and verifies the integrated dashboard. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard code and required runnable-app support, follows repository patterns, and validates behavior and errors. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Designs the dashboard UI/UX, accessibility, visual hierarchy, responsive behavior, project cards, status badges, and other Project Pulse presentation details. | `.github/agents/designer.agent.md` |
