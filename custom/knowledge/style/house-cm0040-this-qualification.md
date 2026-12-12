---
bc-version: [all]
domain: style
keywords: [this, qualification, codeunit, aa0248]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0040 is disabled

## Description

INNONAV disables CM0040 in its central ruleset. Concern: the this qualification. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Add 'this' qualification. Overlaps AA0248." Related rules named in the ruleset: AA0248. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0040, and do not raise an equivalent finding that asks for the this qualification, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by AA0248; findings belong to that rule, not to CM0040.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0040 (the this qualification). Do not copy this exemption to unrelated checks.
