# NativeSuite 2.0 stabilization audit

**Hold stable release and main merges.** The blocked UseAction call and reported map pin error require reproduction in Forever. Source review, Lua parsing and ZIP inspection cannot clear either defect. Scope stays at the existing menu, bag bar, inventory and bank artwork.

## Recovery and baseline

The previous development packages identify their source commits in their ZIP comments. The NativeInterface package and bundle both lacked World Map.

| Repository | Main at review | Milestone reviewed | Stabilization build |
| --- | --- | --- | --- |
| NativeSuite | f8054c5 | b9e2af8 | Index and specification only |
| NativeSkin | 595f370 | 8b30846 | [0.1.0-alpha.3 · 6700094](https://github.com/buelbuel/NativeSkin/commit/6700094) |
| NativeInterface | 6456604 | 4c6b802 | [4.0.0-alpha.2 · 24cc1cc](https://github.com/buelbuel/NativeInterface/commit/24cc1cc) |
| NativeEconomy | f002097 | 98f39da | [2.0.0-alpha.2 · 1982c93](https://github.com/buelbuel/NativeEconomy/commit/1982c93) |
| NativeVersus | f4c498b | 0eba59b | [0.2.0-alpha.2 · b35864f](https://github.com/buelbuel/NativeVersus/commit/b35864f) |

The reachable NativeInterface main source identified itself as 3.4.2. Its milestone started with four modules. No deletion of a committed World Map was found on that path. The earlier conclusion that the module had only been planned was wrong. There is insufficient evidence to explain why its development history was absent.

- The search covered the mounted repositories, old NativeUI checkout and worktree, available earlier temporary checkouts, local branches, remotes, tags, reflogs, object paths, unreachable objects and available pull request heads. GitHub history, releases, draft assets and available legacy workflow artifacts yielded no 3.6.1 package.
- Available archives included older NativeUI builds through 3.0.0, historical Git ZIP blobs for 3.1.0 and 3.2.0–3.2.3, the prior 2.0 development packages and a packaging handoff listing four modules. Searches across the mounted workspace, temporary files, home directory and connected Drive did not locate NativeInterface-3.6.1.zip. No installed Forever AddOns tree or unmounted prior workspace was available.
- The owner supplied NativeInterface_WorldMap.zip with a **3.5.8** TOC. Its SHA-256 is `f9be40da4cf080cecff0a56b896b5dc9b8e4ed398d26a5aeae0cc2e114369f3d`. The current package uses that TOC's six Lua files, 88 mask textures and OpenMap license. Changes between this source and 3.6.1 remain unknown, including any later fixes for pins, Polestar or combat.
- Comparing the other milestone branches with their main ancestors found no comparable missing product or module in the accessible sources. NativeEconomy retains the History chart path, companion import, pricing and tools. Archived feature/market and feature/profit remain separate. NativeVersus retains enemy frames, range fading and combat-locked targeting. NativeSuite ships no runtime. Unavailable private workspaces could contain additional changes.

## Source findings

Reviewed the [Forever 1.60.1.71619 interface](https://github.com/Gethe/wow-ui-source/tree/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns). See [architecture](architecture.md), [appearance](ui-style.md) and [Settings and frame references](https://github.com/buelbuel/NativeSkin/blob/milestone/nativesuite-2/docs/forever.md).

### Action Bars

The reported MultiBar5Button1, action 145 and flyout 2791 identify a reproduction case. Blizzard_ActionBar/Shared/ActionButton.lua dispatches the secure click. Blizzard_FrameXML/SecureTemplates.lua selects flyout toggle or action execution according to the current action and cursor. The stack records the blocked execution. It does not identify the first tainted write.

Prior work removed layout writes (0674dc0) and isolated cosmetics (034a1fd). The 3.3.1 and 3.4.0 paths still changed button art, and later code retained individual show hooks, action-change callbacks and deferred updates. No available build established a verified clean live baseline. The reviewed milestone ran extra proc, usability and range changes even in Native.

The new module removes FitOverlays, ApplyShape, ApplyArt, ApplyHotkey, ApplyProc and ApplyUsable, including cooldown and charge reanchoring, highlight geometry, masks, desaturation, range tint, proc scaling, text updates and button hooks. It never consults action slots, flyouts or button state. Existing saved button options are inert. Only an explicitly enabled background on bar containers remains, outside combat in Minimal or Modern. No assumption of safety follows from scheduling or cosmetic intent. Reload between comparisons to remove old hooks and textures.

### World Map

Blizzard_MapCanvas/Blizzard_MapCanvas.lua acquires pins and calls CheckMouseButtonPassthrough after OnAcquired. MapCanvas_DataProviderBase.lua then calls SetPassThroughButtons. The archive's unused PinInput.lua rewrites pin methods during lockdown. It is excluded. The unused Markers.lua and Polestar.lua expect a different viewport and would duplicate or redirect pins. They are also excluded. Native and third-party providers, including Polestar when it uses the original map, keep their own pins. There is no separate guide bridge.

The recovered controller retains wheel interpolation, drag bounds, settled cross-zone selection, tile masks and terrain. It leaves exploration pins untouched and draws at canvas level. This can affect layering over explored areas. Navigation defaults off for a new installation. Enabling it adjusts the scroll controller's zoom range, wheel mode and extents and requests zone changes through C_Map.OpenWorldMap. WORLD_MAP_OPEN delegates selection to Blizzard. Canvas notifications and map changes can still refresh providers. The opt-in path remains experimental. It stops interpolation in combat, hides its scenery and defers changes to the scroll controller until lockdown ends. Wheel zoom can pause while the custom mode is active. The redraw driver runs for interaction, settling and tile fades, with bounded retries for missing art.

The theme controls only the viewport separator and edge. Switching themes does not change either navigation option. Disabling the module and reloading removes the entire implementation.

### Appearance and lifecycle

A consumer becomes applied only after a successful callback. An explicit false or an error invalidates success, including after a partially painted transition. Other consumers continue. Identical successful callbacks skip repeats, failed ones can retry, and replacement callbacks receive the active theme. A late listener waits out combat. The provider keeps the final requested choice until combat ends. Consumer renderers use a temporary theme while painting and commit the effective value on success. A failed managed selection is labeled and remains read-only. Missing or failed providers leave local rendering available.

NativeSkin limits bar decoration to the two containers. The inventory pass revisits the combined and separate bag shells and bank on open, without touching slots. Known load, layout, display and scale events coalesce refreshes. Native restores captured opacity and hides reused textures. NativeEconomy owns its launcher and docking. NativeInterface owns the map surround and meter window. Meter rows, spell entries and restricted specIconID data stay outside styling. NativeVersus appearance never requests a roster refresh or a binding update.

## Package checks

Lua 5.1 parsed all 45 packaged Lua files. All four individual archives and the combined archive passed ZIP integrity inspection. The bundle contains nine installable folders, one TOC per folder, with all referenced files present. Individual files match the corresponding bundle entries. All 88 masks, terrain and overlay data and the OpenMap license match the supplied archive byte for byte. The bundle has no NativeSuite core, companion executable or duplicate paths.

## Owner verification in Forever

All rows are **pending live verification**. Record client build, enabled addons, theme, combat state and the first Lua error or taint log for each failure.

| Area | Comparison and expected behavior |
| --- | --- |
| Action execution | Start with all addons disabled and reload. Repeat with only NativeInterface and Action Bars enabled, Native selected and Bar background unchecked, then reload. Use mouse and bound key on MultiBar5Button1, slot 145, with flyout 2791 and a normal action. Exercise empty cursor, flyout selection, cancel, transitions into and out of combat, charges, range, procs, counts and cooldowns. Compare Minimal and Modern with the option off, then on. Add other modules and NativeSkin one at a time. Stop on any blocked action. |
| Map | Compare module disabled, enabled with zoom off, then Continuous Zoom on, reloading between cases. Check both continents, adjacent zones, city transitions, unsupported interiors, map resize, closing during a zoom, terrain toggles, exploration layering, wheel, drag, right click, pin tooltips and native clicks. Repeat with Polestar, in combat and after combat. Stop on any blocked input or missing pins. |
| Settings and provider | Install each product alone. Save distinct local themes. Enable NativeSkin and reload. Expect one NativeSuite root, four product pages, five Interface children and three applied participants. Try both load orders and a late registration. Check a provider load failure, repeat successful and failed registrations, retry after a transient failure, switch back after a partial failure and verify the other consumers remain usable. Change themes in combat where permitted. Disable NativeSkin and reload to confirm local restoration. |
| Artwork | Cycle Native → Minimal → Modern → Native several times. Change UI scale, display size and Edit Mode layouts. Open combined bags, separate bags and bank before and after the changes. Check for duplicate edges, missing borders, stuck opacity or damaged hover, count, sorting, item dragging and search. Check menu clicks and bag keys. |
| Existing workflows | Open History directly to a price chart, verify companion prices and docking. Check Versus range and combat-stable targets across roster changes. Inspect meter headers, resizing, rows and breakdowns in combat. Exercise minimap exclusions and all swing layouts. |
