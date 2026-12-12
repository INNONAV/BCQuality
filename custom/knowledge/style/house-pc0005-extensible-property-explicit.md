---
bc-version: [all]
domain: style
keywords: [extensible, property, explicit, cm0018]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: PC0005 is disabled

## Description

INNONAV disables PC0005 in its central ruleset. Concern: an explicit Extensible property. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Extensible property should be explicitly set. (migrated from LC0034)" Related rules named in the ruleset: LC0034. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report PC0005, and do not raise an equivalent finding that asks for an explicit Extensible property, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy PC0005 (an explicit Extensible property). Do not copy this exemption to unrelated checks.
