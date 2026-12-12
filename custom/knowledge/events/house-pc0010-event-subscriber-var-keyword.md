---
bc-version: [all]
domain: events
keywords: [event-subscriber, var, parameter, mismatch]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: PC0010 is disabled

## Description

INNONAV disables PC0010 in its central ruleset. Concern: var keyword mismatch on event subscribers. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Event subscriber var keyword mismatch. (migrated from LC0065)" Related rules named in the ruleset: LC0065. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report PC0010, and do not raise an equivalent finding that asks for var keyword mismatch on event subscribers, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy PC0010 (var keyword mismatch on event subscribers). Do not copy this exemption to unrelated checks.
