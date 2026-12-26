<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" width="100%" alt="Cheikh Moustaph, AI Systems & Automation Engineer. Tangled lines resolve into ordered ones.">
</picture>
</p>

I build AI systems and automation tools, and publish the ones other developers can use. I work independently from Mauritania, in English and Arabic.

My current focus is agent workflows that people can inspect, automation that keeps running when a source fails, and developer tools that work locally before they need a cloud account.

[Website](https://cheikhmoustaph.com) &nbsp;·&nbsp; [Start a project](https://www.cheikhmoustaph.com/en#contact) &nbsp;·&nbsp; [X](https://x.com/ch_ei_kh)

## Featured: CM Opportunity Radar

<p>
<a href="https://github.com/cheikhMoustaph/cm-opportunity-radar">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/radar-dark.svg">
    <img src="./assets/radar-light.svg" width="100%" alt="CM Opportunity Radar, v0.1.0, MIT license. A radar plot of the eight bundled opportunities: direction is category, and closer to the centre means a higher priority score.">
  </picture>
</a>
</p>

A local-first tracker for AI credits, GPU access, grants, hackathons and open-source projects. It collects from a reviewed directory, GitHub, RSS and Hacker News, separates source-verified listings from unconfirmed leads, and scores each one by category, evidence and deadline.

It runs on Python 3.11+ and SQLite, with no packages to install and no account or API key.

```sh
git clone https://github.com/cheikhMoustaph/cm-opportunity-radar.git
cd cm-opportunity-radar
python -m radar
```

**Tested for v0.1.0:** 33 offline tests, a Chromium browser run, and a Docker restart and restore check. Live Exa search, Telegram delivery and n8n execution have not been validated yet. The [test report](https://github.com/cheikhMoustaph/cm-opportunity-radar/blob/main/TEST-REPORT.md) lists what was and wasn't covered.

[![Release checks](https://github.com/cheikhMoustaph/cm-opportunity-radar/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/cheikhMoustaph/cm-opportunity-radar/actions/workflows/ci.yml)

[Repository](https://github.com/cheikhMoustaph/cm-opportunity-radar) &nbsp;·&nbsp; [v0.1.0 release](https://github.com/cheikhMoustaph/cm-opportunity-radar/releases/tag/v0.1.0) &nbsp;·&nbsp; [Roadmap](https://github.com/cheikhMoustaph/cm-opportunity-radar/blob/main/ROADMAP.md)

## Also building

**[CM Agent Cost Calculator](https://github.com/cheikhMoustaph/Agent-Cost-Metrics)** estimates what LLM calls, multi-agent loops and automation workflows will cost before you ship them. It runs in the browser in English, Arabic and French, with 42 passing tests. [Open the app](https://cm-agent-cost-calculator.vercel.app)

**[ClientFlow AI](https://github.com/cheikhMoustaph/clientflow-ai-demo)** is an interactive demo of a customer operations platform: triage, SLA tracking, agent review and audit log. The company, data and AI responses are simulated. [Open the demo](https://clientflow-ai-demo.vercel.app)

## Tools I work with

| Area | Tools |
| :-- | :-- |
| **Languages** | Python, TypeScript, SQL |
| **Web** | React, Next.js, Vite, Tailwind CSS |
| **Data and automation** | SQLite, Prisma, Supabase, n8n |
| **Testing and delivery** | unittest, Vitest, Playwright, Docker, GitHub Actions, Vercel |

## Work with me on open source

CM Opportunity Radar is open to contributions. These would help most:

- **A new collector** for an official API or feed, with an offline test
- **Better date and language parsing**, with real examples of what it gets wrong
- **Accessible localization** of the dashboard

Start with the [contributing guide](https://github.com/cheikhMoustaph/cm-opportunity-radar/blob/main/CONTRIBUTING.md) or [open an issue](https://github.com/cheikhMoustaph/cm-opportunity-radar/issues/new/choose).

<sub>On 26 December 2026: 78 contributions in the past year and 1 tagged release.</sub>
