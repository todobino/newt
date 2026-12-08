# Necessity-first improvement

**Establish necessity before optimization.**

The ability to improve a part, process or requirement does not establish that it should exist. Eliminating unnecessary work is often more valuable than making it efficient. The objective is a better system, not a more sophisticated implementation of the existing system.

This method adapts Elon Musk's engineering approach, known as *The Algorithm*, for physical operations, organizational processes, software and agent-assisted work. It is an ordered approach to system design and operational improvement, not a replacement for the Theory of Constraints.

## The Algorithm

Musk's five steps, as described in his 2021 Everyday Astronaut interview, are:

1. Make your requirements less dumb.
2. Try very hard to delete the part or process.
3. Simplify or optimize.
4. Accelerate cycle time.
5. Automate.

The labels above retain the source's terminology. The implementation guidance below is NEWT's synthesis.

```mermaid
flowchart TD
    R["1. Question requirements"] --> D["2. Delete unnecessary elements"]
    D --> S["3. Simplify and optimize"]
    S --> C["4. Accelerate cycle time"]
    C --> A["5. Automate where justified"]
    A --> V["Verify system outcomes"]
    V -. "New evidence or changed requirements" .-> R
```

## Application

### 1. Question requirements

Begin with the intended outcome. Identify why each requirement exists, which outcome or obligation it serves, who is accountable for it and whether the underlying assumption remains valid.

Separate required outcomes from preferred implementations. Challenge unnecessary restrictions, duplicated conditions and inherited assumptions, even when they originated with a respected authority. A requirement may be removed, narrowed, revised or retained. Questioning a requirement does not authorize bypassing it: seek approval from its accountable owner when it is binding.

### 2. Delete unnecessary elements

Test whether a component, process step, handoff, report, meeting or approval can be removed without compromising the intended outcome or a legitimate obligation. Remove what is demonstrably unnecessary before investing in its improvement.

Prefer reversible experiments where possible, check dependencies and establish restoration criteria. Deliberate experimentation can reveal that an apparently redundant element serves a real purpose. Restoration is a useful learning signal, not a failure. Musk has suggested an approximate ten-percent add-back heuristic; NEWT treats this as an encouragement to challenge assumptions, not a deletion target or a safety standard.

### 3. Simplify or optimize

Improve what remains. Reduce avoidable complexity, rework, ambiguity and resource consumption. Prefer simpler designs that meet the accepted requirements.

Measure the expected system-level benefit rather than rewarding isolated improvements by default. An optimized local component may have no effect on total throughput; use [Constraint-focused improvement](constraint-focused-improvement.md) to prioritize interventions.

### 4. Accelerate cycle time

Once the necessary workflow is understood and its design is sound, reduce avoidable waiting and processing time. Measure cycle time, accepted output, quality and downstream effects. Speeding up an unnecessary or poorly designed process can amplify its costs and defects. Increasing local speed can also create queues at the constraint.

### 5. Automate

Only after examining the preceding steps, determine whether automation is warranted. Automate a sufficiently understood and validated process where the expected benefit justifies development, operating and maintenance costs. Define exceptions, monitoring, authorization, fallback and human oversight as appropriate.

Automation is optional, not a maturity requirement. A simple manual action may be the best solution. Automation that makes a bad process cheaper to repeat is not necessarily systemic improvement.

## Order and iteration

Treat the order as a default dependency between design decisions, not a one-time waterfall project. Repeat the sequence as new evidence changes the design. If acceleration or automation exposes a flawed requirement, return to that requirement rather than continuing to optimize the wrong implementation.

For an improvement initiative, establish the system boundary and baseline before beginning. Test changes against observable acceptance criteria and preserve decision records proportionate to risk. Do not remove mandatory safety, legal, security or quality controls without authorized, validated alternatives.

## Relationship to the Theory of Constraints

The methods address different questions:

| Method | Primary question |
| --- | --- |
| [Constraint-focused improvement](constraint-focused-improvement.md) | Where is the limiting factor in achieving the system's objective? |
| Necessity-first improvement | Should the targeted element exist, and how should the remaining system be improved? |

For a throughput-oriented improvement, identify the current constraint, then examine whether its underlying requirement or process is necessary. Eliminating an unnecessary approval can be more effective than adding approvers. If it is necessary, simplify and improve the flow before increasing speed or introducing automation. Verify accepted output and reassess the constraint when the system changes.

Cost, quality, risk and other legitimate objectives may justify improvements away from the throughput constraint. Name the objective rather than treating every local efficiency gain as a system-wide benefit.

## Example: a reporting workflow

A team spends six hours each week compiling a report from three systems. Before building an automated reporting agent:

| Step | Action |
| --- | --- |
| Question | Determine which decisions the report supports and whether each field is required. |
| Delete | Remove unused sections and duplicate reports after consulting their owners. |
| Simplify | Standardize the remaining source data and eliminate manual reconciliation where feasible. |
| Accelerate | Reduce delays in collecting and validating the information. |
| Automate | Generate the remaining report automatically if the savings justify ongoing costs and the controls are adequate. |

The best result may be eliminating the report entirely, retaining a shorter manual report or automating a smaller validated workflow. The method does not presuppose the solution.

## Intellectual origins

- Elon Musk, [Starbase Tour with Everyday Astronaut, Part 1 (August 2021)](https://www.elonmuskarchive.org/video/starbase-tour-with-everyday-astronaut-part-1-202), interview with Tim Dodd.
- Walter Isaacson, *Elon Musk* (2023), describes the five-step algorithm and its application at Musk's companies.

The Algorithm and its step labels are attributed to Musk. Necessity-first improvement is NEWT's name for this generalized application and its integration with goal-oriented management, constraint-focused improvement and the four categories of work.
