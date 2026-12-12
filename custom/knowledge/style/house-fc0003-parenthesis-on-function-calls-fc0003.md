---
bc-version: [all]
domain: style
keywords: [function-call, parenthesis, formatting]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: FC0003 is disabled

## Description

INNONAV disables FC0003 in its central ruleset. Concern: parentheses on function calls (ALCops FormattingCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Function calls should have parenthesis. (migrated from LC0077)" Related rules named in the ruleset: LC0077. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report FC0003, and do not raise an equivalent finding that asks for parentheses on function calls (ALCops FormattingCop), in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy FC0003 (parentheses on function calls (ALCops FormattingCop)). Do not copy this exemption to unrelated checks.
