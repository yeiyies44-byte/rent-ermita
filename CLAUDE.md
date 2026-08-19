# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file static web app (`index.html`) — a live "expediente" (case file) tracking apartment-rental candidates for Yei & Fang, who are looking for a shared place walkable from Metro Ermita / General Anaya to CENART in Mexico City. There is no build system, no package manager, no server, and no tests. The entire app — HTML, CSS (in a `<style>` block), and JS (in a `<script>` block) — lives in this one file. Open it directly in a browser to view/run it; there is nothing to compile or install.

## Repo content and conventions

- The repo contains exactly `index.html`, no other source files, config, or tooling. Every commit in history touches only this file.
- Commit messages are short, in Spanish, and describe the *data* change being made (e.g. "Rafa Patria respondio, Gerardo aun sin llamar", "Agrega Castor 43 (Prados de Coyoacan)"), not code refactors. Most edits to this repo are updates to the `listings` array (new candidate, price/contact change, verification note) rather than feature work — match that style when making similar edits.
- All user-facing text is in Spanish (Mexico City context/slang, e.g. colonia names, "caminable", "sin contactar"). Keep new UI text and data notes in Spanish.

## Architecture

Everything happens client-side in the inline `<script>` at the bottom of `index.html`:

- **`listings`** — an array of candidate-listing objects (title, platform, link, price, colonia, capacity, walkability, contract/landlord/deposit risk flags, contact status/notes, free-text `notas`). This is the primary dataset humans (or an automated research routine) edit day to day.
- **`sources`** — an array describing which real-estate platforms were checked and their access status (`used` / `blocked` / `manual`), rendered as the toggle list at the bottom of the page.
- **`scoreListing(l)`** — the scoring rubric, driven entirely by the risk/quality fields on a listing: contract confirmed/verbal (+3/-3), landlord doesn't live on-site (+2/-2), no deposit before an in-person visit (+1/-5 if required), walkable to CENART (+2/-2), price relative to the $4,000/person cap. Produces a numeric `score` and a `tier` (`alta` ≥5, `riesgo` ≤0, else `media`). This mirrors the rubric documented in the page footer — if you change the scoring logic, update the footer text (`.raised footer`) to match.
- **`render()`** — recomputes scores, applies the active filter (`todos`/`alta`/`media`/`riesgo`), search term, and sort (`score` or `price`), and re-renders the `#list` DOM from `listings`. Priority listings (`prioridad: true`) always sort first.
- **Suggestion box** (`#sgSubmit` handler + `findDuplicate`/`getPending`/`savePending`) — a no-backend "suggest a listing" form. It checks the pasted link/title against both `listings` and a `localStorage`-persisted pending list (key `rentaErmitaSugerencias`) to catch duplicates, then builds a copy-paste WhatsApp message. Nothing is sent anywhere automatically; it only prepares text and stores suggestions locally in the visitor's browser.
- Theming is CSS custom properties on `:root`, with overrides for `prefers-color-scheme: dark` and explicit `[data-theme="dark"]`/`[data-theme="light"]` attribute selectors — all three must stay in sync when adding a new color token.

## Domain rules worth knowing before editing listing data

- Combined budget is $8,000 MXN/month ($4,000 MXN per person); this is a hard filter (`BUDGET_TOTAL` constant), while walking distance to CENART is informational only and no longer auto-disqualifies a candidate.
- Listings must be verified against a real, specific link (and cross-checked on a map for actual walking/transit distance) before being added or having their data changed — the commit history and footer notes repeatedly stress not inventing or assuming price/location data from search-result summaries alone.
- When a listing's real status changes (contacted, responded, discarded, address correction, link broken, etc.), reflect it via `contactoEstado`/`contactoFecha`/`contactoNota`/`notas` on that object rather than deleting history — prior notes are kept as a dated audit trail inside `notas` and the footer `<p>` elements.
