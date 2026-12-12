---
bc-version: [all]
domain: style
keywords: [label-placeholder, placeholder-comment, aa0470, comment]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0470 is disabled

## Description

INNONAV disables AA0470 in its central ruleset. Concern: comments on labels with placeholders. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Variable with placeholders should have a comment explaining their content." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0470, and do not raise an equivalent finding that asks for comments on labels with placeholders, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0470 (comments on labels with placeholders). Do not copy this exemption to unrelated checks.

## See also

This article takes precedence over `microsoft/knowledge/style/label-comment-explains-placeholders.md` where both apply and contradict each other (layer precedence: custom over microsoft).
