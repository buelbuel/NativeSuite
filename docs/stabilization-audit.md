# NativeSuite 2.0 stabilization audit

**Hold stable release and main merges.** The blocked UseAction call and reported map pin error require reproduction in Forever. Source review, Lua parsing and ZIP inspection cannot clear either defect. Scope stays at the existing menu, bag bar, inventory and bank artwork.

## Recovery and baseline

The previous development packages identify their source commits in their ZIP comments. The NativeInterface package and bundle both lacked World Map.

| Repository | Main at review | Milestone reviewed | Stabilization build |
| --- | --- | --- | --- |
| NativeSuite | f8054c5 | b9e2af8 | Index and specification only |
| NativeSkin | 595f370 | 8b30846 | [0.1.0-alpha.3 · 6700094](https://github.com/buelbuel/NativeSkin/commit/6700094) |
| NativeInterface | 6456604 | 4c6b802 | [4.0.0-alpha.3 · b0d6f17](https://github.com/buelbuel/NativeInterface/commit/b0d6f17) |
| NativeEconomy | f002097 | 98f39da | [2.0.0-alpha.3 · d34bf47](https://github.com/buelbuel/NativeEconomy/commit/d34bf47) |
| NativeVersus | f4c498b | 0eba59b | [0.2.0-alpha.3 · 1ebaac0](https://github.com/buelbuel/NativeVersus/commit/1ebaac0) |

The reachable NativeInterface main source identified itself as 3.4.2. Its milestone started with four modules. No deletion of a committed World Map was found on that path. The earlier conclusion that the module had only been planned was wrong. There is insufficient evidence to explain why its development history was absent.

- The search covered the mounted repositories, old NativeUI checkout and worktree, available earlier temporary checkouts, local branches, remotes, tags, reflogs, object paths, unreachable objects and available pull request heads. GitHub history, releases, draft assets and available legacy workflow artifacts yielded no 3.6.1 package.
- Available archives included older NativeUI builds through 3.0.0, historical Git ZIP blobs for 3.1.0 and 3.2.0–3.2.3, the prior 2.0 development packages and a packaging handoff listing four modules. Searches across the mounted workspace, temporary files, home directory and connected Drive did not locate NativeInterface-3.6.1.zip. No installed Forever AddOns tree or unmounted prior workspace was available.
- The owner supplied NativeInterface_WorldMap.zip with a **3.5.8** TOC. Its SHA-256 is `f9be40da4cf080cecff0a56b896b5dc9b8e4ed398d26a5aeae0cc2e114369f3d`. The current package uses that TOC's six Lua files, 88 mask textures and OpenMap license. Changes between this source and 3.6.1 remain unknown, including any later fixes for pins, Polestar or combat.
- Comparing the other milestone branches with their main ancestors found no comparable missing product or module in the accessible sources. NativeEconomy retains the History chart path, companion import, pricing and tools. Archived feature/market and feature/profit remain separate. NativeVersus retains enemy frames, range fading and combat-locked targeting. NativeSuite ships no runtime. Unavailable private workspaces could contain additional changes.

## Source findings

Reviewed the [Forever 1.60.1.71619 interface](https://github.com/Gethe/wow-ui-source/tree/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns). See [architecture](architecture.md), [appearance](ui-style.md) and [Settings and frame references](https://github.com/buelbuel/NativeSkin/blob/milestone/nativesuite-2/docs/forever.md).

### Action Bars

The reported MultiBar5Button1 and action slot 145 identify a reproduction case. The first report named NativeInterface. The follow-up named NativeVersus. Both reports record a blocked execution. Neither establishes the origin of taint.

Prior work removed layout writes (0674dc0) and isolated cosmetics (034a1fd). The 3.3.1 and 3.4.0 paths still changed button art, and later code retained individual show hooks, action-change callbacks and deferred updates. No available build established a verified clean live baseline. The reviewed milestone ran extra proc, usability and range changes even in Native.

The new module removes FitOverlays, ApplyShape, ApplyArt, ApplyHotkey, ApplyProc and ApplyUsable, including cooldown and charge reanchoring, highlight geometry, masks, desaturation, range tint, proc scaling, text updates and button hooks. It never consults action slots, flyouts or button state. Existing saved button options are inert. Only an explicitly enabled background on bar containers remains, outside combat in Minimal or Modern. No assumption of safety follows from scheduling or cosmetic intent. Reload between comparisons to remove old hooks and textures.

### Slot 145 follow-up

**Correction.** The new trace shows `actionType="spell"`, `LeftButton`, `isKeyPress=false` and an empty cursor. The second return from GetActionInfo is spell ID **2791** in this case. [SecureTemplates.lua](https://github.com/Gethe/wow-ui-source/blob/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns/Blizzard_FrameXML/SecureTemplates.lua#L341-L359) calls that local `flyoutId` for all actions. Only type `flyout` with an empty cursor takes the toggle branch. For this spell Blizzard calls Hide and then UseAction. The SpellFlyout object in the locals does not establish a flyout defect.

**Source review.** NativeVersus creates its own secure buttons for exact-name targeting and focus on eligible roster rows outside combat. It has no slot 145 code, action bar hook or UseAction call. One shared path deserves a controlled comparison.

1. [ActionButton.lua](https://github.com/Gethe/wow-ui-source/blob/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns/Blizzard_ActionBar/Shared/ActionButton.lua#L1396-L1425) reads `Settings.GetValue("lockActionBars")` before TriggerSecureClick on this path.
2. [SettingsPanel:GetSetting](https://github.com/Gethe/wow-ui-source/blob/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingsPanel.lua#L778-L786) walks the registry until the variable matches. The lookup uses securecallfunction for GetVariable. It does not evaluate every setting's value getter.
3. [ProxySettingMixin:Init](https://github.com/Gethe/wow-ui-source/blob/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Setting.lua#L337-L362) invokes [argument validation](https://github.com/Gethe/wow-ui-source/blob/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Setting.lua#L1-L51) before initializing the proxy. The old appearance name and default were functions in all three consumers. Validation invokes these callbacks during registration. [SettingsInbound](https://github.com/Gethe/wow-ui-source/blob/2b3f09328bec9bc7ccc08aa3a15090d0307d86ac/Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingsInbound.lua#L207-L220) registers the resulting proxy. This is a plausible shared exposure. No log has yet established taint propagation through it.

**Controlled change.** NativeVersus, NativeEconomy and NativeInterface alpha.3 register the literal name Appearance and default native. Only the dropdown formats the managed and failed states. Product resets skip a managed choice. NativeSkin remains at 0.1.0-alpha.3. No change to action bar code, roster binding or map navigation in this follow-up. Install the three updated consumers together to remove all copies of the previous registration path.

**If the block recurs**, capture one short session with `/console taintLog 2` followed by `/reload`. Reproduce the left click once, turn logging off with `/console taintLog 0` and exit normally. Keep the section of `Logs/taint.log` leading to the blocked UseAction, especially the first tainted read or write and its stack. Record build, addons, combat state and whether a battleground or Settings had been opened. Redact personal paths and names.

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
| Slot 145 | Reload between each case. With an empty cursor, left-click the same spell on MultiBar5Button1, first with all addons disabled, then only NativeVersus enabled outside a battleground before opening Settings, then after opening Settings and after a battleground. Repeat with the full matching bundle. Compare the keyboard binding separately. Stop and capture a log on a blocked action. |
| Action bar feedback | Compare NativeInterface alone and with Action Bars enabled. Start in Native with Bar background unchecked. Compare Minimal and Modern with the option off, then on. Check actual flyouts separately, combat transitions, charges, range, procs, counts and cooldowns. |
| Map | Compare module disabled, enabled with zoom off, then Continuous Zoom on, reloading between cases. Check both continents, adjacent zones, city transitions, unsupported interiors, map resize, closing during a zoom, terrain toggles, exploration layering, wheel, drag, right click, pin tooltips and native clicks. Repeat with Polestar, in combat and after combat. Stop on any blocked input or missing pins. |
| Settings and provider | Install each product alone. Save distinct local themes. Enable NativeSkin and reload. Expect one NativeSuite root, four product pages, five Interface children and three applied participants. Try both load orders and a late registration. Check a provider load failure, repeat successful and failed registrations, retry after a transient failure, switch back after a partial failure and verify the other consumers remain usable. Change themes in combat where permitted. Disable NativeSkin and reload to confirm local restoration. |
| Artwork | Cycle Native → Minimal → Modern → Native several times. Change UI scale, display size and Edit Mode layouts. Open combined bags, separate bags and bank before and after the changes. Check for duplicate edges, missing borders, stuck opacity or damaged hover, count, sorting, item dragging and search. Check menu clicks and bag keys. |
| Existing workflows | Open History directly to a price chart, verify companion prices and docking. Check Versus range and combat-stable targets across roster changes. Inspect meter headers, resizing, rows and breakdowns in combat. Exercise minimap exclusions and all swing layouts. |
