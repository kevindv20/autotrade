# AutoTrade

An agentically developed, simulated Dutch used-car dealership management platform.

AutoTrade simulates the operations of a used-car dealership, covering vehicle acquisition, inventory management, workshop operations, cleaning, sales, finance, customer relationships and a public vehicle marketplace.

**Tech stack:** .NET 10 · C# · React · TypeScript · PostgreSQL

## Project Management

GitHub Projects is the central source of truth for tasks, assignments, priorities and development progress.

- [Backlog](https://github.com/users/kevindv20/projects/2/views/1)
- [Development Board](https://github.com/users/kevindv20/projects/2/views/2)
- [My Items](https://github.com/users/kevindv20/projects/2/views/5)

Every development task must be tracked through a GitHub Issue and linked to the relevant Pull Request.

## Development Rules

- Never commit or push directly to `main`.
- Always create a feature or bugfix branch and submit a Pull Request to `main`.
- Include the GitHub Issue number in every branch name, e.g. `feature/12-vehicle-inventory` or `fix/15-validation`.
- Every task must have a GitHub Issue. Check for duplicates before creating one.
- Issues must contain a clear description and acceptance criteria.
- Keep the GitHub Project board updated: Backlog → Todo → In Progress → In Review → Done.
- Reference the related Issue in every PR using `Closes #12`.
- Test changes before requesting review.
- Never merge without human approval.
- Follow the documented architecture, requirements and coding standards.
- AI agents must follow `CLAUDE.md` and `AGENTS.md`.
- AI agents must never merge PRs or push directly to `main`.
- Keep all source code and documentation in English.
- Never commit secrets, credentials or sensitive data.

## Documentation

The `/docs` directory contains the project's detailed documentation.

| Document                                                   | Description                                           |
| ---------------------------------------------------------- | ----------------------------------------------------- |
| [Project Plan](docs/PROJECT_PLAN.md)                       | Scope, goals, roadmap and development approach        |
| [Team Workflow Decisions](docs/TEAM_WORKFLOW_DECISIONS.md) | Open decisions requiring agreement between developers |
| [Arc42](docs/arc42/)                                       | Project documentation including requirements          |
| [Code Quality](docs/CODE_QUALITY.md)                       | Coding standards, testing and review requirements     |
| [Architecture](docs/architecture/README.md)                | System architecture and architectural decisions       |

## AI-Assisted Development

AutoTrade is developed using an agentic engineering workflow.

AI agents assist with planning, architecture, implementation, testing and code review. GitHub is used for task tracking, collaboration and version control.

All important decisions, requirements and development standards must be documented in the repository Arc42 so that both developers and AI agents work from the same source of truth.

See `CLAUDE.md`, `AGENTS.md` and the documentation directory for further instructions.

## Project Status

Currently in the initial setup and foundation phase.