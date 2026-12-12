---
bc-version: [all]
domain: style
keywords: [if, line-start, formatting]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0018 is disabled

## Description

INNONAV disables AA0018 in its central ruleset. Concern: position of the if keyword. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "The 'if' keyword should always start a line." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0018, and do not raise an equivalent finding that asks for position of the if keyword, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0018 (position of the if keyword). Do not copy this exemption to unrelated checks.
