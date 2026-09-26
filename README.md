# ffreitasb.github.io

Personal portfolio site for **Felipe Freitas** - Revenue Architect, Tech Lead, LLM/Agentic Systems Specialist, and CAISR-certified AI Security & Risk practitioner.

**Live:** [ffreitasb.github.io](https://ffreitasb.github.io)

**Last updated:** 2026-09-26

---

## About

The professional portfolio - the link for CVs, LinkedIn, and client correspondence. Built as an "Anti-Portfolio": clinical, controlled, intentionally uncomfortable. Like an internal document that shouldn't be public.

Current content emphasis: governed intelligence platforms and AI datasets, market data engineering, probabilistic S&OP, LLM and agent evaluation, reproducible long-context research, AI security/risk, offline-first FOSS, and hardware-adjacent engineering.

The Project Explorer contains **18 primary cases**. HELIX leads, followed by the original ECHO.2E and its separate Contextual Attractor Study, then ECHO.2E spin-off - Governed Data & Model Adaptation, and f0xtrot-bench. The spin-off presents dataset preparation and planned model adaptation as one project with separate responsibilities. Local inference benchmarking remains a secondary technical note, not a separate platform or an ECHO training result.

**Recruiter Picks** is a seven-case shortlist: HELIX, ECHO spin-off, f0xtrot-bench, Algorithmic S&OP, Leviathan, POSV, and Veredas de Papel. All 18 cases remain searchable in the full collection.

Case files distinguish implemented systems, pending data acceptance, and planned work. ECHO's original 747K-token contextual corpus is not an approved fine-tuning dataset. The spin-off's data pipeline is implemented with acceptance pending; its Model Lab is specified but training has not started. f0xtrot is implemented and pre-pilot, without claims of empirical calibration or model superiority. HELIX remains subject to pre-deployment acceptance gates, and voice-obfuscation effectiveness remains unverified.

Algorithmic S&OP foregrounds the documented SeasonalNaive/raw result: **19.06% mean MAPE** across four annual backtest cutoffs, each forecasting 13 months. MinT reconciliation and the three-month tactical pipeline remain planned. POSV's 3-to-1 data-entry design is a target, not a measured operational outcome. Veredas has implemented Isolation Forest and DBSCAN detectors, with consistent enforcement of its DBSCAN issuer-population guard still pending. MEMETIC is presented as a workflow family; its reported gains belong to a specific modularization comparison, not every later variant.

Part of a two-site ecosystem:

| Site | Energy | Audience |
|------|--------|----------|
| **ffreitasb.github.io** | Composed, layered depth | Recruiters, CTOs, clients |
| **[ffreitasb.cc](https://ffreitasb.cc)** | Tactical TUI, easter eggs | Devs, hackers, curious people |

## Stack

- **Vanilla HTML/CSS/JS** - no frameworks, no build tools, no bundlers
- **Static hosting** on GitHub Pages
- **Zero JavaScript dependencies** - no npm packages or third-party JS; fonts and their stylesheet are loaded from Google Fonts
- **Target load time:** < 400ms

## Commands

- `npm run dev` - serve the static site at `http://localhost:3000/`
- `npm run build` - no-op confirmation; GitHub Pages serves the files directly
- `npm run clean` - remove generated local audit/build leftovers, if any

## Design

**Direction C: "O Anti-Portfolio"**

- **Background:** `#C0BFBC` (heather gray, institutional)
- **Accent:** `#8B1A2B` (oxblood - dark red, almost brown)
- **Display:** Instrument Sans
- **Body:** Inter
- **Mono:** IBM Plex Mono
- **Signature:** Tahoma (meta-info, dates, labels, footer)

## Features

- Per-letter blur-in hero animation
- Custom cursor (oxblood dot + ring)
- 3D tilt on project cards
- Dual-speed marquee skill ticker
- Category color-coding (AI / Data / Hardware / Finance / Infra / Business / Security / Mobile)
- Searchable Project Explorer with recruiter, revenue, data, AI, automation, security, hardware, FOSS, and NDA-safe filters
- Editorial card hierarchy in the full collection; uniform results while searching or filtering
- Expandable case files with problem, system, evidence, and disclosure boundaries
- Larger card and case-file text, keyboard-operable controls, section-aware navigation, and social-image descriptions
- Original ECHO, independent study, and a dedicated Data / Model Lab spin-off with explicit implementation and approval states
- Secondary engineering notes outside the primary project count and filters
- Typing animation with glitch messages
- Hover-reveal one-liners on project cards
- Animated stat counters
- Scroll progress indicator
- Live clock (UTC-3)
- Respects `prefers-reduced-motion`

## Two-Layer Architecture

**Layer 1 (8 seconds):** Professional, readable, fast. Shows immediate competence with subtle "something's off" signals - Gem codenames in the hero, unexpected data points, oxblood accent.

**Layer 2 (for the curious):** HTML source code comments, console.log easter egg, hover-reveal quips on project cards. Rewards those who inspect.

## License

All rights reserved. This is a personal portfolio - not a template. Package metadata is marked `UNLICENSED` to match.
