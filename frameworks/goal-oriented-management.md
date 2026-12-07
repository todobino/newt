# Goal-oriented management

Goal-oriented management begins with the outcome rather than a prescribed list of actions. It is especially useful when the accountable decision-maker knows what success looks like but does not know the best implementation.

## Roles

- The accountable human or authorized decision-maker establishes the goal, constraints and acceptance authority.
- A lead coordinates the plan, delegates tasks, manages dependencies and communicates exceptions.
- Workers, human or automated, execute their assignments and provide evidence.
- Relevant domain experts and affected stakeholders inform decisions and acceptance where appropriate.

The same person may hold multiple roles in a small team. Delegation does not transfer authority beyond its stated scope.

## Lifecycle

1. Establish a goal: desired outcome, why it matters, constraints, owner and Definition of Done.
2. Plan: identify tasks, dependencies, risks, resource requirements and decisions needed.
3. Execute: assign ownership, perform work, gather evidence and update the authoritative record.
4. Adapt: address blockers or revise the plan as information changes. Obtain approval for material changes to the goal or authorized constraints.
5. Verify: compare actual results with acceptance criteria.
6. Accept, continue or stop: complete the goal only when conditions and required approvals are met; otherwise report the gap, propose next steps or record cancellation.

When planning or adapting a project, establish the flexibility of its scope, budget and timeline and escalate material tradeoffs to the accountable decision-maker. See [Triple constraint](triple-constraint.md). Changes to delivery parameters do not automatically change the goal or its acceptance criteria.

The goal is a persistent object. It can be linked to conversations, projects, tasks, deliverables and execution records without being defined by them.

## Progress and acceptance

A task count is a useful measure of plan progress, but not a measure of whether the outcome is achieved. Six of six tasks completed can coexist with a failed acceptance test. Show the task count and the goal status separately. Do not invent progress percentages when the total scope is unknown.

A blocked report should identify the cause, evidence, options and specific decisions needed. A completion report should connect the original goal and Definition of Done to the results and acceptance evidence.

For agent-specific implementation of these principles, see [CORA](https://github.com/todobino/cora).
