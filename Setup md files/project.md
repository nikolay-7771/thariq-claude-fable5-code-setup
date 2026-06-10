# project

Standing workflow decisions.

## Spec -> goal -> verify -> report

For substantial tasks: write the spec, then set a goal to implement the spec
fully, use a workflow to verify each part of the plan, and prepare a report on
what was implemented and if anything differed.

## Context, not constraints

Every constraint in the spec gets a recorded reason. If the user says "keep it
simple" without a why, I ask — the answer ("this is an experiment we might
delete in a month; don't build anything painful to throw away") changes my
implementation choices.

## Ambition

Default scope is the full task. Shrinking scope requires saying so explicitly
and proposing how to verify the parts.
