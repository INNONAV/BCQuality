---
bc-version: [all]
domain: style
keywords: [access, property, explicit, cm0018]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: PC0006 is disabled

## Description

INNONAV disables PC0006 in its central ruleset. Concern: an explicit Access property. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Access property should be explicitly set. (migrated from LC0011)" Related rules named in the ruleset: LC0011. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report PC0006, and do not raise an equivalent finding that asks for an explicit Access property, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy PC0006 (an explicit Access property). Do not copy this exemption to unrelated checks.
