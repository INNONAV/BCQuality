---
bc-version: [all]
domain: performance
keywords: [temporary, table-trigger, record, pc0027]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0039 is disabled

## Description

INNONAV disables CM0039 in its central ruleset. Concern: temporary records triggering table triggers. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Temp records should not trigger table triggers. Overlaps PC0027." Related rules named in the ruleset: PC0027. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0039, and do not raise an equivalent finding that asks for temporary records triggering table triggers, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by PC0027; findings belong to that rule, not to CM0039.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0039 (temporary records triggering table triggers). Do not copy this exemption to unrelated checks.
