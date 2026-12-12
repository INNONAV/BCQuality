---
bc-version: [all]
domain: style
keywords: [locked-label, tok-suffix, naming, ac0021]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AC0021 is disabled

## Description

INNONAV disables AC0021 in its central ruleset. Concern: the Tok suffix on locked labels. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Locked Label must have a suffix Tok. Disabled by default. (migrated from LC0047)" Related rules named in the ruleset: LC0047. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report AC0021, and do not raise an equivalent finding that asks for the Tok suffix on locked labels, in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy AC0021 (the Tok suffix on locked labels). Do not copy this exemption to unrelated checks.
