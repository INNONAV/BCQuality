---
bc-version: [all]
domain: data-modeling
keywords: [table-key, filter, setrange, key]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0210 is disabled

## Description

INNONAV disables AA0210 in its central ruleset. Concern: a table key for every filtered field. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "The table does not contain a key with the field." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AA0210, and do not raise an equivalent finding that asks for a table key for every filtered field, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AA0210 (a table key for every filtered field). Do not copy this exemption to unrelated checks.
