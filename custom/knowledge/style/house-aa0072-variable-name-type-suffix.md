---
bc-version: [all]
domain: style
keywords: [variable-naming, suffix, parameter, type-name]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0072 is disabled

## Description

INNONAV disables AA0072 in its central ruleset. Concern: type or object name suffix on variable and parameter names. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "The name of variables and parameters must be suffixed with the type or object name." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0072, and do not raise an equivalent finding that asks for type or object name suffix on variable and parameter names, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0072 (type or object name suffix on variable and parameter names). Do not copy this exemption to unrelated checks.
