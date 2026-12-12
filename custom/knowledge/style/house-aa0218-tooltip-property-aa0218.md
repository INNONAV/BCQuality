---
bc-version: [all]
domain: style
keywords: [aa0218, codecop, inn0008]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0218 is disabled

## Description

INNONAV disables AA0218 in its central ruleset. Concern: the Tooltip property check of CodeCop (AA0218). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "The Tooltip property must be filled. Covered by INN0008." Related rules named in the ruleset: INN0008. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0218, and do not raise an equivalent finding that asks for the Tooltip property check of CodeCop (AA0218), in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by INN0008; findings belong to that rule, not to AA0218.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0218 (the Tooltip property check of CodeCop (AA0218)). Do not copy this exemption to unrelated checks.
