# Novice Trade

A trade-plan calculator for beginners, available in three languages — French,
Hebrew (right-to-left) and English. The user enters the market levels and the
current price, and the tool builds a complete, risk-limited plan for a buy or a
sell, with a clear decision and plain-language explanations.

> Educational tool only: not investment advice.

## Features

- **Buy and sell plans** with a symmetric mirror mode, including the effect of fees.
- **Risk-first approach**: the planned loss is always capped relative to the user's capital.
- **Clear decision output**, with warnings for inconsistent or risky inputs.
- **Trade journal** stored in the browser, with the total risk across open plans.
- **Illustrated step-by-step guide** with checklists, sources and short videos.
- **Privacy by design**: everything runs in the browser, with no account, no tracking
  and no data server.
- **Responsive and accessible** on mobile and desktop.

## Three languages

| Language | Direction | Notes |
|---|---|---|
| French | LTR | Reference language |
| English | LTR | Full translation |
| Hebrew | **RTL** | Mirrored layout and a dedicated proofreading page |

Automated tests check that every text key exists in all three dictionaries with
matching parameters, and that no raw key ever shows on screen.

## Tech stack

Plain HTML, CSS and JavaScript (no framework, no back end), browser storage,
Playwright (end-to-end tests), Docker, nginx (unprivileged image), Apache reverse proxy,
HTTPS with automatic certificate renewal, Cloudflare, pnpm.

## Highlights

- **233 automated end-to-end tests, all passing** (re-run for this showcase). They cover
  hand-checked calculation examples, cross-checks against an independently written
  calculation, buy/sell symmetry, the three languages, the guide and mobile behaviour.
- **Security-minded hosting**: unprivileged container, bound to the local interface only,
  security headers.
- **Real internationalisation**, including right-to-left Hebrew, not just translated strings.
- **Zero-dependency front end**: fast, simple to maintain, and nothing to patch.
- **AI-generated illustrations**, disclosed as such.

## Live demo

The application is online: <https://novicetrade.app/>

## Screenshots

Captures of the live app, with example figures (French, English, Hebrew right-to-left, and mobile):

| Buy plan (FR) | Sell plan (FR) |
|---|---|
| ![Buy plan](screenshots/01-plan-achat-fr.png) | ![Sell plan](screenshots/02-plan-vente-fr.png) |

| Hebrew (RTL) | English |
|---|---|
| ![Hebrew](screenshots/01-plan-achat-he.png) | ![English](screenshots/01-plan-achat-en.png) |

| Beginner's guide | Mobile (Hebrew) |
|---|---|
| ![Guide](screenshots/03-guide-fr.png) | ![Mobile](screenshots/04-mobile-he.png) |

All screenshots are in the [`screenshots/`](screenshots/) folder.

## Private repository – demo on request

The source code of this project is kept in a **private repository**. A live
walkthrough or a demo is available on request — contact me through my GitHub profile.

## License

Copyright (c) 2026 sabrina-fullstack. **All rights reserved.**

No permission is granted to use, copy, modify, merge, publish, distribute,
sublicense or sell any part of this repository without prior written consent
from the copyright holder.
