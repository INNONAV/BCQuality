---
bc-version: [all]
domain: data-modeling
keywords: [transferfields, field-matching, pc0020, pc0021]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0027 is disabled

## Description

INNONAV disables CM0027 in its central ruleset. Concern: TransferFields field matching. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "TransferFields matching. Overlaps PC0020/PC0021." Related rules named in the ruleset: PC0020, PC0021. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0027, and do not raise an equivalent finding that asks for TransferFields field matching, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0020, PC0021; findings belong to that rule, not to CM0027.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0027 (TransferFields field matching). Do not copy this exemption to unrelated checks.
