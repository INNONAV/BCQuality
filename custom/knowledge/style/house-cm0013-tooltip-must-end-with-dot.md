---
bc-version: [all]
domain: style
keywords: [cm0013, closing-dot, ac0014]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0013 is disabled

## Description

INNONAV disables CM0013 in its central ruleset. Concern: a closing dot on ToolTip text. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "ToolTip must end with a dot. Overlaps AC0014." Related rules named in the ruleset: AC0014. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0013, and do not raise an equivalent finding that asks for a closing dot on ToolTip text, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by AC0014; findings belong to that rule, not to CM0013.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0013 (a closing dot on ToolTip text). Do not copy this exemption to unrelated checks.
