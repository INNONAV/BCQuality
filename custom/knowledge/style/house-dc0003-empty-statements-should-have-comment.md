---
bc-version: [all]
domain: style
keywords: [empty-statement, comment, documentation]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: DC0003 is disabled

## Description

INNONAV disables DC0003 in its central ruleset. Concern: a comment on empty statements. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Empty statements should have a comment. (migrated from LC0069)" Related rules named in the ruleset: LC0069. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report DC0003, and do not raise an equivalent finding that asks for a comment on empty statements, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy DC0003 (a comment on empty statements). Do not copy this exemption to unrelated checks.
