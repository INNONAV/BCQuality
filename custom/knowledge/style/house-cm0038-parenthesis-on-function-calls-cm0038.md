---
bc-version: [all]
domain: style
keywords: [function-call, parenthesis, formatting, fc0003]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0038 is disabled

## Description

INNONAV disables CM0038 in its central ruleset. Concern: parentheses on function calls (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Parenthesis on function calls. Overlaps FC0003." Related rules named in the ruleset: FC0003. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0038, and do not raise an equivalent finding that asks for parentheses on function calls (CompanialCop), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by FC0003; findings belong to that rule, not to CM0038.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0038 (parentheses on function calls (CompanialCop)). Do not copy this exemption to unrelated checks.
