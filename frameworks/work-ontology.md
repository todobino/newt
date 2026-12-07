# Work ontology

The work ontology connects the objects that describe organizational intent with the objects that describe planning and execution. Its purpose is to help people communicate consistently without requiring a particular database or project-management system.

## Strategic and work hierarchy

```text
Mission
  Vision
    Initiatives
      Programs
        Projects
          Workstreams
            Tasks
              Steps
```

This is an illustrative hierarchy of increasingly concrete work, not a compulsory tree. An initiative can sponsor a project directly; a small project may need only tasks. Programs coordinate related projects and activities for shared benefits. Workstreams can proceed in parallel; dependencies determine execution order.

A mission expresses an enduring purpose. A vision expresses the desired future state. Initiatives direct investment or effort toward that vision. Projects organize temporary undertakings under constraints of scope, budget and timeline. These attributes can also be applied proportionately to tasks and other bounded work. See [Triple constraint](triple-constraint.md). Operations sustain an organization over time and may incorporate recurring projects or programs.

## Work categories

The hierarchy describes how work is organized; work categories describe why it consumes a domain's capacity. Planned operations, unplanned operations, internal projects and external projects can all contain tasks and execution jobs. A project may belong to a larger program or initiative without changing the category of the performing domain's contribution. See [Four categories of work](four-categories-of-work.md).

## Outcome objects

Goals are not a mandatory hierarchy level. They describe what should become true, independently of the undertaking chosen to achieve it. A goal can belong directly to a domain or be linked to an initiative, program, project, workstream or task. One goal may require several projects; a project may pursue several goals.

A milestone identifies a meaningful achievement. A deliverable is an output. A Definition of Done identifies conditions of acceptance. Distinguishing them prevents confusing a submitted artifact or finished checklist with an achieved outcome.

Sprints organize time, not subject matter. A workstream can span multiple sprints; a sprint can include work from several workstreams. Sprints are optional, and their use does not require every other element of Scrum.

## Planning versus execution

| Organizational planning | Execution |
| --- | --- |
| Goal | Coordinated work toward the outcome |
| Task | One or more jobs |
| Step | One or more actions |
| Definition of Done | Verification and acceptance |
| Work record | Activity logs and execution evidence |

A job can exist without an organizational task. For example, answering a reference question may involve many execution actions but no enduring organizational commitment. A small supplier communication can be an accountable task even when execution is quick. The distinction depends on purpose and accountability, not effort or complexity.

A task may contain steps without turning each into a separate tracked task. Promote a step to a subtask when it requires its own accountable owner, dependency or acceptance. A job can perform several steps; a step can require several jobs or retries.

## Records

Use durable identifiers and explicit relationships where meaningful. A conversation may refer to a goal but should not be its only identity. Keep ownership, status, acceptance criteria and evidence in an authoritative work record that can outlive individual workers, tools and conversations. Knowledge bases preserve relevant decisions and context; logs preserve execution events.
