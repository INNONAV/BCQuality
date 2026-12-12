---
bc-version: [all]
domain: error-handling
keywords: [get, return-value, error-handling, record]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AC0030 is disabled

## Description

INNONAV disables AC0030 in its central ruleset. Concern: using the return value of Get for error handling. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Return value of Get must be used for error handling. (migrated from LC0084)" Related rules named in the ruleset: LC0084. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AC0030, and do not raise an equivalent finding that asks for using the return value of Get for error handling, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AC0030 (using the return value of Get for error handling). Do not copy this exemption to unrelated checks.
