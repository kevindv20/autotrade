# AutoTrade — Agentic Dealership Simulator

> **Buy smart. Fix fast. Sell profitably.**

A four-week, two-person agentic software engineering project.

AutoTrade is a simulated Dutch used-car dealership management system covering the complete vehicle lifecycle: acquisition, inventory, inspections, repairs, cleaning, sales, finance and after-sales.

The project has two objectives:

1. Build a realistic, working dealership management application.
2. Experiment with a professional agentic software development workflow using specialised AI agents, structured context, skills, handoffs and human-reviewed pull requests.

---

## 1. Project Overview

### Product Scope

| Module      | Functionality                                                                     |
| ----------- | --------------------------------------------------------------------------------- |
| Acquisition | Vehicle purchasing, auctions, valuations, negotiations and trade-ins.             |
| Inventory   | Vehicle specifications, mileage, status, lifecycle, pricing and stock management. |
| Workshop    | Inspections, defects, repair orders, parts, labour and maintenance history.       |
| Cleaning    | Cleaning queue, assignments, job status and completion tracking.                  |
| Sales & CRM | Customers, leads, enquiries, test drives, reservations and sales contracts.       |
| Finance     | Transactions, expenses, revenue, cash flow and profitability.                     |
| Marketplace | Public vehicle listings, customer enquiries and competing dealerships.            |
| Simulation  | Market demand, competitor prices, depreciation and customer behaviour.            |
| Dashboards  | Role-specific dashboards for administration and employees.                        |

### User Roles

- **Admin / Owner:** Full access, purchasing decisions, financial overview and business performance.
- **Sales Employee:** Leads, customers, test drives, reservations and sales.
- **Mechanic:** Workshop queue, inspections, repairs and parts.
- **Car Cleaner:** Cleaning queue, assigned vehicles and job completion.
- **Customer:** Browse listings, enquire, book test drives and request maintenance.

### Vehicle Lifecycle

1. Acquired — Vehicle purchased or received as a trade-in.
2. Inspection — Vehicle condition assessed and defects registered.
3. Workshop — Repairs completed and costs recorded.
4. Cleaning — Vehicle assigned to a cleaner and prepared.
5. Ready for Sale — Asking price set and listing published.
6. Reserved / Test Drive — Customer interest managed.
7. Sold — Transaction completed and profit calculated.
8. After-Sales — Maintenance requests and customer history managed.

Lifecycle transitions must be enforced by backend business rules.

---

## 2. Technology Stack

Use a modular monolith architecture with one backend API, one frontend application and one PostgreSQL database.

| Component         | Technology               | Purpose                                             |
| ----------------- | ------------------------ | --------------------------------------------------- |
| Backend           | C# / .NET 10 Web API     | Business logic, API, validation and authentication. |
| Frontend          | React + TypeScript       | Dashboards, forms and customer marketplace.         |
| Database          | PostgreSQL               | Relational data, transactions and reporting.        |
| ORM               | Entity Framework Core    | Database access and migrations.                     |
| Styling           | Tailwind CSS + shadcn/ui | Consistent, reusable UI components.                 |
| Frontend tooling  | Vite                     | Development and build tooling.                      |
| API documentation | Swagger / OpenAPI        | API contracts and documentation.                    |
| Backend testing   | xUnit                    | Unit and integration testing.                       |
| Frontend testing  | Vitest + Playwright      | Component and end-to-end testing.                   |
| Infrastructure    | Docker Compose           | Reproducible development environment.               |
| Version control   | Git + GitHub             | Collaboration, branches and PRs.                    |
| CI/CD             | GitHub Actions           | Automated builds and tests.                         |
| IDE               | VS Code                  | Main development environment.                       |
| AI coding         | Claude Code              | Agentic implementation and code review.             |
| AI planning       | Claude Desktop           | Architecture discussions and planning.              |

### Database Strategy

Use PostgreSQL rather than JSON files.

The application has many related entities: vehicles, customers, purchases, repairs, invoices and sales. PostgreSQL provides relational integrity, transactions and reporting.

Use JSONB for flexible data such as:

- Vehicle specification snapshots.
- Auction simulation results.
- Competitor pricing snapshots.
- Simulation configuration.

### Architecture Principles

