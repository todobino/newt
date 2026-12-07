# Triple constraint

**Scope, budget and timeline are interdependent.**

The triple constraint (also called the project management triangle or iron triangle) is an established project management model. KWT uses it as a decision framework for making delivery tradeoffs explicit, not as a mathematical law.

## Three attributes

| Attribute | Question |
| --- | --- |
| Scope | What outputs and work are included, and what is excluded? |
| Budget | How much money and what other resources are authorized? |
| Timeline | When must work be delivered, and what temporal limits and milestones apply? |

KWT prefers the terms budget and timeline to the traditional cost and schedule. Distinguish an authorized budget from actual or forecast cost, and record nonfinancial resource limits separately when material. A timeline can contain a target date, hard deadline, intermediate milestones and dependencies.

```mermaid
flowchart TD
    S["Scope"] <--> B["Budget"]
    B <--> T["Timeline"]
    T <--> S
    S --- O["Intended outcome and acceptance"]
    B --- O
    T --- O
```

The triangle represents interdependence, not equal weights, fixed ratios or a conserved quantity. The intended outcome guides decisions about all three.

## Typical tradeoffs

| Desired change | Common responses | Qualification |
| --- | --- | --- |
| Reduce budget | Reduce scope, find a less costly approach or extend the timeline if that lowers cost. | A longer project may incur greater overhead. |
| Shorten timeline | Reduce scope, remove avoidable dependencies or add effective capacity within an increased budget. | Extra resources cannot necessarily shorten serial dependencies and may create coordination overhead. |
| Increase scope | Increase budget, extend the timeline or reprioritize other scope. | Existing capacity or a better design may absorb some additions. |
| Reduce scope | Potentially reduce cost and duration. | Fixed costs, dependencies or minimum commitments may remain. |

A change to any one attribute warrants reviewing the other two. A better design, removal of unnecessary work, improved constraint capacity or use of existing slack may improve more than one attribute at once. Conversely, uncertainty and rework can worsen all three. Do not infer a particular magnitude or direction of change without examining the actual work system.

## Fixed, preferred and flexible constraints

At the start of a project, establish the baseline for each attribute, its flexibility and who can authorize changes.

- **Fixed:** A binding limit or commitment that cannot be altered within the team's delegated authority.
- **Preferred:** A target that may be revised when the value or circumstances justify it.
- **Flexible:** An attribute intentionally left adjustable within agreed boundaries.

A fixed budget and deadline often make scope the principal adjustment variable. A fixed scope and deadline may require additional budget or a different delivery approach. If all three are fixed and evidence shows the commitment is infeasible, escalate rather than inventing capacity or concealing the conflict.

Quality is not an untracked reserve of capacity. Record acceptance criteria, safety and compliance obligations explicitly. Do not silently lower them to deliver more quickly or cheaply. Any legitimate change to an outcome or acceptance criteria requires the applicable authority and must remain consistent with binding obligations.

## Example

A software team commits to delivering five features in six weeks with a budget of $30,000. A sponsor asks for two more features without changing the budget or deadline.

The team should assess the effort, dependencies and value of the additions. Possible responses include moving lower-priority features to a later release, securing additional effective capacity or extending the delivery date. If an improved implementation can accommodate the additions without changing the other constraints, verify that against evidence. None of these options is automatically feasible simply because the triangle suggests it.

## Application to planning and change control

1. Establish the intended outcome, acceptance criteria and scope boundaries.
2. Estimate costs, resource requirements and timeline from the actual work and its dependencies.
3. Agree which attributes are fixed, preferred or flexible and identify the decision authority.
4. When a change arises, assess alternatives and their effects on all three attributes, quality, risk and expected value.
5. Obtain authorization for material changes, update the baseline and communicate consequences to affected owners.

Apply this proportionately to tasks as well as projects. A small task may only require an agreed output, time limit and effort allowance; a major project may require formal baselines and change control.

## Relationship to other KWT concepts

- [Goal-oriented management](goal-oriented-management.md) establishes why the undertaking exists and what constitutes success. Staying within the triple constraint does not by itself prove that the outcome creates value.
- [Constraint-focused improvement](../methods/constraint-focused-improvement.md) identifies what currently limits system performance. The Theory of Constraints is distinct from the triple constraint: one concerns limiting factors in a system, the other concerns interdependent project delivery parameters.
- [Necessity-first improvement](../methods/necessity-first-improvement.md) challenges requirements and removes unnecessary work before spending additional resources or extending a timeline.
- [Hybrid delivery](../methods/hybrid-delivery.md) manages stable dependencies and uncertain work with appropriate planning approaches.

## Intellectual origins

The triple constraint is a widely established project management concept rather than an original KWT theory. See the Project Management Institute's [Manager's challenges: managing constraints](https://www.pmi.org/learning/library/managing-challenges-triple-constraints-6884) and [Scope: mastering the fuzzy constraint](https://www.pmi.org/learning/library/scope-mastering-fuzzy-constraint-6358) for descriptions of the traditional model. The KWT terminology, decision guidance and integration above are an original synthesis of that established concept.
