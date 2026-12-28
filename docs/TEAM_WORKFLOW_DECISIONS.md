# Team Workflow & Decisions

**Status:** Open for discussion  
**Purpose:** Document decisions that both developers must agree on before establishing the full agentic development workflow.

This document is a discussion checklist. Decisions should be agreed upon by both developers and then reflected in the relevant permanent documentation.

---

## 1. Agentic Development Strategy

### 1.1 Agent roles

Agree on which agents we need and what responsibilities each agent has.

Potential roles:

- **Plan Agent:** Analyses GitHub Issues, clarifies requirements, breaks features into implementation tasks and identifies dependencies.
- **Architecture Agent:** Evaluates technical approaches, defines component boundaries, data models and API contracts.
- **Code Agent:** Implements approved tasks in the repository.
- **Review Agent:** Reviews code for correctness, maintainability, security, architecture compliance and coding standards.
- **QA/Test Agent:** Creates and runs tests, verifies acceptance criteria and identifies regressions.
- **Orchestrator Agent:** Coordinates the workflow, delegates work, monitors progress and manages handoffs.
- **Documentation Agent:** Keeps technical documentation, API documentation and relevant project decisions up to date.

**Discussion points:**
- Which agents do we actually need?
- Should some roles be combined?
- Which agents should be allowed to modify files?
- Which agents should only analyse and provide recommendations?
- Should agents work sequentially or can independent tasks run in parallel?
- Which decisions always require human approval?

### 1.2 Agent skills

Discuss which reusable skills we want to create and maintain.

Potential skills:

- Ponytail skill
- Caveman skill
- .NET backend development
- React frontend development
- Database design
- Dealership domain knowledge
- Dutch automotive regulations
- Testing and QA
- Code review
- Architecture documentation
- GitHub workflow
- Arc42 skills

**Discussion points:**
- What exactly are the Ponytail and Caveman skills intended to do?
- Are they separate skills, agent personas or workflow approaches?
- What instructions and reference material should each skill contain?
- Should skills be shared between agents or restricted to specific roles?
- How do we test whether a skill actually improves agent output?

### 1.3 Agent configuration

Agree on:
- Which model should each agent use?
- When should agents use more capable models?
- Which MCP integrations should be available to each agent?
- Should agents have separate permissions?
- How do we prevent agents from making conflicting changes?
- How should agents handle missing information or unclear requirements?

---

## 2. Development Workflow & Handoffs

Define the complete workflow from an idea to merged, tested code.

### Proposed workflow

1. **Backlog:** A feature, bug or task is registered as a GitHub Issue.
2. **Planning:** Plan Agent analyses the Issue and prepares a clear implementation plan.
3. **Architecture:** Architecture Agent checks the design, dependencies, data model and API contracts where necessary.
4. **Human approval:** Both developers, or the responsible developer, approve the proposed approach.
5. **Implementation:** Code Agent implements the task on a dedicated feature branch.
6. **Testing:** QA Agent runs relevant tests and checks acceptance criteria.
7. **Review:** Review Agent evaluates the implementation and reports problems.
8. **Corrections:** Code Agent addresses review feedback.
9. **Human review:** A developer reviews the Pull Request and approves or requests changes.
10. **Merge:** A human merges the approved PR into `main`.
11. **Documentation:** Relevant documentation and GitHub Issues are updated.

### Handoff decisions

For every handoff, define:

- What information must the outgoing agent provide?
- What files, plans or reports must be produced?
- How does the next agent know the previous step is complete?
- Where is the handoff recorded?
- What happens when an agent finds a problem?
- Who decides whether work returns to planning or implementation?

**Important:** GitHub Issues and Pull Requests should remain the shared record of work. Agent conversations should not be the only place where decisions or implementation context are stored.

### Parallel development

Discuss:
- Can backend and frontend agents work simultaneously?
- How are API contracts agreed upon before parallel implementation?
- How do we prevent two agents from editing the same files?
- Who resolves merge conflicts?
- Should each developer own separate modules or rotate responsibilities?

---

## 3. Code Quality & Review

### 3.1 Code quality document

Agree on what belongs in `docs/CODE_QUALITY.md`.

Suggested contents:

- General coding principles
- C# and .NET conventions
- React and TypeScript conventions
- Naming conventions
- Project and folder structure
- Separation of concerns
- SOLID principles where appropriate
- Error handling and validation
- Logging and observability
- Database and EF Core practices
- API design conventions
- Security requirements
- Performance considerations
- Testing expectations
- Documentation expectations
- Definition of Done

### 3.2 Review process

Agree on the responsibilities of the Review Agent and human reviewers.

Questions:
- What must every review check?
- Should reviews check architecture compliance as well as code quality?
- What issues block approval?
- How should findings be classified (critical, major, minor, suggestion)?
- Can the Review Agent approve a PR, or only recommend approval?
- Must all review comments be resolved before human approval?
- How do we avoid unnecessary review cycles and nitpicking?

### 3.3 Quality gates

Discuss which checks must pass before a PR can be merged.

Potential checks:

