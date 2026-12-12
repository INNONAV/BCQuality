---
bc-version: [all]
domain: appsource
keywords: [affix, prefix, suffix, appsourcecop]
technologies: [al]
countries: [w1]
application-area: [all]
---

# House decision: CM0023 is disabled

## Description

INNONAV disables CM0023 in its central ruleset. Concern: mandatory affixes (CompanialCop). The central ruleset INNONAV/ALRulesets (`InnoNavBase.ruleset.json`) sets it to action `None`; the stated reason is: "Mandatory affixes. Depends on AppSourceCop.json config." This article records the decision so that reviewers and authoring agents see it without reading the ruleset. The ruleset remains the source of truth.

## Best Practice

Do not report CM0023, and do not raise an equivalent finding that asks for mandatory affixes (CompanialCop), in INNONAV code. The house decision is that this check is not required.

## Anti Pattern

Reporting a finding, or proposing a change, solely because the code does not satisfy CM0023 (mandatory affixes (CompanialCop)). Do not copy this exemption to unrelated checks.
