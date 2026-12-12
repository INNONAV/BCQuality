---
bc-version: [all]
domain: style
keywords: [boolean-literal, lowercase, casing, keyword]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0241 is disabled

## Description

INNONAV disables AA0241 in its central ruleset. Concern: lowercase spelling of the True and False keywords. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "You must use all lowercase letters for reserved keyword 'True'/'False'." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0241, and do not raise an equivalent finding that asks for lowercase spelling of the True and False keywords, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0241 (lowercase spelling of the True and False keywords). Do not copy this exemption to unrelated checks.
