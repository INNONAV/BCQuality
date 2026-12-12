---
bc-version: [all]
domain: style
keywords: [option, enum, data-type, lc0088]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0029 is disabled

## Description

INNONAV disables CM0029 in its central ruleset. Concern: the Option data type. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Option data type not allowed. Overlaps LC0088." Related rules named in the ruleset: LC0088. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0029, and do not raise an equivalent finding that asks for the Option data type, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by LC0088; findings belong to that rule, not to CM0029.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0029 (the Option data type). Do not copy this exemption to unrelated checks.

## See also

This article takes precedence over `microsoft/knowledge/style/fixed-choice-set-must-use-enum-not-integer.md` where both apply and contradict each other (layer precedence: custom over microsoft).
