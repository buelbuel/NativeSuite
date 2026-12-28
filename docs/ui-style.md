# NativeSuite visual specification

This reference covers the interfaces we own. Use only the tokens a product needs, stored locally. Keep functional settings, geometry, stored data, click handlers and secure bindings independent of appearance. Restore native regions, fonts and offsets when switching back.

## Native

Default to Forever templates and interaction patterns. For an inventory-style addon window, use PortraitFrameFlatTemplate, the original panel background, portrait, title and bottom tabs. Prefer Blizzard search, ScrollBox, button and Settings controls. Use compact raid proportions, readable health and power, role icons and native selection art for the enemy roster.

## Modern

Offer compact charcoal surfaces on our own windows, charts and controls. A Modern NativeEconomy window beside a Native Blizzard backpack is expected. Use individual module options for practical choices such as a flat meter background, a thin timer fill or a minimap border. Keep Blizzard combat rows and pins native. There is no global preset or third required theme.

| Token | Hex | Role |
| --- | --- | --- |
| surface | #161719 | Window, track and inactive unit background |
| border | #08090B | Flat edges around panels, minimap and unit frames |
| header | #202226 | Title and column header surfaces |
| control | #26282D | Button and scrollbar track |
| input | #101114 | Search fields and chart background |
| text | #E6E8EB | Primary text |
| muted | #A9ADB3 | Secondary text, and inactive navigation |
| accent | #D4B878 | Active navigation, selection and target |
| focus | #A6D9D9 | Focus indicator |

- Use square corners and one thin dark edge. Prefer a physical pixel where the effective scale is available, otherwise one UI unit. Avoid double borders, bevels and gradients.
- Use small readable Blizzard fonts, four-unit internal spacing and 20–24 unit controls where space permits. Align labels left and numbers right. Keep tabs joined to the window and include their height in docking calculations.
- Mark active navigation with a one-unit gold line. Tint selected controls at 12% gold and selected rows at 18%. Use 10.5% white on hover, 26% black when pressed and 1.8% white for disabled surfaces. Alternate list stripes at 3.3% and 0.8% white.
- Preserve class, item quality, currency, weapon, resource and chart-series colors. Retain coin icons, readable selections and meaningful range fading. Use narrow target and focus indicators. Distinguish stale and unavailable observations from zero.

A feature should solve a concrete gameplay, usability or information problem.

Visual consistency is desirable within our own interfaces, but it does not justify expanding into unrelated Blizzard systems.

Do not turn every visible inconsistency into another development task.
