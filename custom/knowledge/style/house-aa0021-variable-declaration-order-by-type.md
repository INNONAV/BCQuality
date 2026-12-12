---
bc-version: [all]
domain: style
keywords: [variable-declaration, ordering, type, var-section]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0021 is disabled

## Description

INNONAV disables AA0021 in its central ruleset. Concern: ordering of variable declarations by type. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Variable declarations should be ordered by type." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0021, and do not raise an equivalent finding that asks for ordering of variable declarations by type, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0021 (ordering of variable declarations by type). Do not copy this exemption to unrelated checks.
