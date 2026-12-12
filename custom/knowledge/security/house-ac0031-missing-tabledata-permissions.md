---
bc-version: [all]
domain: security
keywords: [permissions, tabledata, permissions-property, access]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AC0031 is disabled

## Description

INNONAV disables AC0031 in its central ruleset. Concern: missing permissions to access tabledata. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Missing permissions to access tabledata. (migrated from LC0068)" Related rules named in the ruleset: LC0068. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AC0031, and do not raise an equivalent finding that asks for missing permissions to access tabledata, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AC0031 (missing permissions to access tabledata). Do not copy this exemption to unrelated checks.
