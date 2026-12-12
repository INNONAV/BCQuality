---
bc-version: [all]
domain: data-modeling
keywords: [enum, zero-value, empty, ac0019]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0026 is disabled

## Description

INNONAV disables CM0026 in its central ruleset. Concern: reserving enum value zero for empty. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Enum zero reserved for empty. Overlaps AC0019." Related rules named in the ruleset: AC0019. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0026, and do not raise an equivalent finding that asks for reserving enum value zero for empty, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by AC0019; findings belong to that rule, not to CM0026.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0026 (reserving enum value zero for empty). Do not copy this exemption to unrelated checks.