- Modular monolith, not microservices.
- Separation of domain, application, infrastructure and API layers.
- Business rules belong in the domain/application layers, not controllers.
- Use dependency injection.
- Use DTOs for API communication.
- Use database migrations.
- Keep frontend modules organised by business feature.
- Validate important business rules on the backend.
- Write tests for critical business logic.

---

## 3. Claude Subscription and Model Strategy

### Recommended Subscription

Start with **Claude Pro for each developer**.

Two separate subscriptions allow both developers to use Claude Code independently.

Upgrade to Max only if usage limits regularly interrupt development.

Official pricing: https://claude.com/pricing

### Model Allocation

Use Sonnet as the default model to optimise cost and token consumption.

| Model  | Usage                                                                                       |
| ------ | ------------------------------------------------------------------------------------------- |
| Sonnet | Default for feature implementation, frontend, backend, tests, refactoring and debugging.    |
| Opus   | Complex architecture decisions, difficult bugs, security reviews and cross-module problems. |
| Haiku  | Lightweight classification, documentation summaries and simple subtasks.                    |

Use the currently available model versions in the Claude model selector rather than hardcoding version-dependent assumptions into the workflow.

### Model Selection Rules

1. Start tasks with Sonnet.
2. Ask Sonnet to investigate before implementing if requirements are unclear.
3. Escalate to Opus when a problem requires complex reasoning or repeated attempts fail.
4. Return to Sonnet for implementation once the problem is understood.
5. Use Haiku for simple, independent supporting tasks.

Target approximately 85–90% Sonnet usage.

Avoid running multiple expensive agents on tasks that one agent can complete.

### Claude Desktop + VS Code

Use both tools with separate responsibilities.

**Claude Desktop — Planning and Coordination**

- Discuss architecture and requirements.
- Create feature specifications.
- Analyse project structure.
- Coordinate larger tasks.
- Use MCP integrations for external context.

**VS Code + Claude Code — Implementation**

- Work directly in the repository.
- Implement frontend and backend features.
- Run terminal commands and tests.
- Review code diffs.
- Fix bugs and refactor.
- Work with Git branches.

**GitHub — Source of Truth**

- Store issues and requirements.
- Track development progress.
- Manage PRs and reviews.
- Preserve decisions and implementation history.

Both Claude Desktop and Claude Code can work against the same local repository, but their conversation contexts are separate. Use committed documentation, GitHub Issues and PRs as the shared source of truth.

Avoid having multiple agents modify the same files simultaneously.

### MCP Integrations

Use MCP where it provides useful capabilities:

- GitHub MCP — Repository, issues and PR information.
- PostgreSQL MCP — Inspect development database schemas and data.
- Playwright MCP — Interact with and inspect the running application.
- Filesystem access — Repository files through Claude Code.

Apply least-privilege access. Use development credentials and require approval for destructive operations.

MCP provides tool integrations; it is not itself an agent orchestration framework.

---

## 4. Agentic Development Workflow

The project should use specialised AI agents with clearly defined responsibilities and handoffs.

### Agent Roles

| Agent              | Responsibilities                                                  |
| ------------------ | ----------------------------------------------------------------- |
| Product Agent      | Understands requirements, business value and acceptance criteria. |
| Planning Agent     | Breaks features into tasks and identifies dependencies.           |
| Architecture Agent | Checks module boundaries, architecture and technical decisions.   |
| Backend Agent      | Implements C#, APIs, domain logic and persistence.                |
| Frontend Agent     | Implements React components, dashboards and API integration.      |
| QA Agent           | Creates test scenarios and validates acceptance criteria.         |
| Review Agent       | Reviews code quality, correctness, security and maintainability.  |

The primary Claude Code session acts as the orchestrator and coordinates specialised subagents.

Agents are specialised roles, not necessarily separate autonomous processes running continuously.

### Feature Handoff Workflow

1. Backlog item selected.
2. Product Agent clarifies requirements and business value.
3. Planning Agent creates implementation tasks and acceptance criteria.
4. Architecture Agent checks dependencies and existing architecture.
5. Human approves the proposed implementation plan.
6. Backend and Frontend Agents implement their respective tasks.
7. QA Agent validates the feature and runs relevant tests.
8. Review Agent independently reviews the implementation.
9. Developer addresses review feedback.
10. Human approves the PR.
11. Feature is merged into `main`.

