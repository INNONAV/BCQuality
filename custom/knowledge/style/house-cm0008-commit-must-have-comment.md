---
bc-version: [all]
domain: style
keywords: [commit, comment, dc0001]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0008 is disabled

## Description

INNONAV disables CM0008 in its central ruleset. Concern: a comment on every Commit(). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Commit() must have a comment. Overlaps DC0001." Related rules named in the ruleset: DC0001. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0008, and do not raise an equivalent finding that asks for a comment on every Commit(), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by DC0001; findings belong to that rule, not to CM0008.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0008 (a comment on every Commit()). Do not copy this exemption to unrelated checks.
