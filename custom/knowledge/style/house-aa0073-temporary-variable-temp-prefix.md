---
bc-version: [all]
domain: style
keywords: [temporary, temp-prefix, variable-naming, record]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0073 is disabled

## Description

INNONAV disables AA0073 in its central ruleset. Concern: Temp prefix on temporary variables. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "The name of temporary variable must be prefixed with Temp." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0073, and do not raise an equivalent finding that asks for Temp prefix on temporary variables, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0073 (Temp prefix on temporary variables). Do not copy this exemption to unrelated checks.

## See also

This article takes precedence over `microsoft/knowledge/style/temporary-variable-temp-prefix.md` where both apply and contradict each other (layer precedence: custom over microsoft).