### Example: Vehicle Purchase

For a feature called "Create Vehicle Purchase":

1. Product Agent defines the business requirements.
2. Planning Agent creates acceptance criteria and subtasks.
3. Architecture Agent checks vehicle and finance models.
4. Backend Agent implements the purchase endpoint.
5. Frontend Agent implements the purchase form.
6. QA Agent tests the complete purchase workflow.
7. Review Agent checks the PR.
8. Developer approves and merges the PR.

### Agent Skills

Create reusable skills for domain knowledge and implementation standards.

| Skill                    | Purpose                                               |
| ------------------------ | ----------------------------------------------------- |
| `dotnet-backend`         | .NET conventions, API patterns and error handling.    |
| `react-frontend`         | React components, hooks and frontend conventions.     |
| `domain-dealership`      | Vehicle lifecycle, sales, repairs and business rules. |
| `dutch-automotive-rules` | Dutch automotive and consumer requirements.           |
| `database-design`        | PostgreSQL, EF Core and migrations.                   |
| `testing`                | Unit, integration and E2E testing.                    |
| `code-review`            | PR review standards and quality checklist.            |
| `arc42-documentation`    | Architecture documentation and ADRs.                  |
| `github-workflow`        | Branching, commits and PR conventions.                |

**Distinction:**

- Agents define who performs a specialised task.
- Skills define reusable knowledge and instructions.
- MCP provides access to external tools and systems.
- CLAUDE.md provides project-wide instructions.

---

## 5. Repository Structure

The repository is the source of truth. AI agents must understand the project through its files rather than relying on previous conversation history.

Recommended structure:

```text
autotrade/
│
├── CLAUDE.md
├── AGENTS.md
├── README.md
├── PROJECT_PLAN.md
├── docker-compose.yml
├── .env.example
├── .gitignore
│
├── .claude/
│   ├── settings.json
│   ├── agents/
│   │   ├── product-agent.md
│   │   ├── planning-agent.md
│   │   ├── architecture-agent.md
│   │   ├── backend-agent.md
│   │   ├── frontend-agent.md
│   │   ├── qa-agent.md
│   │   └── review-agent.md
│   │
│   ├── skills/
│   │   ├── dotnet-backend/SKILL.md
│   │   ├── react-frontend/SKILL.md
│   │   ├── domain-dealership/SKILL.md
│   │   ├── dutch-automotive-rules/SKILL.md
│   │   ├── database-design/SKILL.md
│   │   ├── testing/SKILL.md
│   │   ├── code-review/SKILL.md
│   │   ├── arc42-documentation/SKILL.md
│   │   └── github-workflow/SKILL.md
│   │
│   └── rules/
│       ├── backend.md
│       ├── frontend.md
│       └── testing.md
│
├── docs/
│   ├── requirements/
│   │   ├── product-scope.md
│   │   ├── user-roles.md
│   │   └── business-rules.md
│   │
│   ├── arc42/
│   │   ├── 01-introduction.md
│   │   ├── 02-constraints.md
│   │   ├── 03-context-and-scope.md
│   │   ├── 04-solution-strategy.md
│   │   ├── 05-building-block-view.md
│   │   ├── 06-runtime-view.md
│   │   ├── 07-deployment-view.md
│   │   ├── 08-cross-cutting-concepts.md
│   │   ├── 09-architecture-decisions.md
│   │   ├── 10-quality-requirements.md
│   │   ├── 11-risks-and-technical-debt.md
│   │   └── 12-glossary.md
│   │
│   ├── adr/
│   │   ├── 001-modular-monolith.md
│   │   ├── 002-postgresql.md
│   │   └── 003-agentic-workflow.md
│   │
│   └── workflows/
│       ├── feature-workflow.md
│       └── agent-handoffs.md
│
├── src/
│   ├── backend/
│   │   ├── AutoTrade.Api/
│   │   ├── AutoTrade.Application/
│   │   ├── AutoTrade.Domain/
│   │   └── AutoTrade.Infrastructure/
│   │
│   └── frontend/
│       └── src/
│           ├── components/
│           ├── features/
│           │   ├── inventory/
│           │   ├── acquisition/
│           │   ├── workshop/
│           │   ├── cleaning/
│           │   ├── sales/
│           │   ├── finance/
│           │   └── marketplace/
│           ├── layouts/
│           ├── hooks/
│           ├── services/
│           └── types/
│
├── tests/
│   ├── AutoTrade.UnitTests/
│   ├── AutoTrade.IntegrationTests/
│   └── AutoTrade.E2ETests/
│
└── infra/
    ├── docker/
    └── database/
        └── seed/
```

