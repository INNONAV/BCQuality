---
bc-version: [all]
domain: style
keywords: [cognitive-complexity, metric, complexity]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: LC0089 is disabled

## Description

INNONAV disables LC0089 in its central ruleset. Concern: the Cognitive Complexity metric. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Cognitive Complexity metric. Informational, can be noisy." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report LC0089, and do not raise an equivalent finding that asks for the Cognitive Complexity metric, in INNONAV code. The house decision is that this check is not required. The ruleset marks this check as informational or noisy; the code is not considered defective.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy LC0089 (the Cognitive Complexity metric). Do not copy this exemption to unrelated checks.
