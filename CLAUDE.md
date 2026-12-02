# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio for Sarath Chandra Janapati (AI Engineer, Hyderabad). It is a single static page with no build step, no package manager and no tests. Remote: `https://github.com/Sarathchandra-Janapati/portfolio.git` (branch `main`).

- `index.html`: the whole site. Inline `<style>`, an SVG icon sprite (`<symbol id="i-*">`), the markup, and one inline `<script>` IIFE.
- `profile.jpg`: the round avatar in the header.
- `sarath.pdf`: the resume (AI Engineer version). It's linked from the header, the Connect popover and the contact section. To update it, copy the new PDF over this file.

## Architecture

The page is deliberately short, about 2.5 screens on desktop. The user asked for precise content over long scrolling, so keep it compact.

1. **Hero**: the pitch and stats on the left, and the **agent console** (`#agent`) on the right.
2. **`#work`**: one section with clip-path tabs that switch between the Experience, Projects and Research panels (`role=tabpanel`, toggled with `hidden`), followed by a one-row stack strip.
3. **`#contact`**: a dark ink band with a copy-email button and links.

**Agent console.** This is a scripted, client-side demo of an agent pipeline; no LLM is called, and the page says so.
- Flow: `route(text)` does keyword-scored intent routing, with confidence derived from the score. An `INJECTION` regex runs first and blocks the request at the guardrails step. If no intent scores, it falls back to `FALLBACK` (a clarify prompt).
- Each entry in `INTENTS` has `q` (the chip label), `keys` (routing keywords), `steps` (`[kind, detail, note, ms]`, where kind is `tool`, `retrieve` or `guard`) and `answer` (HTML).
- `run()` lights up the graph nodes (input → router → tools → guardrails → answer), appends trace rows, streams the plain-text answer, then swaps in the HTML version and shows latency and token numbers.
- A newer run cancels an older one through `runId`.
- The console auto-runs "Who is Sarath?" the first time it scrolls into view.
- Links inside answers can use `data-goto="<tab>"` (switch a work tab), `data-q="<intent>"` (run another intent) or `data-copy-email`.
- To add a topic, add an entry to `INTENTS`. Its chip is generated automatically.

**Design rules** (from the folio-house README guidelines):
- Paper and ink palette with one signal colour (`--signal` orange), plus a dark console token set (`--c-*`). Fonts: Instrument Serif for display, Geist for body text, Geist Mono for code-like text.
- Motion stays under 300 ms using `--ease-out`, with exits faster than entrances.
- Add `.pressable` to anything clickable to get `scale(.97)` press feedback.
- Hover styles must sit inside `(hover: hover) and (pointer: fine)`.
- Any new motion needs a matching override in the `prefers-reduced-motion` block.
- Other interaction patterns: origin-aware popover (`#connect-menu`), clip-path tab indicator whose colour comes from `data-color`, blurred `.morph` label swap on the copy-email buttons, and `toast()`.
- A single delegated `document` click handler covers `[data-copy-email]`, `[data-goto]` and closing the popover when you click outside it.

## Key Decisions & Conventions

- The page is one self-contained HTML file. The only external resource is Google Fonts.
- Content comes from the resume and the public GitHub repos. Forks (yolov5, TwitterSemtimentAnalysis, My-oops-knowledge), Jaideep-Portfolio and Bitcoin-Price-Prediction are deliberately left out. "Automation Agent" and "Book RAG Q&A" have no public repo, so their cards have no link.
- The phone number is deliberately left off the site; the agent's `contact` intent says it is "withheld by policy".
- **Facts that appear in several places:**
  - The email is in the `EMAIL` constant, the contact button and the `contact` intent's answer.
  - The LinkedIn URL (`linkedin.com/in/sarathchandra-janapati/`, matching the resume) is in the popover, the contact section and the `contact` intent.
  - Headline numbers (2+ yrs, 3 products, −35%, 98.5%, 84.12%) appear in the hero stats, the agent answers, the project cards and the Research panel.
- Commit messages are short, lowercase and imperative.

## Commands & Setup Notes

- Preview: open `index.html` directly, or run `python -m http.server` and visit `http://localhost:8000`.
- Visual check: Python Playwright with `channel="msedge"` works on this machine (Chrome isn't installed). To wait for the agent to finish, check that `#agent[data-busy=false]` is set and `#answer` has text.

## Current State

- Version 3 of the site: compact light paper design with the agent console. It is not yet committed.
- The repo has no deployment config, so confirm how the site is hosted before assuming anything about deploys.

## Pending Tasks

- None recorded.

## Known Issues & Fixes

- The agent graph's connector lines are 1px, so in downscaled screenshots the orange "on" state can look grey. Check `.edge.on` in the DOM rather than trusting the screenshot.
