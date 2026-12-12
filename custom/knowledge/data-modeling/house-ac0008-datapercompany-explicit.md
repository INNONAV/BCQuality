---
bc-version: [all]
domain: data-modeling
keywords: [datapercompany, table-property, explicit]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AC0008 is disabled

## Description

INNONAV disables AC0008 in its central ruleset. Concern: an explicit DataPerCompany property. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "DataPerCompany must be explicitly set. Disabled by default. (migrated from LC0007)" Related rules named in the ruleset: LC0007. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AC0008, and do not raise an equivalent finding that asks for an explicit DataPerCompany property, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AC0008 (an explicit DataPerCompany property). Do not copy this exemption to unrelated checks.
