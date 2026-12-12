---
bc-version: [all]
domain: style
keywords: [procedure, semicolon, formatting, fc0001]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0011 is disabled

## Description

INNONAV disables CM0011 in its central ruleset. Concern: a trailing semicolon after a procedure. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Procedure must not end with semicolon. Overlaps FC0001." Related rules named in the ruleset: FC0001. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0011, and do not raise an equivalent finding that asks for a trailing semicolon after a procedure, in INNONAV code. The house decision is that this check is not required. Where the concern is still covered, it is covered by FC0001; findings belong to that rule, not to CM0011.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0011 (a trailing semicolon after a procedure). Do not copy this exemption to unrelated checks.
