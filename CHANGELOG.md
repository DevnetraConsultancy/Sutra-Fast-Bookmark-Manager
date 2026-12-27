# Changelog

All notable changes to Sutra. Dates are in YYYY-MM-DD.

## 2.24.4 — 2026-12-28
- The bottom of Settings has a small mail icon that opens the contact form on devnetra.in.

## 2.24.3 — 2026-12-27
- Words in menus, labels and buttons now start with a capital letter, except small ones such as "of" and "to".

## 2.24.2 — 2026-12-26
- Fixed: **Add site** saved text that is not an address, such as "hello world". It now asks for a valid one.
- Fixed: the weather showed "Unavailable" when Open-Meteo was down. It now uses wttr.in, the second service.

## 2.24.1 — 2026-12-26
**Adding**
- The plus button at the top opens a small menu with **Add site** and **Add group**. It replaces the separate folder button and the card after the last group.

## 2.24.0 — 2026-12-26
**Groups**
- **Add group** card after the last group. Type a name, press Enter to add it or Esc to cancel.
- Fixed: a new, empty group disappeared when the tab was reloaded, and adding it again said "Group already exists". Groups you make now stay on screen while empty, in every open tab. Empty groups that had disappeared this way show up again.
- Names of unused built-in groups, such as Learning, can be used. A name that is taken is explained in the dialog, and what you typed is kept.
- Importing a backup into an existing library no longer adds back built-in groups that were empty.

**Icons**
- Weather, refresh and heart symbols are Lucide icons instead of emoji, so they follow the theme.

## 2.23.0 — 2026-11-26
**Speed**
- The last launchpad is painted the instant a tab opens, then refreshed from storage; unchanged tiles are kept, so nothing reloads twice.
- Settings, CSS variables and the clock touch the page only when something changed. With 300 sites, tiles appear about 40% sooner.

**Reliability**
- Offline, weather and quotes wait quietly and refresh when the connection returns.
- Expected problems (no network, a missing backup folder, an unreadable image) are explained in the page, not reported as extension errors.
- Icons that fail early fall back to the lettered tile.

## 2.22.0 — 2026-11-26
- **Quotes**: a line from a scientist, writer or thinker at the bottom of the screen, from the free Quotable API. New on every tab, every 5, 10 or 30 minutes, hourly or daily.

## 2.21.0 — 2026-11-26
- **Frequent sites** row, **number keys 1–9**, **clock and greeting**, **search engine** choice, **density** and **group columns**.
- New **Launchpad** section in Settings.

## 2.20.0 — 2026-11-26
- **Show site names** switch for an icons-only grid.
- Groups management folds into a dropdown; a more compact Settings panel.
- Released under the **MIT License**.

## 2.19.1 — 2026-11-25
- Online photos ask for permission when turned on; network hiccups no longer appear as extension errors.

## 2.19.0 — 2026-11-25
- **Open sites in**: same tab or new tab.
- Site icons are probed in stages and missing ones rechecked every 6 hours, ending repeated "Failed to load resource" errors.
- Fixes for permission errors, unhandled backup and export failures, and boot hints written too early.

## 2.18.0
- First public release.
