---
bc-version: [all]
domain: style
keywords: [ordering, global-variable, trigger, method]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0014 is disabled

## Description

INNONAV disables CM0014 in its central ruleset. Concern: the position of global variables, triggers and methods. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Position for global variables, triggers and methods. Can be noisy." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0014, and do not raise an equivalent finding that asks for the position of global variables, triggers and methods, in INNONAV code. The house decision is that this check is not required. The ruleset marks this check as informational or noisy; the code is not considered defective.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0014 (the position of global variables, triggers and methods). Do not copy this exemption to unrelated checks.
