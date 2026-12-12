---
bc-version: [all]
domain: data-modeling
keywords: [flowfield, detection, informational, innocop]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: INN0009 is disabled

## Description

INNONAV disables INN0009 in its central ruleset. Concern: FlowField detection. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "FlowField detection. Informational only." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report INN0009, and do not raise an equivalent finding that asks for FlowField detection, in INNONAV code. The house decision is that this check is not required. The ruleset marks this check as informational or noisy; the code is not considered defective.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy INN0009 (FlowField detection). Do not copy this exemption to unrelated checks.
