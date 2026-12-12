---
bc-version: [all]
domain: style
keywords: [procedure, visibility, documentation, dc0004]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0012 is disabled

## Description

INNONAV disables CM0012 in its central ruleset. Concern: procedure visibility and documentation (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Procedure visibility/documentation. Overlaps DC0004." Related rules named in the ruleset: DC0004. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0012, and do not raise an equivalent finding that asks for procedure visibility and documentation (CompanialCop), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by DC0004; findings belong to that rule, not to CM0012.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0012 (procedure visibility and documentation (CompanialCop)). Do not copy this exemption to unrelated checks.
