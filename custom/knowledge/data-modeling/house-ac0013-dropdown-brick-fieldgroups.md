---
bc-version: [all]
domain: data-modeling
keywords: [fieldgroups, dropdown, brick, table]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AC0013 is disabled

## Description

INNONAV disables AC0013 in its central ruleset. Concern: DropDown and Brick fieldgroups. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "DropDown and Brick fieldgroups must be defined. Disabled by default. (migrated from LC0023)" Related rules named in the ruleset: LC0023. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AC0013, and do not raise an equivalent finding that asks for DropDown and Brick fieldgroups, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AC0013 (DropDown and Brick fieldgroups). Do not copy this exemption to unrelated checks.
