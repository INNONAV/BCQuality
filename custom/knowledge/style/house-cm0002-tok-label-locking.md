---
bc-version: [all]
domain: style
keywords: [tok-label, tok, locked-label, cm0002]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0002 is disabled

## Description

INNONAV disables CM0002 in its central ruleset. Concern: Tok label locking. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Tok label locking. Overlaps AC0020/AC0021." Related rules named in the ruleset: AC0020, AC0021. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0002, and do not raise an equivalent finding that asks for Tok label locking, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by AC0020, AC0021; findings belong to that rule, not to CM0002.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0002 (Tok label locking). Do not copy this exemption to unrelated checks.
