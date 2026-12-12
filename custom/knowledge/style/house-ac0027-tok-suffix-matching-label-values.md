---
bc-version: [all]
domain: style
keywords: [tok-suffix, label-value, naming, ac0027]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AC0027 is disabled

## Description

INNONAV disables AC0027 in its central ruleset. Concern: the Tok suffix for matching label values. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Tok suffix for matching label values. (migrated from LC0055)" Related rules named in the ruleset: LC0055. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AC0027, and do not raise an equivalent finding that asks for the Tok suffix for matching label values, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AC0027 (the Tok suffix for matching label values). Do not copy this exemption to unrelated checks.