- Backend build succeeds.
- Frontend build succeeds.
- Unit tests pass.
- Integration tests pass where relevant.
- Formatting and linting pass.
- No known critical security issues.
- Acceptance criteria are met.
- Required documentation is updated.
- Human approval is obtained.

---

## 4. Requirements & Acceptance Criteria

Agree on what constitutes a good requirement and where each type should be documented.

### 4.1 Functional requirements

Describe what the system must do.

Examples:
- A vehicle can be acquired and added to inventory.
- A vehicle follows the defined lifecycle.
- A salesperson can reserve a vehicle.
- A mechanic can record an inspection and repairs.
- An administrator can view financial performance.

### 4.2 Non-functional requirements

Describe how the system must operate.

Examples:
- Security and role-based access.
- Maintainability and modularity.
- Performance and responsiveness.
- Reliability and error handling.
- Testability.
- Accessibility and usability.
- Data privacy and GDPR/AVG considerations.

### 4.3 Acceptance criteria

Every feature Issue should contain testable acceptance criteria.

Discuss:
- Should we use Given/When/Then?
- How detailed should acceptance criteria be?
- Who validates them?
- How should edge cases and failure scenarios be documented?
- How do we distinguish a feature requirement from an implementation detail?

### 4.4 Where requirements belong

Proposed distinction:

- `docs/REQUIREMENTS.md`: overall functional and non-functional requirements.
- GitHub Issues: specific, actionable feature and task requirements.
- Architecture documentation: technical constraints and design decisions.
- `docs/CODE_QUALITY.md`: engineering standards and quality expectations.

---

## 5. CLAUDE.md & AGENTS.md

Agree on the responsibilities and contents of both files.

### CLAUDE.md

Claude-specific entry point and instructions.

Potential contents:
- Short project description.
- Technology stack.
- Instructions to read `AGENTS.md`.
- Links to important documentation.
- How to build, run and test the project.
- Claude Code-specific behaviour and tool restrictions.
- Rules for using skills and subagents.
- Git branch and Pull Request expectations.
- Human approval requirements.

Keep it concise. Detailed standards should live in the documentation.

### AGENTS.md

General instructions for all coding agents.

Potential contents:
- Project-wide engineering principles.
- Repository structure.
- Architecture constraints.
- Coding and testing expectations.
- Git workflow.
- Security and data handling rules.
- Required documentation updates.
- Agent permissions and restrictions.

**Discussion points:**
- Should `AGENTS.md` be the main source of shared agent instructions?
- What should be Claude-specific rather than universal?
- How do we prevent duplicated or contradictory rules?
- Which documents must agents read before starting a task?

---

## 6. Documentation Structure

Agree on the permanent location and ownership of project documentation.

Proposed structure:

```text
/
├── README.md
├── CLAUDE.md
├── AGENTS.md
│
├── docs/
│   ├── PROJECT_PLAN.md
│   ├── REQUIREMENTS.md
│   ├── CODE_QUALITY.md
│   ├── TEAM_WORKFLOW_DECISIONS.md
│   │
│   ├── architecture/
│   │   ├── README.md
│   │   ├── arc42/
│   │   └── adr/
│   │
│   ├── workflows/
│   ├── domain/
│   └── testing/
│
├── .claude/
│   ├── agents/
│   ├── skills/
│   └── rules/
│
├── src/
├── tests/
└── infra/
```

**Discussion points:**
- Is this structure appropriate for a four-week project?
- Which documents should be created immediately?
- Which can be added when the relevant functionality is developed?
- Who is responsible for keeping documentation up to date?
- Should agent-specific rules live in `.claude/rules/` or in shared documentation?

---

## 7. Team Collaboration & Responsibilities

Discuss:
- Who owns backend architecture?
- Who owns frontend architecture?
- Who manages GitHub Issues and the Project board?
- Who reviews whose code?
- How do we divide work without creating isolated backend/frontend silos?
- How often do we review progress together?
- How do we handle disagreements about technical decisions?

---

## 8. Security, Permissions & Human Control

Agree on boundaries for AI agents.

Proposed restrictions:
- Agents must never push directly to `main`.
- Agents must never merge Pull Requests.
- Destructive database operations require human approval.
- Secrets must never be committed or exposed in prompts or logs.
- Production-like actions require explicit human approval.
- Agents must not silently change agreed architectural decisions.
- Uncertain legal or automotive rules must be verified against reliable sources.

Discuss:
- Which MCP tools should agents have access to?
- Should database access be read-only by default?
- Which actions require explicit approval?
- How should agent actions be logged and reviewed?

---

## 9. Final Decisions

Before implementing the complete workflow, agree on:

- [ ] Agent roles and responsibilities.
- [ ] Ponytail and Caveman skill definitions and intended use.
- [ ] Agent handoff format and workflow.
- [ ] Parallel development rules.
- [ ] Code quality standards.
- [ ] Review process and quality gates.
- [ ] Functional and non-functional requirement structure.
- [ ] CLAUDE.md and AGENTS.md responsibilities.
- [ ] Documentation structure and ownership.
- [ ] MCP permissions and human approval rules.
- [ ] Developer responsibilities and collaboration process.

**After agreement:** Update the permanent project documents, configure the agents and skills, and test the workflow on a small end-to-end feature before using it for the entire project.