### CLAUDE.md

Keep CLAUDE.md relatively short. It should be the main entry point for Claude Code.

It must explain:

- What AutoTrade is.
- Technology stack.
- Repository structure.
- Architecture principles.
- Available agents and skills.
- How to run the application and tests.
- Git workflow and PR requirements.
- Actions requiring human approval.

Example:

```markdown
# AutoTrade - Agent Instructions

You are working on AutoTrade, a Dutch dealership
management and simulation application.

## Before Starting
- Read README.md and relevant project documentation.
- Check relevant arc42 documentation.
- Inspect existing code before changing it.
- Identify the relevant agent and skills.

## Architecture
- Backend: .NET 10 modular monolith.
- Frontend: React + TypeScript.
- Database: PostgreSQL + EF Core.
- Follow existing module boundaries.
- Never put business rules in controllers.
- Never bypass domain validation.

## Workflow
- Work on the assigned GitHub issue.
- Create a feature branch.
- Follow acceptance criteria.
- Add or update tests.
- Run relevant tests before finishing.
- Never merge your own PR without human approval.

## Documentation
- Update relevant documentation.
- Record significant architectural decisions.
- Never invent business or legal rules.
```

### Architecture Documentation: arc42

Use https://arc42.org/ as the architecture documentation framework.

Create an initial version during Week 1 and update it when important architecture decisions change.

Focus on:

- Context and scope.
- Solution strategy.
- Building block view.
- Runtime view.
- Deployment view.
- Cross-cutting concepts.
- Architecture decisions.
- Quality requirements.

Use ADRs (Architecture Decision Records) to document significant decisions, such as choosing PostgreSQL, modular monolith architecture and the agentic workflow.

Avoid spending excessive time documenting hypothetical architecture.

---

## 6. GitHub Workflow and Backlog

Use GitHub Projects for project management.

### Backlog Hierarchy

| Level      | Example                                             |
| ---------- | --------------------------------------------------- |
| Epic       | Vehicle Acquisition                                 |
| Feature    | Purchase a Vehicle                                  |
| User Story | As an admin, I want to register a vehicle purchase. |
| Task       | Implement purchase API endpoint.                    |
| Subtask    | Add purchase validation and unit tests.             |

Every user story should include:

- Description.
- Business value.
- Acceptance criteria.
- Dependencies.
- Estimated effort.
- Assigned developer.
- Relevant agent.

### Board Columns

1. Backlog — Not prioritised.
2. Ready — Requirements and acceptance criteria are clear.
3. In Progress — Being implemented.
4. AI Review — Automated agent review.
5. Human Review — PR awaiting approval.
6. Done — Merged and verified.

### Branching Strategy

Use a simple feature-branch workflow:

```text
main
 ├── feature/vehicle-acquisition
 ├── feature/workshop-management
 ├── feature/cleaning-dashboard
 ├── feature/customer-booking
 └── fix/vehicle-validation
```

Rules:

- `main` must always build and pass tests.
- Every feature gets its own branch.
- One issue per feature branch where practical.
- Use small, focused commits.
- Open a PR for every feature.
- Require at least one human approval.
- Run CI tests automatically.
- Delete branches after merging.

Use conventional commits:

```text
feat(inventory): add vehicle registration
feat(workshop): create repair orders
fix(sales): prevent duplicate reservations
test(finance): add profit calculation tests
docs(architecture): update runtime view
```

### Definition of Done

A feature is complete only when:

- Acceptance criteria are satisfied.
- Frontend and backend work together.
- Relevant tests pass.
- Validation and security have been checked.
- Documentation is updated where necessary.
- Code review is approved.
- PR is merged into `main`.

---

## 7. Dutch Automotive Business Rules

AutoTrade should behave like a Dutch dealership rather than a generic American car dealer.

Implement a simplified but realistic set of Dutch business rules.

