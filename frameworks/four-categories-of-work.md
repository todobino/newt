# Four categories of work

A domain must sustain what it does today, respond to what it did not anticipate, improve its own capabilities and contribute to objectives beyond its immediate scope. These demands draw on the same finite capacity even when managed in different systems.

NEWT uses four categories to make that demand visible. The categories are a generalization of ideas from *The Phoenix Project*, not a reproduction of its IT-specific classification.

## The four categories

| Category | Purpose | Example |
| --- | --- | --- |
| Planned operational work | Carry out anticipated work that sustains an existing function or service. | Process orders, run production, review routine tickets or perform scheduled maintenance. |
| Unplanned operational work | Respond to unexpected operational needs that warrant attention. | Repair failed equipment, resolve a production incident or handle an urgent request. |
| Internal project work | Improve or experiment with the domain's own processes, capabilities or systems through a temporary undertaking. | Rearrange cable storage on a factory floor or trial a new Kanban status convention. |
| External project work | Contribute to a temporary undertaking whose sponsor or objectives extend beyond the performing domain. | Implement a company-wide platform migration or adopt a cross-department standard operating procedure. |

### Operations and projects

Planned operations sustain the established system. Unplanned operations address emergent needs outside the agreed planning baseline. Internal projects change or test how the domain works. External projects fulfill broader organizational commitments, often as contributions to a program or initiative.

Internal projects may implement a known improvement or test a hypothesis. They should empower the affected workers to shape the change within their delegated authority. Recurring maintenance belongs to operations; a defined effort to redesign the maintenance process is a project.

External does not necessarily mean outside the company. It means outside the scope of the domain performing the work. A company-wide migration may be internal to the company and external to a particular team. Record the sponsor and participating domains rather than assuming that a project is inherently internal or external at all levels.

### Classification rules

The categories are an allocation view, not a new hierarchy or four mutually exclusive intrinsic properties of every work object.

- For a given domain, classify a work item by the commitment it primarily serves. Split mixed work only where separately tracking capacity is useful.
- Use the agreed planning horizon when distinguishing planned and unplanned operations. A routine known obligation remains planned even when its exact execution time varies.
- A newly assigned project can be unexpected, but its project contribution remains internal or external. Record its unplanned arrival separately when needed. A project task can also arrive unexpectedly; retain its project association rather than counting the effort twice.
- An incident response is ordinarily unplanned operational work; a subsequent bounded effort to eliminate the underlying cause may be an internal project. A new request is not automatically urgent or authorized.
- External project work can include a domain's contribution to an initiative or program; the existing meanings of initiative, program, project and task remain unchanged.

## Example: one software team

| Category | Today's work |
| --- | --- |
| Planned operational work | Review service health, handle the expected support queue and perform scheduled maintenance. |
| Unplanned operational work | Investigate an unexpected service failure. |
| Internal project work | Experiment with clearer Kanban statuses and assess their effect on handoffs. |
| External project work | Migrate the team's records from Trello to Jira as part of an organization-wide program. |

The team may need to perform all four types during the same day or week. The objective is not equal time allocation or a universal percentage; it is a deliberate allocation that reflects demand, priority, risk, capacity and the system's objectives.

## Capacity allocation

1. Make recurring commitments, expected interruptions and both categories of project work visible in the authoritative work record.
2. Estimate available capacity and reserve realistic room for unavoidable unplanned operations.
3. Protect time for internal improvement, prioritizing the constraint or another explicitly defined system objective. Otherwise operations and emergencies can consume all available capacity and prevent sustained improvement.
4. Coordinate external commitments with sponsors and affected domains. Do not accept more work than can be performed without displacing another commitment; escalate tradeoffs explicitly.
5. Review actual effort and accepted results by category. Investigate recurring sources of unplanned work, experiment with prevention and adjust the allocation as conditions change.

No category has an absolute priority merely because of its name. Urgent safety or service obligations may override scheduled work, while internal projects can reduce future operational demand. The domain lead remains accountable for decisions within delegated authority.

See [Constraint-focused improvement](../methods/constraint-focused-improvement.md) for deciding where improvement effort is most likely to affect the wider system and [Necessity-first improvement](../methods/necessity-first-improvement.md) for deciding what work should be removed before improving or automating the remainder.

## Intellectual origins

Gene Kim, Kevin Behr and George Spafford, *The Phoenix Project* (2013), distinguishes business projects, internal IT projects, operational changes and unplanned work. See [The Four Types of Work, resource guide](https://www.oreilly.com/library/view/the-phoenix-project/9781457191350/46-resourceFour.xhtml).

NEWT retains the distinction between local and broader projects and adapts the operational categories to cover routine planned work as well as unexpected operational demand in any organizational domain. In the original IT model, operational changes are often generated by projects; NEWT instead classifies project-related changes by the commitment they serve and records scheduling uncertainty separately. The terminology, domain-relative framing, examples and allocation guidance are NEWT's synthesis.
