# Player Home

**Claim a tavern as your own home.** Buy any inn in the world, clear out the staff and clutter, rest there for free forever, and leave your own belongings behind — they'll be waiting for you when you sail back, just like cargo on a ship.

Requires **[Sailwind Modding Helper](https://www.nexusmods.com/sailwind)** (`com.app24.sailwindmoddinghelper`).

---

## Features

- **Buy a tavern, make it yours.** A posted "Buy Tavern" scroll appears on the inn door with the price. Pay it and the deed is yours.
- **Per-tavern pricing** based on each building's category and size — a humble desert hut costs far less than a balcony manor (full chart below).
- **It becomes *your* home.** Claiming clears the inn's furniture, shop goods, and staff so you start with an empty space to make your own. Nearby *external* merchants and market stalls are deliberately left untouched.
- **Free rest, forever.** Your owned inn's scroll reads **"Welcome Home"** and resting is free — you still wake fully rested, fed, and watered, exactly like a paid stay.
- **Your belongings stay put.** Anything you set down inside your tavern is remembered and restored when you return or reload — handled through the game's own item system, and it **never writes to your game save**.
- **Ownership sticks.** Deeds persist across sessions and survive the game's world-shifting, so a tavern you bought stays bought.
- **Every tavern in the world is claimable** (17 and counting). Find a new one the mod doesn't know? It still gets a buy button and a sensible default price.
- **Self-healing setup.** If another mod stumbles during world load, Player Home notices and sets itself up anyway, so the buy buttons always appear.

> Gold Rock City and New Port are **excluded by default** — their decor is baked into a shared city mesh that can't be cleanly removed, so they're left as normal inns. This is configurable (see below).

---

## Installation

1. Install **Sailwind Modding Helper** first (hard requirement).
2. Drop `PlayerHome.dll` into your `BepInEx/plugins` folder (or install through Thunderstore Mod Manager).
3. Launch the game **Modded**. You'll see `Player Home 1.0.0 loaded.` in the log.

---

## How to use

- **Buy:** walk up to any tavern door. Below the rest scroll you'll see a parchment **Buy Tavern** label with the price. Interact to purchase (you need the gold on hand).
- **Rest:** once owned, use the door scroll as normal — it's now free and reads *Welcome Home*.
- **Furnish:** drop, place, or carry items into your tavern. They'll be there when you come back. (Owned-home save data is the mod's own file — your game save is never touched.)

---

## Tavern prices

Grouped by region, cheapest first. A printable, colour-coded version is in **`Tavern_Pricing_Chart.html`**.

### Al'Ankh
| Tavern | Building | Cost |
|---|---|--:|
| Al'Nilem | Small Al'Ankh Building | 30g |
| Neverdin | Small Al'Ankh Building | 30g |
| Oasis | Small Al'Ankh Building | 30g |
| Old Ankh Town | Large Al'Ankh Building with View | 120g |

### Aestrin
| Tavern | Building | Cost |
|---|---|--:|
| Eastwind | Small Aestrin Building | 40g |
| Siren Song | Medium Aestrin Building | 75g |
| Fey Valley | Medium Aestrin Building | 75g |
| Chronos | Medium Aestrin Building | 75g |
| Fort Aestrin | Large Aestrin Building | 100g |
| Mount Malefic | Large Aestrin Building with Balcony | 150g |
| Happy Bay | Large Aestrin Building with Balcony | 150g |
| Firefly Grotto | Large Aestrin Building with Balcony | 150g |

### Emerald Isles
| Tavern | Building | Cost |
|---|---|--:|
| Dragon Cliffs | Small Island Hut with Covered Deck | 50g |
| Dead Cove | Large Island Hut with Outdoor Deck | 75g |
| Turtle Island | Large Island Hut with Outdoor Deck | 75g |
| Crab Beach | Large Island Hut with Covered Deck | 80g |
| Sage Hills | Large Island Hut with Covered Deck | 80g |

**Price by building type:** Small Al'Ankh 30 · Small Aestrin 40 · Small Island Hut w/ Covered Deck 50 · Medium Aestrin 75 · Large Island Hut w/ Outdoor Deck 75 · Large Island Hut w/ Covered Deck 80 · Large Aestrin 100 · Large Al'Ankh w/ View 120 · Large Aestrin w/ Balcony 150.

---

## Configuration

All options live in the mod's BepInEx config file (also editable through the Mod Manager's config editor).

**Claiming**
- `EnableTavernClaim` *(default: on)* — the main feature: claim in-world taverns as homes.
- `ExcludedTaverns` *(default: Gold Rock City + New Port)* — semicolon-separated tavern ids that **can't** be claimed. Clear the string to make every tavern claimable.
- `PriceOverrides` *(default: empty)* — set custom prices, e.g. `neverdin:25;tavern@123_456:200`. The key can be a word from the tavern's name or its id (shown in the log). Handy for new taverns or house rules.

**Persistence**
- `PersistTavernItems` *(default: on)* — remember and restore items left in an owned tavern. Turn off to disable.

**Radii**
- `ClearRadius` *(default: 15m)* — how far a claim clears furniture/shop/staff around the inn. Kept tight so it won't wipe neighbouring vendors.
- `FurnishRadius` *(default: 14m)* — how far counts as "your home" for item persistence.
- `ClearRadiusOverrides` *(default: empty)* — per-tavern radius tweaks, e.g. `tavern@123_456:10`, if a specific claim reaches something it shouldn't.

**Diagnostics** (off by default, only needed for troubleshooting or extending the mod)
- `ProbeKey` *(F9)* — logs the names/positions of nearby objects (used to identify leftover decor).
- `CaptureKey` *(F8)*, `RecordKey` *(F7)*, `RestoreKey` *(F6)*, `TraceSleep`, `DumpPrefabs`.

---

## Notes & credits

- Built on BepInEx + HarmonyLib, using Sailwind Modding Helper for save-load hooks.
- Item persistence uses the game's native serialization and writes only to the mod's own save file — your main save is never modified.
- Found a tavern that prices wrong or leaves something behind? Stand next to it, press **F9**, and the log line tells you what's there — drop it into `PriceOverrides`/`ClearRadiusOverrides`, or report it.

*Happy homesteading on the high seas.* ⚓
