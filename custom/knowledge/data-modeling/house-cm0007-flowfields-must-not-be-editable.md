---
bc-version: [all]
domain: data-modeling
keywords: [flowfield, editable, page-field, pc0001]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0007 is disabled

## Description

INNONAV disables CM0007 in its central ruleset. Concern: non-editable FlowFields (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "FlowFields must not be editable. Overlaps PC0001." Related rules named in the ruleset: PC0001. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0007, and do not raise an equivalent finding that asks for non-editable FlowFields (CompanialCop), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0001; findings belong to that rule, not to CM0007.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0007 (non-editable FlowFields (CompanialCop)). Do not copy this exemption to unrelated checks.
