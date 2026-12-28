# Architecture and scope

Functionality first. Native integration second. Appearance third.

A feature should solve a concrete gameplay, usability or information problem.

Visual consistency is desirable within our own interfaces, but it does not justify expanding into unrelated Blizzard systems.

Do not turn every visible inconsistency into another development task.

## Ownership

NativeSuite maintains the product index and [visual specification](ui-style.md). It ships no client code. Products own their settings, saved data, rendering and releases. No addon needs a shared library, provider, other product or coordinated version.

- **NativeEconomy** owns the dashboard, price charts, watchlist, inspector and transaction history. Keep functional entry points, quotes, estimates and docking beside Blizzard windows. The optional Umbral Market companion is separate.
- **NativeVersus** owns enemy observations, range presentation, team composition, objectives, match history and its supported targeting controls. Changes to appearance only repaint its own views.
- **NativeInterface** provides a parent addon for its own modules. Damage Meter adjusts window presentation while Blizzard owns combat rows and breakdowns. Minimap organizes launchers on a square map. Swing Timer renders weapon progress from native timers. World Map adds optional navigation and terrain to the original canvas. Each module can be omitted or disabled.
- **Action Bars** is deferred within NativeInterface. The previous changes touched native geometry, feedback and other internals. A bar backdrop alone does not solve key readability. Reconsider only with concrete value and live evidence that secure actions remain intact.

## Settings and appearance

Use each product's Blizzard category directly. NativeInterface registers its own module subpages. A common parent would require cross-product coordination for a navigation shortcut. The simpler structure also makes isolation easier. Settings registration has not been established as the cause of the blocked action.

Native is the default. Modern is optional on owned surfaces. Local decoration choices such as transparency or thin fills can stand alone. Do not synchronize preferences, discover providers or write appearance presets over functional settings. Preserve native interactions and protected state.

Global skins are out of scope. Leave bags, bank, Micro Menu, Bag Bar, character, spellbook, professions, Auction House, unit frames, tooltips, quest tracking and third-party UI under their owners' control. Functional integrations such as docking, price lines and native map providers remain in scope.

The global appearance and Blizzard skinning experiment is discontinued. Preserve historical branches and releases. Evaluate each product against its own [manual checks](manual-checks.md).
