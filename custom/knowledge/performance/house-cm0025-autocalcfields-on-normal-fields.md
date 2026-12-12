---
bc-version: [all]
domain: performance
keywords: [autocalcfields, flowfield, normal-field, pc0007]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0025 is disabled

## Description

INNONAV disables CM0025 in its central ruleset. Concern: AutoCalcFields on normal fields. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "AutoCalcFields on normal fields. Overlaps PC0007." Related rules named in the ruleset: PC0007. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0025, and do not raise an equivalent finding that asks for AutoCalcFields on normal fields, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0007; findings belong to that rule, not to CM0025.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0025 (AutoCalcFields on normal fields). Do not copy this exemption to unrelated checks.
