---
bc-version: [all]
domain: style
keywords: [access, extensible, property, pc0005]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0018 is disabled

## Description

INNONAV disables CM0018 in its central ruleset. Concern: Access and Extensible properties (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Access/Extensible properties. Overlaps PC0005/PC0006." Related rules named in the ruleset: PC0005, PC0006. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0018, and do not raise an equivalent finding that asks for Access and Extensible properties (CompanialCop), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0005, PC0006; findings belong to that rule, not to CM0018.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0018 (Access and Extensible properties (CompanialCop)). Do not copy this exemption to unrelated checks.
