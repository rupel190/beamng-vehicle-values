# BeamNG.drive Vehicle Values Reference

A reference guide for researching and fixing vehicle prices (`Value`), part costs, and career savegame values in BeamNG.drive mods.

Community mods frequently ship with placeholder prices (`"Value": 4`) or invalid performance class numbers. This repo documents the vanilla price landscape and a workflow for fixing both mod zip files and career savegames.

## Contents

| File | Description |
|------|-------------|
| [Value-System.md](Value-System.md) | How `Value` flows from `info.json` → savegame (`configBaseValue`, `initialValue`), why saves go stale, how RLS 2.8 prices from parts instead, and common bugs |
| [Reference-Prices.md](Reference-Prices.md) | Price ranges for all vanilla vehicles + detailed configs for T-Series; reviewed and fixed prices for real-vehicle mods |
| [JBeam-Part-Values.md](JBeam-Part-Values.md) | Per-part `value` fields, scaling rules by category, base game reference table for engines/transmissions/body/etc. |
| [Fix-Workflow.md](Fix-Workflow.md) | Step-by-step: find broken values, fix the mod zip, patch the savegame, verify |

## Quick Start

**Is a mod price wrong?** Check [Reference-Prices.md](Reference-Prices.md) for a comparable vanilla vehicle, then follow [Fix-Workflow.md](Fix-Workflow.md).

**Under RLS 2.8+, the dealer price is part values × 0.72; info.json Value is only a fallback** (see [Value-System.md](Value-System.md)).

**Sizing up a new mod vehicle:**
1. Identify the class (car / SUV / semi truck / etc.)
2. Find the closest vanilla equivalent in the reference table
3. Adjust for drivetrain, engine rating, and spec level (+10–25% per tier)
4. Sanity check: is the value within ±30% of a comparable vanilla config?

**Common red flags in mod info.json:**
- `"Value": 1` – `"Value": 9` → leftover tier numbers, not dollar amounts
- `"Value": 0` → missing entirely, game uses a generic fallback
- `"PC": 0` or `"PC": 13` → invalid performance class

## Scope

Prices are in USD matching BeamNG.drive's career economy. The mod fix table in [Reference-Prices.md](Reference-Prices.md) tracks every real-vehicle mod that has been reviewed and patched, including which zip file and config names were changed.
