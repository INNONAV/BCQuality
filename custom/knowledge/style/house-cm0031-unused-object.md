---
bc-version: [all]
domain: style
keywords: [unused-object, dead-code, object]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0031 is disabled

## Description

INNONAV disables CM0031 in its central ruleset. Concern: unused objects (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Unused object. Disabled by default in CompanialCop." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0031, and do not raise an equivalent finding that asks for unused objects (CompanialCop), in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0031 (unused objects (CompanialCop)). Do not copy this exemption to unrelated checks.
