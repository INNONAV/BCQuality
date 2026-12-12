---
bc-version: [all]
domain: data-modeling
keywords: [table-relation, field-length, value, pc0028]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0034 is disabled

## Description

INNONAV disables CM0034 in its central ruleset. Concern: table relation value too long. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Table relation value too long. Overlaps PC0028." Related rules named in the ruleset: PC0028. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0034, and do not raise an equivalent finding that asks for table relation value too long, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0028; findings belong to that rule, not to CM0034.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0034 (table relation value too long). Do not copy this exemption to unrelated checks.
