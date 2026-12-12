---
bc-version: [all]
domain: style
keywords: [cyclomatic-complexity, metric, complexity]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: LC0009 is disabled

## Description

INNONAV disables LC0009 in its central ruleset. Concern: the Cyclomatic Complexity metric. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Cyclomatic Complexity metric. Informational. (split from old LC0009)" This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report LC0009, and do not raise an equivalent finding that asks for the Cyclomatic Complexity metric, in INNONAV code. The house decision is that this check is not required. The ruleset marks this check as informational or noisy; the code is not considered defective.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy LC0009 (the Cyclomatic Complexity metric). Do not copy this exemption to unrelated checks.
