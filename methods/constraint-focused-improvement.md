# Constraint-focused improvement

**Local optimization does not equal systemic optimization.**

An improvement that does not relieve the limiting constraint is not a throughput improvement for the system as a whole. A faster individual process, a busier worker or a larger queue is not evidence of a better system.

This is NEWT's application of the Theory of Constraints (TOC), developed by Eliyahu M. Goldratt. The distinction is applicable to physical operations, knowledge work, software delivery and human or agent-assisted workflows.

## Define the system first

Identify the system boundary, its objective, the unit of accepted output and the period over which throughput is measured. A domain may be a system in its own right and also a component of a larger system. Improvement claims must name the relevant boundary.

A bottleneck is a flow-limiting resource or stage. A constraint is the broader limiting factor: capacity, approval authority, policy, inputs, demand or another condition. A blocker may prevent an individual task from advancing without limiting the throughput of the wider system. Do not assume every visible blocker or busy resource is the constraint.

## Local and systemic performance

Suppose three sequential production stages have effective capacities of 100, 50 and 150 accepted units per hour. With sufficient demand and inputs and no other losses, the system can deliver at most 50 units per hour. Increasing the first stage to 200 changes its local capacity but not system throughput; running it at capacity can increase inventory and waiting.

Increasing the second stage's effective capacity to 80 can raise system throughput to 80 if the remaining conditions support it. If a different factor subsequently limits output, the improvement target must change.

```mermaid
flowchart LR
    A["Stage A: 100/hr"] --> B["Stage B: 50/hr"]
    B --> C["Stage C: 150/hr"]
    C --> D["System: at most 50/hr"]
    classDef constraint fill:#fce8e6,stroke:#a33,color:#222
    class B constraint
```

An intervention outside the constraint can be worthwhile when it reduces cost, defects, risk or latency, or when it indirectly increases effective constraint capacity by preventing starvation, rework or interruptions. A claim about throughput is not a claim about every dimension of performance. Never use throughput as a reason to disregard safety, compliance or quality.

## Five Focusing Steps

Use Goldratt's established sequence, adapted here to NEWT's goal-first approach. Establish a measurable system objective before applying it.

1. **Identify:** Find the factor currently limiting achievement of the system objective. Examine actual output, queues, demand, dependencies and interruptions rather than relying on perceived busyness.
2. **Exploit:** Make the best use of the constraint with the resources already available. Remove avoidable interruptions, idle time and unsuitable work.
3. **Subordinate:** Coordinate the rest of the system around effective use of the constraint. Release work at a sustainable rate, maintain necessary buffers and avoid incentives that reward excess local output.
4. **Elevate:** If the constraint still prevents needed performance, consider changes that expand its effective capacity or remove the limiting policy or condition. Justify investments against expected system-level results.
5. **Repeat:** Measure the resulting performance and identify the current constraint again. Revise policies and priorities that no longer serve the system.

```mermaid
flowchart TD
    A["Identify"] --> B["Exploit"]
    B --> C["Subordinate"]
    C --> D["Elevate if needed"]
    D --> E["Verify results and reassess"]
    E --> A
```

## Application to work planning

- Establish a baseline and define the expected system-level effect before initiating an improvement project.
- Prioritize internal improvement projects that relieve a real constraint or address another explicitly defined system objective.
- Protect constraint capacity against avoidable unplanned work; reserve capacity for unavoidable demand and coordinate with external project sponsors.
- Verify outcomes against the baseline and acceptance conditions. If output does not improve, investigate whether the intervention addressed the actual constraint or whether the constraint moved.

See [Four categories of work](../frameworks/four-categories-of-work.md) and [Goal-oriented management](../frameworks/goal-oriented-management.md).

## Complementary method

The Theory of Constraints helps determine where improvement effort should be directed. [Necessity-first improvement](necessity-first-improvement.md) helps determine whether the targeted requirement, part or process should exist and how to improve what remains. A constraint may be eliminated through an authorized change to an unnecessary requirement or process rather than expanded. Reassess system throughput after any material change; do not assume a faster local cycle improves the entire system.

## Intellectual origins

- Eliyahu M. Goldratt and Jeff Cox, *The Goal* (1984), introduces the Theory of Constraints through manufacturing operations.
- Gene Kim, Kevin Behr and George Spafford, *The Phoenix Project* (2013), applies related ideas to IT work and delivery.
- [Goldratt Research Labs: Introduction to Theory of Constraints](https://www.goldrattresearchlabs.com/introduction-to-toc/) describes the established Five Focusing Steps.

The five step names are conventional TOC terminology. The definitions, examples and application guidance above are NEWT's synthesis, not quotations or a claim of originating TOC.
