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

**Key code locations:**
- `lua/ge/extensions/career/modules/inventory.lua:328`
  `vehicles[inventoryId].configBaseValue = baseConfig.Value`
- `lua/ge/extensions/career/modules/insurance/insurance.lua:1513`
  `local initialValue = data.vehicleInfo and data.vehicleInfo.Value or (invVehData.configBaseValue / 3)`

If `vehicleInfo` is present (normal case), `initialValue = Value` from info.json.
If not (tutorial car, fallback): `initialValue = configBaseValue / 3`.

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