| Subject     | Simulation                                                           |
| ----------- | -------------------------------------------------------------------- |
| RDW         | Dutch registration data, kenteken and vehicle identification.        |
| APK         | Inspection expiry dates and warnings.                                |
| Mileage     | Mileage history and NAP/RDW-style validation indicators.             |
| BPM         | BPM-related acquisition information where relevant.                  |
| VAT         | Normal VAT versus margin scheme for eligible used vehicles.          |
| Warranty    | Statutory consumer conformity and warranty handling.                 |
| AVG         | Customer data protection, access restrictions and data minimisation. |
| Maintenance | Maintenance schedules, customer bookings and service history.        |
| Trade-in    | Vehicle valuation and trade-in transaction records.                  |

Use synthetic vehicle registrations and customer data.

Do not depend on real RDW integrations for the four-week MVP.

For legal and tax behaviour:

- Distinguish simplified simulation from verified legal requirements.
- Document assumptions in `business-rules.md`.
- Verify VAT margin eligibility and consumer warranty rules.
- Do not invent legal requirements.

Reference sources:

- https://www.rdw.nl/
- https://www.belastingdienst.nl/
- https://www.autoriteitpersoonsgegevens.nl/
- https://www.acm.nl/

---

## 8. Four-Week Implementation Roadmap

The project should be complex enough to provide four weeks of meaningful development work, but the MVP must remain achievable.

### Week 1 — Foundation and Architecture

**Goal: A running application.**

| Workstream       | Tasks                                                               |
| ---------------- | ------------------------------------------------------------------- |
| Setup            | GitHub repository, branches, project board and Docker Compose.      |
| Architecture     | Domain entities, module boundaries and initial arc42 documentation. |
| Backend          | .NET solution, PostgreSQL, EF Core and migrations.                  |
| Frontend         | React application, routing, layouts and component library.          |
| Agentic workflow | CLAUDE.md, agents, skills and MCP connections.                      |
| Domain           | Vehicle lifecycle, user roles and Dutch business rules.             |

**Deliverable:** Both developers can start the complete application locally. A user can log in, view the dashboard and see seeded vehicle data.

### Week 2 — Core Dealership Functionality

**Goal: Manage vehicles.**

| Workstream  | Tasks                                             |
| ----------- | ------------------------------------------------- |
| Acquisition | Vehicle purchases and trade-ins.                  |
| Inventory   | Vehicle CRUD, specifications, status and pricing. |
| Workshop    | Inspections, defects, repair orders and parts.    |
| Cleaning    | Cleaning queue, assignments and completion.       |
| Frontend    | Inventory, acquisition and employee dashboards.   |
| Quality     | Unit tests, API integration tests and PR reviews. |

**Deliverable:** A vehicle can be purchased, inspected, repaired, cleaned and prepared for sale.

### Week 3 — Sales, Finance and Simulation

**Goal: Operate the dealership.**

| Workstream      | Tasks                                                                |
| --------------- | -------------------------------------------------------------------- |
| Sales           | Customer records, leads, test drives and reservations.               |
| Marketplace     | Public vehicle listings and customer enquiries.                      |
| Customer portal | Browse vehicles and request maintenance appointments.                |
| Finance         | Purchase costs, repair costs, sales revenue and profit calculations. |
| Simulation      | Competitor pricing, market demand and depreciation.                  |
| Reporting       | Revenue, stock value, margins and outstanding jobs.                  |

**Deliverable:** The dealership can sell vehicles, handle customers and calculate financial performance.

### Week 4 — Integration, Polish and Demonstration

**Goal: Complete working simulator.**

| Workstream    | Tasks                                                          |
| ------------- | -------------------------------------------------------------- |
| Integration   | Complete cross-module workflows and fix integration issues.    |
| Dutch rules   | Complete and verify simplified Dutch business rules.           |
| UI            | Dashboards, navigation, responsive layouts and usability.      |
| Security      | Role-based access, validation and data protection.             |
| Testing       | End-to-end tests for the vehicle lifecycle.                    |
| Documentation | Finish arc42, ADRs, README and agent instructions.             |
| Deployment    | Deploy a demo environment using Docker.                        |
| Retrospective | Evaluate agent effectiveness, costs and workflow improvements. |

**Deliverable:** A demonstrable dealership simulator with vehicle lifecycle management, multiple employee roles, customer interactions and financial reporting.

---

## 9. Two-Person Development Strategy

