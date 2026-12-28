# NativeSuite

Independent addons for World of Warcraft: Forever. The 2.0 development milestone adds [Native, Minimal and Modern](docs/ui-style.md) under **Settings → AddOns → NativeSuite**. Install [NativeSkin](https://github.com/buelbuel/NativeSkin) for one global choice via `/nskin`. Disable it and reload to restore each product’s own preference. See [architecture and ownership](docs/architecture.md).

## 2.0 development sources

| Product | Open settings | Scope |
| --- | --- | --- |
| [NativeSkin](https://github.com/buelbuel/NativeSkin/tree/milestone/nativesuite-2) | `/nskin` | Optional global choice, Micro Menu, Bag Bar, backpack, bags and bank |
| [NativeInterface](https://github.com/buelbuel/NativeInterface/tree/milestone/nativesuite-2) | `/ni options` | Action Bars, Damage Meter, Minimap, Swing Timer and World Map |
| [NativeEconomy](https://github.com/buelbuel/NativeEconomy/tree/milestone/nativesuite-2) | `/ne options` | Economy windows, charts and integrated controls |
| [NativeVersus](https://github.com/buelbuel/NativeVersus/tree/milestone/nativesuite-2) | `/nv options` | Enemy roster, objectives and match history |

These builds need [manual verification in Forever](https://github.com/buelbuel/NativeSkin/blob/milestone/nativesuite-2/docs/forever.md#manual-checks-in-forever). Copy only the installable addon folders to `Interface/AddOns`. Keep all six NativeInterface folders together.

**Release blocked pending live checks.** See the [stabilization audit](docs/stabilization-audit.md) for the action slot 145 comparison, opt-in World Map navigation and provider retry checks.

## Stable 1.4 downloads

These earlier builds retain their original settings and appearance options. Use the coordinated development builds together for the new settings group.

| Addon | Features | Download |
| --- | --- | --- |
| [NativeInterface](https://github.com/buelbuel/NativeInterface) | Minimap, action bars, damage meter and swing timer | [3.4.0 ZIP](https://github.com/buelbuel/NativeInterface/releases/download/v3.4.0/NativeInterface-3.4.0.zip) |
| [NativeEconomy](https://github.com/buelbuel/NativeEconomy) | Wealth, prices, auctions, transaction history and crafting estimates | [1.4.0 ZIP](https://github.com/buelbuel/NativeEconomy/releases/download/v1.4.0/NativeEconomy-1.4.0.zip) |
| [NativeVersus](https://github.com/buelbuel/NativeVersus) | Battleground enemy grid, composition, objectives and match history | [0.1.0-alpha.12 ZIP](https://github.com/buelbuel/NativeVersus/releases/download/v0.1.0-alpha.12/NativeVersus-0.1.0-alpha.12.zip) |

Extract the ZIPs you use into `Interface/AddOns`. Keep all five NativeInterface folders together. This index has no files to install.

NativeEconomy also offers an optional [Windows x64 companion](https://github.com/buelbuel/NativeEconomy/releases/download/v1.4.0/NativeEconomy-Companion.exe) for Umbral Market imports. [SHA-256 checksums](https://github.com/buelbuel/NativeEconomy/releases/download/v1.4.0/SHA256SUMS.txt) cover the NativeEconomy ZIP and companion.
