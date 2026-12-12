---
bc-version: [all]
domain: style
keywords: [begin-end, compound-statement, single-statement, inn0003]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: AA0005 is disabled

## Description

INNONAV disables AA0005 in its central ruleset. Concern: BEGIN..END around single statements. The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Only use BEGIN..END to enclose compound statements. Disabled in favor of INN0003." INNOCop rule INN0003 ("Always use BEGIN..END blocks", enabled in `InnoNavCore.ruleset.json`) demands the opposite of AA0005 and is the house rule. This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Follow INN0003: every statement body is enclosed in `begin..end`, including a single statement. Do not report AA0005 and do not recommend removing `begin..end` around a single statement. Any other guidance, in any layer, that asks for the opposite is overridden for INNONAV code.

## Anti Pattern

Reporting a `begin..end` block around a single statement as a defect, or suggesting its removal, in a project that uses the INNONAV rulesets.
