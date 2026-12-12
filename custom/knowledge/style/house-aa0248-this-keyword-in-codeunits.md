---
bc-version: [all]
domain: style
keywords: [this, self-reference, codeunit, cm0040]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0248 is disabled

## Description

INNONAV disables AA0248 in its central ruleset. Concern: the this keyword for codeunit self-reference. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Use the this keyword for codeunit self-reference. Overlaps CM0040." Related rules named in the ruleset: CM0040. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0248, and do not raise an equivalent finding that asks for the this keyword for codeunit self-reference, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by CM0040; findings belong to that rule, not to AA0248.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0248 (the this keyword for codeunit self-reference). Do not copy this exemption to unrelated checks.
