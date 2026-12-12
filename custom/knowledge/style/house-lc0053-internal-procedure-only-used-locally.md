---
bc-version: [all]
domain: style
keywords: [internal, procedure, local, access]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: LC0053 is disabled

## Description

INNONAV disables LC0053 in its central ruleset. Concern: internal procedures used only in their declaring object. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Internal procedure only used in declaring object. Consider making it local." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report LC0053, and do not raise an equivalent finding that asks for internal procedures used only in their declaring object, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy LC0053 (internal procedures used only in their declaring object). Do not copy this exemption to unrelated checks.
