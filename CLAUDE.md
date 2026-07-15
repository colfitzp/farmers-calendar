# Farmer's Calendar

## Team AgriCode

A desktop application providing farmers with month-by-month seasonal guidance, government regulatory compliance tracking, personal event management, documentation deadline alerts, market price monitoring, and a work log — all in one offline-capable tool.

## Problem Statement

Farmers must juggle seasonal fieldwork timing, livestock management cycles, government-mandated regulatory windows (slurry spreading, hedge cutting), compliance documentation deadlines (livestock tracing, tax returns, subsidy applications), and volatile input/output prices — currently tracked across paper diaries, memory, and disconnected spreadsheets. Missing a regulatory window means fines; missing a market signal means lost income.

## Solution

A single self-contained application that combines:

1. **Seasonal Task Calendar** — 12 months of prioritised farming advice for crops, livestock, and land management with tick-off completion tracking
2. **Regulation Windows** — real-time OPEN/CLOSED indicators for NVZ slurry spreading, hedge cutting (bird nesting), moorland burning, stubble burning, deer seasons, and pesticide buffer zones
3. **Personal Events** — farmer-entered appointments for animal testing, livestock sales, contractor visits, vet calls, and admin tasks
4. **Documentation Tracker** — countdown deadlines for BPS applications, cattle tracing (CTS), sheep/goat inventory, self-assessment tax, VAT returns, SFI evidence, Red Tractor audits, and EID tagging compliance
5. **Price Alerts** — market snapshot for finished cattle, lamb, feed wheat, red diesel, fertiliser (AN), and GBP/EUR exchange with configurable alert thresholds and trend indicators
6. **Work Log** — manual and automatic logging of completed farm work on specific dates, with statistics and chronological history

## Technical Approach

- Single HTML file with inline CSS and JavaScript (zero external dependencies)
- localStorage persistence for events, work log, document completion, and alert settings
- Electron wrapper ready (`main.js` + `package.json`) for desktop distribution
- Works standalone in any modern browser with no server required
- Fully offline-capable — no network requests

## File Structure

```
farmers-calendar/
  index.html       — Main application (complete, self-contained)
  main.js          — Electron main process (desktop wrapper)
  package.json     — Node/Electron configuration
  showcase.html    — Project showcase page
  CLAUDE.md        — This file
```

## How to Run

**Browser (immediate):**
Open `index.html` in any modern browser.

**Electron (desktop app):**
```bash
npm install
npm start
```

Requires Node.js 18+ and npm.
