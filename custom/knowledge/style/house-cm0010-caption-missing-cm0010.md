---
bc-version: [all]
domain: style
keywords: [missing-caption, cm0010, ac0011]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0010 is disabled

## Description

INNONAV disables CM0010 in its central ruleset. Concern: the missing-caption check of CompanialCop (CM0010). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Caption is missing. Overlaps AC0011." Related rules named in the ruleset: AC0011. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0010, and do not raise an equivalent finding that asks for the missing-caption check of CompanialCop (CM0010), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by AC0011; findings belong to that rule, not to CM0010.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0010 (the missing-caption check of CompanialCop (CM0010)). Do not copy this exemption to unrelated checks.

## See also

This article takes precedence over `microsoft/knowledge/style/caption-required-on-page-fields.md` where both apply and contradict each other (layer precedence: custom over microsoft).
