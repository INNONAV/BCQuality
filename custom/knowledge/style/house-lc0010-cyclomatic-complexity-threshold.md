---
bc-version: [all]
domain: style
keywords: [cyclomatic-complexity, threshold, complexity]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: LC0010 is disabled

## Description

INNONAV disables LC0010 in its central ruleset. Concern: the Cyclomatic Complexity threshold. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Cyclomatic Complexity threshold. (split from old LC0010)" This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report LC0010, and do not raise an equivalent finding that asks for the Cyclomatic Complexity threshold, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy LC0010 (the Cyclomatic Complexity threshold). Do not copy this exemption to unrelated checks.
