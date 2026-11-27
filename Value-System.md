# Value System Overview

## The `Value` field is a dollar price

`"Value"` in a vehicle's `info_<config>.json` is the **base price in US dollars** — not a tier, not a multiplier. It flows through the game as:

```
info_<config>.json  "Value": 235000
        │
        ▼  (at vehicle spawn / inventory add)
career/vehicles/N.json  "configBaseValue": 235000
        │
        ▼  (at insurance registration)
career/insurance.json  invVehs[N].initialValue = 235000
```

**Key code locations (0.40.6):**
- `lua/ge/extensions/career/modules/inventory.lua:331`
  `vehicles[inventoryId].configBaseValue = baseConfig.Value`
- `lua/ge/extensions/career/modules/insurance/insurance.lua:1620`
  `local initialValue = data.vehicleInfo and data.vehicleInfo.Value or (invVehData.configBaseValue / 3)`

If `vehicleInfo` is present (normal case), `initialValue = Value` from info.json.
If not (tutorial car, fallback): `initialValue = configBaseValue / 3`.

## RLS 2.8: dealer price comes from parts, not Value

RLS Career Overhaul 2.8+ replaces `vehicleInfo.Value` with a parts-based price before the base-game career code reads it. The base-game code above is unchanged; RLS overwrites `Value` before it runs. Verified against RLS 2.8.0.3 on BeamNG 0.40.6.

```
.pc parts list
        │  sum of information.value of every part named in the .pc, × 0.72 (ASSEMBLED_VEHICLE_FACTOR)
        │  lua/ge/extensions/overhaul/career/market/valueCalculator.lua:834  catalogValueFor()
        ▼
catalog price
        │  overhaul/career/market/vehicleShopping/validation.lua:194  normalizeVehicleCatalogValue()
        ▼
vehicleInfo.Value = catalog price
        │  × age, mileage, halo and dealer multipliers
        ▼
purchase
```

- **info.json `Value` is only a fallback:** used when fewer than 3 parts in the .pc carry a value (`MIN_PC_PARTS_FOR_PARTS_CATALOG = 3`, source `configFallbackSparseParts`) or when no part carries a value at all (`configFallback`). An old flat-format `.pc` (`{fullsize_hood="fullsize_hood", ...}`, no `parts` or `partsTree` key) is read as zero parts, so such configs always fall back to `Value`.
- **Mixer / vocational upfits** are capped at 1.10 × the config `Value` (source `partsCappedVocationalOutlier`). No part values and no config `Value` → price 0, source `missing`.
- The RLS mod zip lives in the install dir, `steamapps/common/BeamNG.drive/mods/rls/`, not the userfolder's `mods/`.
- **Cache:** RLS caches the part sums in `/temp/rls_career/valueCalculator/pcPartsStats.txt` (userfolder temp), keyed by a stamp of the installed mod set. The file does not exist until career has run once.
- **Already-owned cars** keep the `configBaseValue` / `initialValue` stored in the save; the parts-based price only applies to what the dealer shows.

The two prices diverge a lot in practice. Before the 2026-11-27 part-value rescale (see [Reference-Prices.md](Reference-Prices.md)), of 710 parts-priced mod configs with a hand-set info.json `Value`, the median RLS price was 0.79× that `Value` and only 149 landed within ±25% (Veyron $1.9M → $121,385; Evo IX $100k → ~$1.6k).

To check a config live, see Step 4 in [Fix-Workflow.md](Fix-Workflow.md).

## Why savegames go stale

Both `configBaseValue` and `initialValue` are **written once** at the time the vehicle is first loaded/registered. If the mod's info.json is later corrected, existing saves keep the old values. You must patch them manually.

## niceName source

Set by `inventory.lua` from `vehicleData.vdata.information.name` — the JBeam `information` block's `name` field. This is usually formatted as:

```
"<Model> <Variant>"   e.g. "TGS Euro 6"
```

The full display string shown in the UI is typically `Brand + " " + niceName`, both from info.json:
- `info.json` → `"Brand"` and `"Name"` fields
- `niceName` in savegame = the JBeam `information.name` — confirm by checking the vehicle's main `.jbeam` file

If `niceName` is wrong (e.g. debug placeholder or stale), patch `career/vehicles/N.json` directly.

## Value tiers vs dollar amounts — a common bug

Some community mods (including MAN TGS) use small integers like `"Value":4` instead of dollar amounts. These are leftover tier numbers from an older system. The game reads them as literal dollar values, resulting in a $4 truck. Always sanity-check the `Value` field against the reference price table.

## configBaseValue vs initialValue — they can diverge

If a vehicle was:
1. Added to career when `Value = 1840` (old broken price) → `initialValue = 1840`
2. Inventory refreshed later when `Value = 4` (patched, still wrong) → `configBaseValue = 4`

Both fields are wrong in different ways. Fix **both** when patching a savegame.
