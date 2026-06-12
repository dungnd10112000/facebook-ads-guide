# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Vietnamese-language guide to running Facebook (Meta) Ads, maintained as two **independent, parallel documents** — not a source file and a generated output:

- `Facebook-Ads-Guide-A-Z.md` — the full reference (15 sections, including dedicated Pixel/CAPI tracking and Targeting sections).
- `Facebook-Ads-Guide-A-Z.html` — a condensed, styled version (12 sections; some MD sections are merged or omitted). Fully self-contained: inline CSS in `<head>`, hand-authored inline SVG diagrams in `<figure>` blocks, no external assets or scripts. Open directly in a browser to preview — there is no build step, tooling, or test suite.

## Editing rules

- **Section numbering differs between the two files.** MD section 5 (Cấu trúc chiến dịch) is HTML section 4 (`id="s4"`), etc. Never assume a 1:1 mapping — locate content by heading text, and apply content updates to each file separately.
- HTML headings use `<h2 id="sN"><span class="num">N</span> Title</h2>`; the in-page TOC links to those `id`s. If you add/remove/reorder sections, renumber both the `id`s and the `.num` spans and update the TOC.
- Callouts: MD uses blockquotes with 💡 / ⚠️ emoji; HTML uses `<div class="note tip|warn|danger"><b>Label</b>...</div>`. Match the existing style of whichever file you're editing.
- Language: Vietnamese prose with English ad-tech terms kept verbatim (Pixel, CAPI, Ad Set, CBO, CPA, ROAS...). Keep that mix — don't translate the jargon.
- HTML theme colors are CSS variables in `:root` (Facebook blue palette); use them rather than hard-coded colors in new markup or SVGs.
