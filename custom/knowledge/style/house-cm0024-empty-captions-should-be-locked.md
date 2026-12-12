---
bc-version: [all]
domain: style
keywords: [empty-caption, cm0024, locked-caption, ac0018]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0024 is disabled

## Description

INNONAV disables CM0024 in its central ruleset. Concern: locking empty captions. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Empty captions should be locked. Overlaps AC0018." Related rules named in the ruleset: AC0018. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0024, and do not raise an equivalent finding that asks for locking empty captions, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by AC0018; findings belong to that rule, not to CM0024.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0024 (locking empty captions). Do not copy this exemption to unrelated checks.
