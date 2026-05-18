# ModernFlow

![ModernFlow banner](assets/modernflow-banner.png)

ModernFlow is an agentic runtime for safe code modernization. It indexes a repository, builds persistent repo context, plans scoped modernization workflows, executes changes through engineer-controlled approval gates, validates the result with project-native checks, and opens human-reviewable GitHub pull requests.

The goal is simple:

> Repo in. Scoped modernization plan approved. Validated pull request out.

## Why ModernFlow

Modernizing code is risky because even small changes can affect imports, shared components, tests, build tooling, and downstream behavior. ModernFlow is designed around controlled execution rather than blind automation.

It focuses on:

- Scoped changes instead of broad rewrites
- Repository-aware planning before edits
- Human approval before execution
- Validation gates after changes
- Repair attempts when validation fails
- Pull requests with summaries, risks, traces, and rollback notes

## Final Workflow

1. User connects a GitHub repository.
2. System indexes the repository once.
3. System scans files, package metadata, imports, and components.
4. System builds repository context and a dependency graph.
5. User selects a modernization recipe.
6. User selects the target component or file.
7. Planner agent generates a modernization plan.
8. System calculates risk and impacted files.
9. User approves the plan.
10. System creates a new branch.
11. Transformer agent modifies only approved scoped files.
12. System runs build, test, lint, and typecheck commands.
13. If validation fails, repair agent retries once.
14. System stores execution traces and checkpoints.
15. System generates rollback notes.
16. System opens a GitHub pull request.
17. User reviews the PR.

## Agent Architecture

ModernFlow will be built as a multi-agent workflow coordinated through LangGraph.

| Agent | Responsibility |
| --- | --- |
| Repo Indexer Agent | Scans repository structure, package files, imports, components, and framework signals. |
| Context Agent | Builds persistent repository summaries, dependency graph data, and relevant code context. |
| Planner Agent | Creates a scoped modernization plan with impacted files and risk notes. |
| Transformer Agent | Applies approved code changes only within the selected scope. |
| Validator Agent | Runs build, test, lint, and typecheck commands, then summarizes failures. |
| Repair Agent | Performs one constrained repair attempt when validation fails. |
| PR Agent | Generates the pull request summary, validation report, risk notes, and rollback plan. |

## Production Capabilities

| Capability | How ModernFlow Uses It |
| --- | --- |
| Agent orchestration | LangGraph coordinates planner, transformer, validator, repair, and PR agents. |
| Long-running execution | Background workers run repository indexing and modernization jobs. |
| State persistence | PostgreSQL stores repositories, jobs, plans, traces, checkpoints, and validation results. |
| Failure recovery | Checkpoints and a constrained repair loop help recover from failed validation steps. |
| Tool orchestration | GitHub, Git, shell commands, LLM calls, validation runners, and code analysis tools. |
| Observability | Execution timeline, logs, status updates, validation output, and agent decisions. |
| Evaluation systems | Build, test, lint, typecheck, impacted-file analysis, and risk scoring. |
| Memory systems | Persistent repo index, repo summaries, dependency graph, and execution history. |
| Execution DAGs | Modernization workflows are modeled as resumable LangGraph DAGs. |
| Production workflows | Branch creation, commits, PRs, approvals, rollback notes, and audit trails. |

## Version Roadmap

### Version 0.1: Repository Intelligence MVP

Focus: prove that ModernFlow can understand a repository.

- Connect or provide a GitHub repository URL
- Clone repository into an isolated workspace
- Detect package manager, framework, and available validation commands
- Scan files, package metadata, imports, and component structure
- Store basic repository context
- Generate a repository summary

Deliverable: a working repository indexer with persisted repo context.

### Version 0.2: Modernization Planning

Focus: generate scoped, reviewable plans before touching code.

- Add modernization recipe selection
- Add target file or component selection
- Generate a modernization plan
- Identify impacted files
- Estimate change risk
- Require human approval before execution

Deliverable: user can select a recipe and approve a scoped modernization plan.

### Version 0.3: Scoped Code Transformation

Focus: safely modify code in an isolated branch.

- Create a new Git branch for each modernization run
- Apply changes only to approved files
- Track changed files and diffs
- Prevent out-of-scope edits
- Generate a local execution trace

Deliverable: ModernFlow can apply a controlled code modernization change.

