# NativeSuite appearance

Choose **Native** (default) or **Modern** under Settings → AddOns in each addon. NativeInterface applies presets to loaded modules and allows individual overrides. Each addon owns its settings, frames and textures.

## Native

Use Forever’s Combined Backpack as the inventory reference. Keep PortraitFrameFlatTemplate, its panel background color, portrait, title, close button and bottom tabs. Use Blizzard search, column, button and ScrollBox controls. Keep the original minimap art, action feedback, meter controls and swing timing. For enemy groups use compact raid dimensions, inset health fills, role icons and native targeting art.

## Modern

All three addons use the same palette and visual rules. The addons remain standalone; the palette is copied into NativeInterface's Core.lua, NativeEconomy's Core.lua and NativeVersus's Core.lua. Keep these values identical when changing the theme. No runtime cross-addon dependency.

| Token | Hex | Role |
| --- | --- | --- |
| surface | #161719 | Window, track and inactive unit background |
| border | #08090B | Flat edges around panels, action icons, minimap and unit frames |
| header | #202226 | Title and column header surfaces |
| control | #26282D | Button and scrollbar track |
| input | #101114 | Search fields and chart background |
| text | #E6E8EB | Primary text |
| muted | #A9ADB3 | Secondary text, keybinds and inactive navigation |
| accent | #D4B878 | Active navigation, selection and target |
| focus | #A6D9D9 | Focus indicator |

- Use opaque charcoal, square corners and a single dark edge. Use one physical pixel on NativeInterface edges when the client exposes the scale; otherwise use one UI unit. Avoid decorative bevels, double borders and gradients.
- Use small Blizzard fonts, four-unit internal spacing and 20–24 unit controls where the existing layout allows. Close marks stay inside the title area. Use a one-unit gold line for active navigation, gold at 12% for selected controls and 18% for selected rows, white at 10.5% for control hover, black at 26% for pressed controls and white at 1.8% for disabled controls. Alternate list stripes at 3.3% and 0.8%. Keep navigation joined to the window and included in docking dimensions.
- Action buttons use square cropped icons, a dark edge, compact muted top-right bindings (S1, A1, C1, M4, AM4), hidden macro names and smaller native cooldown numbers when text options are Automatic. Preserve native item counts, gamepad glyphs, range indicators, cooldown swipes, proc alerts, empty-slot behavior and Edit Mode button geometry. Text options can override the automatic presentation. Do not force spacing or protected layout changes.
- Align labels left and numbers right. Preserve coin icons, item quality, class, weapon, resource and chart-series colors. Keep selections legible under colored text. Show missing data as unavailable and label stale observations.
- Preserve raid proportions and range opacity. Use a narrow accent target or focus-colored indicator. Keep the same unit bindings and combat restrictions in both modes.
- Use the same theme for the enemy roster and match history, economy windows and tooltips, and all four NativeInterface modules. Blizzard's native Settings controls remain native.

Reuse the same frames, controls and interaction scripts. Restore native regions when switching back. Keep changes local to addon windows and the configured Blizzard modules.
