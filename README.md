# Reddit Ads Optimizer – Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Reddit Ads Optimizer – Automations.app cover](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

Audit Reddit Ads, review community and keyword targeting, draft transparent Reddit ad creative, and diagnose Reddit Pixel, Conversions API, attribution, CPA, and budget pacing with nine read-only skills. The pack uses public destinations, redacted exports, or data available in your already authorized tools. It does not connect to an account or publish ads.

## Install

```bash
git clone https://github.com/email-marketing-skills-hub/reddit-ads-optimizer-skills.git
claude --plugin-dir ./reddit-ads-optimizer-skills
```

Try `/reddit-ads-optimizer-skills:reddit-ads-reporting`. Other [Agent Skills](https://agentskills.io/specification) hosts can install the desired `skills/` folders.

## Skills

- [Community and contextual targeting](skills/reddit-ads-community-targeting/SKILL.md): Map Reddit communities, interests and keywords to hypotheses without scraping or inferring personal traits.
- [Disclosure-first paid creative](skills/reddit-ads-paid-creative/SKILL.md): Draft Reddit paid ads and asset briefs with transparent advertiser context.
- [Landing page and funnel review](skills/reddit-ads-landing-page/SKILL.md): Review mobile ad destinations, promise match and conversion friction.
- [Campaign objectives and experiments](skills/reddit-ads-objectives-experiments/SKILL.md): Choose a measurable Reddit Ads objective and draft a one-variable comparison.
- [Reddit Pixel and Conversions API QA](skills/reddit-ads-pixel-capi-qa/SKILL.md): Diagnose browser/server event coverage, deduplication and attribution from supplied evidence.
- [Read-only reporting and attribution](skills/reddit-ads-reporting/SKILL.md): Compare Reddit Ads exports and calculate like-for-like performance and unit economics.
- [Budget, bid and pacing review](skills/reddit-ads-budget-pacing/SKILL.md): Review Reddit Ads delivery and marginal efficiency without changing spend.
- [Ads policy, transparency and non-spam](skills/reddit-ads-ads-policy/SKILL.md): Review Reddit paid ad copy, claims, audience context and disclosures against official policy.
- [Prioritized optimization plan](skills/reddit-ads-action-plan/SKILL.md): Turn Reddit Ads evidence into a prioritized human-reviewed action plan.

## Try it

> Compare two complete weeks of Reddit Ads reporting. Explain the CPA change, distinguish targeting from measurement problems, and propose three actions. Do not change my account.

[Worked example](examples/worked-review.md) · [Official Reddit documentation](references/reddit-ads-sources.md)

Independent; not affiliated with or endorsed by Reddit.
