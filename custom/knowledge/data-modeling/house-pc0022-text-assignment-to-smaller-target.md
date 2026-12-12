---
bc-version: [all]
domain: data-modeling
keywords: [text, assignment, field-length, truncation]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: PC0022 is disabled

## Description

INNONAV disables PC0022 in its central ruleset. Concern: assigning a text to a smaller target. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Do not assign a text to a target with smaller size. (migrated from LC0051)" Related rules named in the ruleset: LC0051. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report PC0022, and do not raise an equivalent finding that asks for assigning a text to a smaller target, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy PC0022 (assigning a text to a smaller target). Do not copy this exemption to unrelated checks.
