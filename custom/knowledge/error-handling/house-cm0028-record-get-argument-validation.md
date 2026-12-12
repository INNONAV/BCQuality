---
bc-version: [all]
domain: error-handling
keywords: [get, argument, validation, pc0013]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0028 is disabled

## Description

INNONAV disables CM0028 in its central ruleset. Concern: validating Record.Get() arguments. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Record.Get() argument validation. Overlaps PC0013." Related rules named in the ruleset: PC0013. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0028, and do not raise an equivalent finding that asks for validating Record.Get() arguments, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0013; findings belong to that rule, not to CM0028.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0028 (validating Record.Get() arguments). Do not copy this exemption to unrelated checks.
