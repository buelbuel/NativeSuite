# NativeSuite appearance

Choose **Native** (default) or **Modern** under Settings → AddOns in each addon. NativeInterface applies presets to loaded modules and allows individual overrides. Each addon owns its settings, frames and textures.

## Native

Use Forever’s Combined Backpack as the inventory reference. Keep PortraitFrameFlatTemplate, its panel background color, portrait, title, close button and bottom tabs. Use Blizzard search, column, button and ScrollBox controls. Keep the original minimap art, action feedback, meter controls and swing timing. For enemy groups use compact raid dimensions, inset health fills, role icons and native targeting art.

## Modern

- Use opaque charcoal (#161719) with a slightly lighter header and controls. Reserve a one-unit neutral edge for the window or grid. Use a warm gold line for the active tab and a subtle wash for hover. Darken pressed actions and mute disabled text.
- Use small Blizzard fonts, four-unit internal spacing and 20–24 unit controls. Keep the close mark inside the title area. Join navigation to the window and include it in dock measurements.
- Align labels left and numbers right. Preserve coin icons, item quality and class colors. Keep selections legible under colored text. Show missing data as unavailable and label stale observations.
- Preserve raid proportions and range opacity. Use a narrow gold target or pale teal focus indicator. Keep the same unit bindings and combat restrictions in both modes.

Reuse the same frames, controls and interaction scripts. Restore native regions when switching back. Keep changes local to addon windows and the configured Blizzard modules.
