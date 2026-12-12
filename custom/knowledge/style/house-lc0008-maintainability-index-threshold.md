---
bc-version: [all]
domain: style
keywords: [maintainability-index, threshold, complexity]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: LC0008 is disabled

## Description

INNONAV disables LC0008 in its central ruleset. Concern: the Maintainability Index threshold. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Maintainability Index threshold. (split from old LC0010)" This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report LC0008, and do not raise an equivalent finding that asks for the Maintainability Index threshold, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy LC0008 (the Maintainability Index threshold). Do not copy this exemption to unrelated checks.