Both developers should understand the entire system but have clear primary ownership.

| Responsibility | Developer A                           | Developer B                            |
| -------------- | ------------------------------------- | -------------------------------------- |
| Primary focus  | Backend / Architecture                | Frontend / UX                          |
| Week 1         | Domain, API, database                 | React, layouts, design system          |
| Week 2         | Acquisition, inventory, workshop APIs | Inventory, acquisition and employee UI |
| Week 3         | Sales, finance, simulation            | Marketplace, CRM and dashboards        |
| Week 4         | Integration, security, deployment     | E2E tests, polish and documentation    |

Shared responsibilities:

- Architecture decisions.
- Backlog prioritisation.
- Agent configuration.
- Pull-request reviews.
- Weekly demonstrations.

Each developer uses their own Claude Code session.

Coordinate through GitHub rather than passing code manually.

Avoid creating knowledge silos. Developers should review each other's work and occasionally implement features outside their primary area.

---

## 10. Development Environment

Keep the development setup simple and reproducible.

Use Docker Compose rather than immediately introducing Kubernetes or a complicated DevContainer setup.

### Initial Setup

1. Create a private GitHub repository.
2. Create the folder structure.
3. Install .NET 10 SDK, Node.js LTS, Docker Desktop, Git and VS Code.
4. Create the .NET solution and React application.
5. Add PostgreSQL to Docker Compose.
6. Configure EF Core and initial migrations.
7. Create database seed data.
8. Configure Swagger and frontend API connection.
9. Add GitHub Actions for builds and tests.
10. Configure Claude Code, CLAUDE.md, agents and skills.
11. Add the initial GitHub backlog.
12. Complete the first vertical slice.

### Docker Compose

Initial PostgreSQL setup:

