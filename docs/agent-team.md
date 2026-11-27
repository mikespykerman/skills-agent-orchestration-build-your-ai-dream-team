# Agent team

Mona's Project Pulse dashboard will be built through GitHub Copilot CLI in a Codespace using a coordinated custom-agent team.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into ordered phases, assigns file scopes, delegates work, and verifies the integrated dashboard. | [`.github/agents/orchestrator.agent.md`](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with clear file ownership. | [`.github/agents/planner.agent.md`](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the static app files and launch configuration, keeps the code structure clear and testable, and validates the result. | [`.github/agents/coder.agent.md`](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, information hierarchy, responsive layout, visual styling, project cards, and status treatments. | [`.github/agents/designer.agent.md`](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/designer.agent.md) |

The Orchestrator is the only agent that coordinates work between the specialists. The Planner will establish the implementation phases first, after which the Designer and Coder may work in separate file scopes in parallel or sequentially when their changes depend on each other.
