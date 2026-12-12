---
bc-version: [all]
domain: style
keywords: [strsubstno, format-string, format-label, text-constant]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0217 is disabled

## Description

INNONAV disables AA0217 in its central ruleset. Concern: a label or text constant as StrSubstNo format string. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Use a text constant or label for format string in StrSubstNo." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0217, and do not raise an equivalent finding that asks for a label or text constant as StrSubstNo format string, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0217 (a label or text constant as StrSubstNo format string). Do not copy this exemption to unrelated checks.
