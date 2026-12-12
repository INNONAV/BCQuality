---
bc-version: [all]
domain: style
keywords: [unused-procedure, global-procedure, dead-code]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0035 is disabled

## Description

INNONAV disables CM0035 in its central ruleset. Concern: unused global procedures (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Unused global procedure. Disabled by default in CompanialCop." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0035, and do not raise an equivalent finding that asks for unused global procedures (CompanialCop), in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0035 (unused global procedures (CompanialCop)). Do not copy this exemption to unrelated checks.