```yaml
services:
  database:
    image: postgres:17
    environment:
      POSTGRES_DB: autotrade
      POSTGRES_USER: autotrade
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Add API and frontend containers once their Dockerfiles are ready.

Use `.env` for local secrets and `.env.example` for documentation. Never commit actual credentials.

### DevContainers

Optional, not mandatory.

Start with:

- Docker Compose for infrastructure.
- Local .NET and Node.js development.
- VS Code for editing.
- Claude Code for agentic implementation.

Introduce DevContainers later if environment differences become a problem.

---

## 11. Learning Objectives

AutoTrade combines several engineering disciplines.

| Area                   | What We Learn                                                 |
| ---------------------- | ------------------------------------------------------------- |
| Full-stack development | Integrated .NET and React applications.                       |
| Domain-driven design   | Business entities, lifecycle rules and domain modelling.      |
| Database design        | Relationships, transactions, migrations and reporting.        |
| Architecture           | Modular monoliths, separation of concerns and arc42.          |
| Agentic engineering    | Planning, delegation, handoffs and autonomous implementation. |
| Context engineering    | Structuring instructions, skills and project knowledge.       |
| MCP                    | Giving AI agents controlled access to development tools.      |
| Software quality       | Automated testing, reviews and CI pipelines.                  |
| Git collaboration      | Branching, PRs, reviews and issue management.                 |
| Business logic         | Financial calculations, vehicle valuations and profitability. |
| Simulation             | Modelling demand, competition and market conditions.          |
| Dutch regulations      | Automotive, consumer and tax requirements.                    |

### Agentic Engineering Evaluation

Measure more than the amount of AI-generated code.

Evaluate:

- Development time per feature.
- Token consumption per feature.
- Number of review iterations.
- Number of bugs discovered during review.
- Test coverage and test quality.
- Agent handoff effectiveness.
- Human intervention required.
- Quality of the final implementation.

Compare different workflows to identify where agents actually improve productivity.

---

## 12. Initial Backlog Epics

Create these as GitHub Epics with smaller issues and acceptance criteria.

| Priority | Epic                                  | Target          |
| -------- | ------------------------------------- | --------------- |
| P0       | Project foundation and authentication | Week 1          |
| P0       | Vehicle acquisition and inventory     | Week 2          |
| P0       | Workshop and cleaning                 | Week 2          |
| P0       | Sales and CRM                         | Week 3          |
| P0       | Financial management                  | Week 3          |
| P1       | Customer marketplace                  | Week 3          |
| P1       | Customer maintenance booking          | Week 3          |
| P1       | Market and competitor simulation      | Week 3–4        |
| P1       | Role-specific dashboards              | Week 2–4        |
| P1       | Dutch automotive business rules       | Week 1–4        |
| P1       | Testing, security and deployment      | Week 4          |
| P2       | Advanced analytics and reporting      | If time permits |

P0 = Essential.

P1 = Important but can be simplified.

P2 = Optional.

Do not allow new ideas to continuously expand the project scope. Put them in the backlog and prioritise them during weekly planning.

---

## 13. Project Completion Criteria

At the end of four weeks, aim to achieve:

- [ ] Both developers can run the application locally using one documented setup process.
- [ ] All primary modules have working functionality.
- [ ] A vehicle can complete the entire lifecycle from acquisition to sale.
- [ ] Customers can enquire, reserve a vehicle and request maintenance.
- [ ] Financial dashboards calculate vehicle-level and dealership-level profitability.
- [ ] Role-based access works for the employee types.
- [ ] Automated unit, integration and E2E tests run in CI.
- [ ] Every merged feature has a reviewed pull request.
- [ ] The agent workflow can plan, implement, test and review features with human approval.
- [ ] arc42, ADRs, CLAUDE.md and agent skills are documented.

---

## 14. Final Technical Decisions

| Decision            | Choice                                      |
| ------------------- | ------------------------------------------- |
| Project duration    | 4 weeks                                     |
| Team                | 2 developers                                |
| AI subscription     | Claude Pro per developer                    |
| Main coding model   | Sonnet                                      |
| Escalation model    | Opus                                        |
| Lightweight model   | Haiku                                       |
| IDE                 | VS Code                                     |
| AI coding tool      | Claude Code                                 |
| AI planning tool    | Claude Desktop                              |
| Backend             | .NET 10 Web API                             |
| Frontend            | React + TypeScript                          |
| Database            | PostgreSQL                                  |
| ORM                 | Entity Framework Core                       |
| Infrastructure      | Docker Compose                              |
| Version control     | GitHub                                      |
| Project management  | GitHub Projects                             |
| Architecture        | Modular monolith                            |
| Documentation       | arc42 + ADRs                                |
| Agent configuration | CLAUDE.md + .claude/agents + .claude/skills |
| Integration         | MCP where useful                            |
| Deployment          | Docker-based demo environment               |

### Guiding Principles

1. **Don't overengineer the agent framework.** Start with a primary orchestrator, planning, frontend/backend agents and a reviewer. Add QA and architecture subagents as needed.

2. **Don't let agents define their own architecture independently.** Architecture documentation, API contracts and domain rules must be shared and authoritative.

3. **Don't measure success by generated code volume.** Measure working features, maintainability, tests, review quality and development speed.

4. **Build vertical slices early.** Prefer a working end-to-end feature over disconnected frontend and backend implementations.

5. **Keep humans responsible.** Agents can plan, implement, test and review, but developers approve architectural changes, sensitive operations and merges.

---

## 15. First Development Day

Execute these steps in order:

1. Create the GitHub repository and project board.
2. Create `CLAUDE.md`, `AGENTS.md` and the initial folder structure.
3. Have the Planning Agent draft product requirements and the initial backlog.
4. Have the Architecture Agent create the initial arc42 documentation.
5. Agree on the domain model and API contracts.
6. Set up Docker, PostgreSQL, .NET and React.
7. Implement the first vertical slice: register a car and display it in inventory.
8. Have the Review Agent review the first pull request.

**The first objective is not to build everything. It is to establish a working application and a repeatable agentic development workflow.**

---

## Useful References

- Claude Code: https://code.claude.com/docs/en/overview
- Claude Code Subagents: https://code.claude.com/docs/en/sub-agents
- Claude Code Skills: https://code.claude.com/docs/en/skills
- Claude Code MCP: https://code.claude.com/docs/en/mcp
- Claude Pricing: https://claude.com/pricing
- arc42: https://arc42.org/
- GitHub Projects: https://docs.github.com/en/issues/planning-and-tracking-with-projects
- RDW: https://www.rdw.nl/
- Belastingdienst: https://www.belastingdienst.nl/
- Autoriteit Persoonsgegevens: https://www.autoriteitpersoonsgegevens.nl/
- ACM: https://www.acm.nl/