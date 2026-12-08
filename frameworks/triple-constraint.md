# Triple constraint

**Scope, time and cost are interdependent.**

The triple constraint (also called the project management triangle or iron triangle) is an established project management model. NEWT uses it as a decision framework for making delivery tradeoffs explicit, not as a mathematical law.

## Three attributes

| Attribute | Question |
| --- | --- |
| Scope | What outputs and work are included, and what is excluded? |
| Time | How much time is required or available, and when must the work be completed? |
| Cost | How much money is required or expected to deliver the work? |

NEWT uses the traditional terms scope, time and cost. A budget is an authorized financial allocation or spending limit; it constrains cost but does not equal actual or forecast cost. A timeline or schedule expresses the planned dates, milestones and sequencing through which the time constraint is managed. Record nonfinancial resource limits separately when material.

```mermaid
flowchart TD
    S["Scope"] <--> T["Time"]
    T <--> C["Cost"]
    C <--> S
    S --- O["Intended outcome and acceptance"]
    T --- O
    C --- O
```

The triangle represents interdependence, not equal weights, fixed ratios or a conserved quantity. The intended outcome guides decisions about all three.

## Typical tradeoffs

| Desired change | Common responses | Qualification |
| --- | --- | --- |
| Reduce cost | Reduce scope, find a less costly approach or allow more time if that lowers cost. | More time may also increase overhead. |
| Reduce time | Reduce scope, remove avoidable dependencies or increase cost by adding effective capacity. | Extra resources cannot necessarily shorten serial dependencies and may create coordination overhead. |
| Increase scope | Increase cost, allow more time or reprioritize other scope. | Existing capacity or a better design may absorb some additions. |
| Reduce scope | Potentially reduce both cost and time. | Fixed costs, dependencies or minimum commitments may remain. |

A change to any one attribute warrants reviewing the other two. A better design, removal of unnecessary work, improved constraint capacity or use of existing slack may improve more than one attribute at once. Conversely, uncertainty and rework can worsen all three. Do not infer a particular magnitude or direction of change without examining the actual work system.

## Fixed, preferred and flexible constraints

At the start of a project, establish the baseline for each attribute, its flexibility and who can authorize changes.

- **Fixed:** A binding limit or commitment that cannot be altered within the team's delegated authority.
- **Preferred:** A target that may be revised when the value or circumstances justify it.
- **Flexible:** An attribute intentionally left adjustable within agreed boundaries.

Fixed cost and time limits often make scope the principal adjustment variable. Fixed scope and time limits may require higher authorized cost or a different delivery approach. If all three are fixed and evidence shows the commitment is infeasible, escalate rather than inventing capacity or concealing the conflict.

Quality is not an untracked reserve of capacity. Record acceptance criteria, safety and compliance obligations explicitly. Do not silently lower them to deliver more quickly or cheaply. Any legitimate change to an outcome or acceptance criteria requires the applicable authority and must remain consistent with binding obligations.

## Example

A software team commits to delivering five features in six weeks with a cost limit of $30,000. A sponsor asks for two more features without allowing additional time or cost.

The team should assess the effort, dependencies and value of the additions. Possible responses include moving lower-priority features to a later release, accepting higher cost to secure additional effective capacity or allowing more time. If an improved implementation can accommodate the additions without changing the other constraints, verify that against evidence. None of these options is automatically feasible simply because the triangle suggests it.

## Application to planning and change control

1. Establish the intended outcome, acceptance criteria and scope boundaries.
2. Estimate time, cost and resource requirements from the actual work and its dependencies.
3. Agree which attributes are fixed, preferred or flexible and identify the decision authority. Establish which flexible attributes take priority when tradeoffs arise; see [Priority-aligned decision-making](../methods/priority-aligned-decision-making.md).
4. When a change arises, assess alternatives and their effects on all three attributes, quality, risk and expected value.
5. Obtain authorization for material changes, update the baseline and communicate consequences to affected owners.

Apply this proportionately to tasks as well as projects. A small task may only require an agreed output, time limit and effort allowance; a major project may require formal baselines and change control.

## Relationship to other NEWT concepts

- [Goal-oriented management](goal-oriented-management.md) establishes why the undertaking exists and what constitutes success. Staying within the triple constraint does not by itself prove that the outcome creates value.
- [Constraint-focused improvement](../methods/constraint-focused-improvement.md) identifies what currently limits system performance. The Theory of Constraints is distinct from the triple constraint: one concerns limiting factors in a system, the other concerns interdependent project delivery parameters.
- [Necessity-first improvement](../methods/necessity-first-improvement.md) challenges requirements and removes unnecessary work before increasing cost or allowing more time.
- [Hybrid delivery](../methods/hybrid-delivery.md) manages stable dependencies and uncertain work with appropriate planning approaches.

## Intellectual origins

The triple constraint is a widely established project management concept rather than an original NEWT theory. See the Project Management Institute's [Manager's challenges: managing constraints](https://www.pmi.org/learning/library/managing-challenges-triple-constraints-6884) and [Scope: mastering the fuzzy constraint](https://www.pmi.org/learning/library/scope-mastering-fuzzy-constraint-6358) for descriptions of the traditional model. The NEWT terminology, decision guidance and integration above are an original synthesis of that established concept.
