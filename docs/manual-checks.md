# Manual checks for Forever

Live results are pending. Keep the two protected-function issues open until the owner verifies the original interactions. Back up saved data and move previous addon folders outside AddOns. Do not mix builds or load the discontinued skin.

## Blocked action on slot 145

1. Disable every addon and reload. With the original character, spell 2791 and unchanged action bar lock state, left-click MultiBar5Button1 with an empty cursor. Record results for mouse and binding separately, including combat state. Repeat each case after a fresh reload.
2. Run NativeVersus alone before Settings or a battleground. Repeat after Settings, preview, a style switch and a match. Compare with the published alpha.12 separately. Test NativeEconomy alone and compare with 1.4.0.
3. Test the NativeInterface parent alone, then one module per reload. Start World Map with zoom off. Compare older 3.4.0 separately, keeping its Action Bars disabled for the parent comparison. Try combinations only after individual checks.
4. For a failure, enable `/console taintLog 2` and `/reload`, repeat the smallest failing case once, then use `/console taintLog 0` and exit. Save that session's `Logs/taint.log`, earlier taint writes and reads, full error, timestamp, client build and enabled versions. Clear old error counters between trials. A change in the named addon does not establish cause.

## Product checks

- **Economy** — Change appearance before opening the window. Toggle it again on a selected History row. Check the chart, tab alignment, native tooltip and addon tooltip, Favorites, wealth, quotes, vendor comparison, crafting, backpack and Auction House docking. Reload and verify settings and history. Check with and without optional data.
- **Versus** — Preview 10 and 40, switch appearances and check grid size, target and focus indicators. Verify observed units, range fading, objectives, secure clicks where supported, combat lock, history and session recording. Distinguish restricted values from zero.
- **Interface** — Toggle modules and reload. Check launcher exclusions and positioning, timer layouts and fill, Edit Mode, meter resize and headers. Exercise scrolling, row clicks, spell breakdowns and combat. Watch for restricted specIconID access.
- **World Map** — Compare stock behavior, module with navigation off, then zoom on outside combat. Pan across zones, zoom over terrain, toggle terrain, resize and reopen. Check native pin clicks, tooltips and duplicates before adding Polestar alone. Enter and leave combat with the map open. Check wheel recovery, pin input and SetPassThroughButtons errors. Disable zoom and reload to confirm native behavior.
