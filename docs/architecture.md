# NativeSuite 2.0 architecture

NativeSuite is the product index and canonical specification. Its repository has no installable addon. Four independently packaged products implement this milestone together. Users can install any subset. Use matching development builds for shared behavior. The 1.4 release archives remain available separately.

## Ownership

| Product | Responsibilities |
| --- | --- |
| NativeSkin | Optional account-wide theme selection, participant list and cosmetic treatment of the Blizzard Micro Menu, Bag Bar, inventory and bank window surrounds. |
| NativeEconomy | Economy windows, charts, tabs, tooltip additions, auction integrations and the Combined Backpack launcher and docking. |
| NativeVersus | Enemy roster, previews, composition, objectives, match history, unit bindings and range presentation. |
| NativeInterface | Settings, enablement and visual choices for Action Bars, Damage Meter window, Minimap and Swing Timer. Each module requires its own parent only. |

Blizzard retains interaction, game data, protected attributes, combat rows, bag slots and Edit Mode layouts. No module hooks pooled meter rows or styling callbacks. No second renderer takes over a region when its owner is absent. World Map remains planned.

## Settings and loading

Each product includes a small local SuiteSettings.lua. The first caller creates the vertical NativeSuite root under Settings → AddOns. The session table `NativeSuiteSettingsV1` holds category handles and a registration flag. Products build their own subcategory once, regardless of load order. NativeInterface directly registers its four module pages below its product page. Missing or disabled products create no pages. The NativeInterface parent still exposes controls for its disabled modules.

Forever assigns numeric category IDs. Open the saved page handle with `Settings.OpenToCategory(page:GetID())`. No lookup by displayed name or relocation of another addon's settings. The sidebar lists nested modules, but this build's Settings search checks only the first two levels. Use the sidebar or `/ni options` to navigate. The other entry points are `/ne options`, `/nv options` and `/nskin`.

## Effective appearance

1. Each product owns its saved `appearance` field. The default is `native`. Its native Settings dropdown selects `native`, `minimal` or `modern`. Components read the effective ID from the product namespace, including when a window is created later.
2. If NativeSkin is installed, Forever's `EventUtil.ContinueOnAddOnLoaded` connects the consumer immediately or on load. `NativeSkin:RegisterConsumer(addonID, applyAppearance)` retains one callback per product. `NativeSkin:GetTheme()` returns the last activated ID. No required dependency, cross-product database access or synthetic UI actions.
3. NativeSkin activates its saved `NativeSkinDB.theme` after login outside combat. It delivers only an ID. The product uses its own `ApplyAppearance(theme)` path for both local and global changes. Managed controls display the effective selection and “Managed by NativeSkin”. Setters and resets preserve the local field. The provider isolates callback failures.
4. Save changes requested in combat and apply only the final choice after lockdown. Keep state, layout, bindings, data options, module enablement and manual text choices independent. Disable NativeSkin and reload to discard the in-memory override.

Coordinate contract changes directly in all participating repositories. Keep the local registration routines aligned. Do not introduce a mandatory library, compatibility adapters or a second set of renderers. See the [visual specification](ui-style.md) and [Forever source notes](https://github.com/buelbuel/NativeSkin/blob/milestone/nativesuite-2/docs/forever.md).