### Version 0.4: Validation Gates

Focus: prove that changes work before opening a PR.

- Run project-native validation commands
- Support build, test, lint, and typecheck
- Capture command output
- Summarize validation results
- Block PR creation on failed validation unless explicitly allowed

Deliverable: ModernFlow validates changes using the repository's own checks.

### Version 0.5: GitHub PR Workflow

Focus: complete the core product loop.

- Push modernization branch
- Open a GitHub pull request
- Generate PR title and summary
- Include changed files, validation results, risk notes, and rollback notes
- Link execution trace in the PR body

Deliverable: repo in, validated modernization PR out.

### Version 0.6: Multi-Agent LangGraph Runtime

Focus: formalize the system as a production-grade agent workflow.

- Model the modernization process as a LangGraph DAG
- Add planner, transformer, validator, repair, and PR nodes
- Persist workflow state
- Add resumable execution checkpoints
- Add agent-level decision traces

Deliverable: modernization jobs run through a checkpointed multi-agent workflow.

### Version 0.7: Repair and Failure Recovery

Focus: recover from common validation failures safely.

- Add one repair retry after failed validation
- Constrain repair to approved files
- Compare validation output before and after repair
- Store failure reason and repair summary
- Escalate unresolved failures to the user

Deliverable: ModernFlow can attempt one controlled repair without becoming open-ended.

### Version 0.8: Observability Dashboard

Focus: make executions inspectable.

- Add execution timeline
- Show agent steps and status
- Show logs and validation output
- Show checkpoints
- Show changed files and risk assessment
- Show PR and rollback notes

Deliverable: users can inspect what happened during every modernization run.

### Version 0.9: Production Job System

Focus: support long-running and concurrent work.

- Add Celery workers
- Add queued indexing and modernization jobs
- Add retries for infrastructure failures
- Add job cancellation
- Add workspace cleanup
- Add concurrency limits

Deliverable: ModernFlow supports long-running production workflows.

### Version 1.0: Production-Grade Modernization Platform

Focus: bring the full system together.

- GitHub repository connection
- Persistent repository memory
- Dependency-aware planning
- LangGraph orchestration
- Checkpointed execution
- Scoped code transformation
- Build, test, lint, and typecheck validation
- One repair retry
- Execution traces
- Risk scoring
- Rollback notes
- Human-reviewable GitHub PRs

Deliverable: a complete agentic runtime for safe code modernization.

## Initial Modernization Recipes

ModernFlow will start with a small set of focused recipes:

- React class component to function component
- JavaScript to TypeScript starter migration
- Legacy import cleanup
- Package upgrade with compatibility checks
- Test scaffold generation for selected files
- Lint-driven code cleanup

Each recipe should define:

- Supported frameworks
- Required repo signals
- Files allowed to change
- Validation commands
- Risk rules
- Rollback guidance

## Safety Principles

ModernFlow should always prefer controlled modernization over broad autonomous changes.

- Never modify files outside the approved scope.
- Never skip human approval before execution.
- Never hide validation failures.
- Never retry repairs indefinitely.
- Always produce a PR instead of directly changing the default branch.
- Always include enough trace data for a reviewer to understand what happened.

## Proposed Tech Stack

| Layer | Tools |
| --- | --- |
| Backend API | FastAPI, Python |
| Agent workflow | LangGraph |
| Background jobs | Celery, Redis |
| Database | PostgreSQL |
| Repo analysis | Git, tree-sitter or language-specific parsers |
| GitHub integration | GitHub API, GitHub App or OAuth |
| LLM layer | Structured outputs, tool calling |
| Validation | Project-native shell commands |
| Frontend | Next.js or React |
| Deployment | Docker, Kubernetes-ready services |

## Resume Positioning

ModernFlow is designed to demonstrate production-grade AI engineering, not just prompting.

Strong resume framing:

> Built ModernFlow, a production-grade multi-agent code modernization system that indexes GitHub repositories, builds dependency-aware repo context, plans scoped modernization workflows, applies changes through checkpointed LangGraph execution, validates with project-native CI commands, performs one constrained repair retry on failures, and opens human-reviewable PRs with risk analysis and rollback notes.

## Current Status

Planning and repository setup.

Next milestone: Version 0.1 repository intelligence MVP.
