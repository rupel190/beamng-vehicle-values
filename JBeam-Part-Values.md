# JBeam Part Values

## Where the `value` field lives

Every named part in a `.jbeam` file has an `information` block:

```json
"covet_engine_1_3": {
    "information": {
        "authors": "BeamNG",
        "name":    "1.3L SOHC I4 Engine",
        "value":   1900,
    },
    "slotType": "covet_engine",
    ...
}
```

- `value` = replacement cost in USD for that individual part
- Used by `career/modules/valueCalculator.lua` to compute repair bills and part-swap costs
- In RLS Career Overhaul 2.8+ part values ALSO set the dealer/market price of the whole car: sum(part values in the .pc) × 0.72. Raising or lowering a mod's part values moves its RLS dealer price proportionally, and repair costs move with it. See [Value-System.md](Value-System.md).
- If `value` is missing (no field at all), the game falls back to `700` (hardcoded default in `getRepairDetails`)
- If `value` is `0`, the part is effectively free to replace

## How to query values from a mod zip

```bash
# Show all parts with values from a given jbeam
unzip -p path/to/mod.zip vehicles/man/semi_engine.jbeam | grep -A6 '"information"' | grep -E '"name"|"value"'

# Extract ALL part values across all jbeams in a mod
for f in $(unzip -Z1 mod.zip 'vehicles/man/*.jbeam'); do
  unzip -p mod.zip "$f" | grep -A6 '"information"' | grep '"value"'
done
```

## How to find the right value for a missing/wrong field

### Step 1 — find the analogous base game part

Search the T-Series, covet, pickup, ETKi, etc. for parts in the same category:

```bash
# Find all engine values in base game
for z in content/vehicles/*.zip; do
  unzip -l "$z" 2>/dev/null | grep -q "engine" || continue
  for f in $(unzip -Z1 "$z" 'vehicles/*/engine*.jbeam' 2>/dev/null); do
    unzip -p "$z" "$f" | grep -B1 '"value"' | grep -E '"name"|"value"'
  done
done
```

### Step 2 — apply scaling rules

| Category | Scaling rule |
|----------|-------------|
| Engines | ~$1,500–2,500 per liter (NA diesel/petrol stock); ×1.5 for performance; ×2 for race |
| Turbochargers | $3,000–$9,000 for car-size; $5,000–$9,600 for truck (proportional to boost/size) |
| Transmissions | $1,000–$3,000 manual; $2,000–$5,000 auto; $8,000–$26,000 truck-class auto |
| Body/Unibody | $4,000–$13,000 (car); $28,000–$58,000 (semi cab); scale with vehicle price |
| Frames | $7,500–$19,500 (pickup-class); $12,000–$26,000 (semi-class) |
| Suspensions | $2,000–$8,000 per axle (car); $8,000–$15,000 (truck live axle) |
| Brakes (car) | $500–$1,500 stock disc; $1,300–$4,100 race/carbon |
| Brakes (semi) | $2,200–$3,400 |
| Accessories | $100–$500 (lights, hubcaps, trim); $2,000–$8,000 (bodywork kits) |

---

## Reference Table — Base Game Part Values

### Engines

| Vehicle | Part | Value |
|---------|------|-------|
| T-Series | Belasco-Diesel 1100CUI V8 Diesel | $21,000 |
| T-Series | Belasco-Diesel 900CUI I6 Diesel | $11,000 |
| T-Series | Race Long Block | $12,000 |
| Sunburst | 2.5L F4 Engine | $11,000 |
| Sunburst | 2.0L F4 Engine | $6,000 |
| Sunburst | 1.6L F4 Engine | $4,000 |
| Covet | 1.5L DOHC I4 Engine | $3,850 |
| Covet | 1.5L SOHC I4 Engine | $2,100 |
| Covet | 1.3L SOHC I4 Engine | $1,900 |
| Bolide | Stock Long Block | $4,000 |
| Bolide | Ultra Heavy Duty Long Block | $12,100 |

### MAN TGS Engines (mod, after fix)

| Part | Value |
|------|-------|
| MAN D1556 9.0L L6 Diesel | $22,000 |
| MAN D2676 12.4L L6 Diesel | $28,000 |
| Stock Engine Management (ECU) | $1,800 |
| Stock Long Block | $2,200 |

### Turbochargers

| Vehicle | Part | Value |
|---------|------|-------|
| ETKi | Stage 3 Variable Boost | $9,700 |
| ETKi | Stage 2 | $5,600 |
| ETKi | Stage 1 | $3,800 |
| Sunburst | Stage 2 | $16,500 |
| Sunburst | Stage 1 | $8,500 |
| Bolide | Stage 3 Twin | $19,600 |
| MAN TGS | 480hp Turbo | $9,000 |
| MAN TGS | 320hp Turbo | $5,000 |

### Transmissions

| Vehicle | Part | Value |
|---------|------|-------|
| MAN TGS | Allison 6A Auto | $26,000 |
| MAN TGS | TipMatic 12A Auto | $22,000 |
| MAN TGS | ZF 16-Speed Manual | $18,000 |
| MAN TGS | 12-Speed Manual | $13,000 |
| MAN TGS | 10-Speed Manual | $11,000 |
| MAN TGS | 6-Speed Manual | $8,000 |
| Vivace | Race 6-Speed Sequential | $9,500 |
| Covet | Race 5-Speed Sequential | $6,450 |
| ETKi | Race 6-Speed Manual | $3,800 |
| ETKi | 4-Speed Auto | $1,450 |
| Covet | 5-Speed Sport Manual | $1,150 |

### Body / Cab / Frame

| Vehicle | Part | Value |
|---------|------|-------|
| T-Series | Cab-over Aero Cab | $58,000 |
| T-Series | Cab-over Sleeper Cab | $39,000 |
| T-Series | Conventional Day Cab | $33,000 |
| T-Series | Cab-over Day Cab | $28,000 |
| MAN TGS | 8x4 Frame (2505mm+800mm) | $26,000 |
| T-Series | Fifthwheel Frame | $12,000 |
| ETK800 | Wagon Unibody | $13,000 |
| ETKi | Unibody | $10,500 |
| Pickup | Crew Cab | $10,500 |
| Pickup | Regular Cab | $7,500 |
| Covet | Unibody | $4,200 |

### Semi Truck Upfits (T-Series)

| Part | Value |
|------|-------|
| Tanker | $80,000 |
| Rollback Car Hauler | $65,000 |
| Dump Body | $35,000 |
| 26ft Dry Van | $30,000 |
| Rollup Door Rear Frame | $4,000 |
| 26ft Flatbed | $17,000 |
| Dump Body Hydraulics | $15,000 |

---

## Rescaling a mod's part values (RLS 2.8)

Under RLS 2.8 a car's dealer price is sum(part values) × 0.72, so moving a mod's price means scaling its parts. Multiply `information.value` of every part under the mod's own `vehicles/<model>/` by one factor (formula in [Fix-Workflow.md](Fix-Workflow.md) Step 4); never touch `vehicles/common/`. If fewer than about half of the mod's parts carry a `value`, first fill the missing ones by category, using medians of the base-game parts in the same category (EvoIX and raiiiu_e30_revamp were filled from covet, sunburst2, etki, vivace and bastion). The scaling rules and the $700 fallback above still apply.

The 2026-11-27 rescale of all 63 repriced mods, its scripts and per-zip factors are recorded in `steamapps/common/BeamNG.drive/real-vehicles-BACKUP/rescale-2026-11-27/`; see [Reference-Prices.md](Reference-Prices.md#part-value-rescale-2026-11-27).

## Diagnosing missing values in mod jbeams

1. **Find all `information` blocks without `value`:**
   ```bash
   unzip -p mod.zip vehicles/mymod/part.jbeam | grep -A8 '"information"' | grep -B5 -v '"value"' | grep '"name"'
   ```

2. **If the part is cosmetic** (trim, paint, decal): `value: 0` or `50–500` is fine

3. **If the part is structural** (body panel, frame section): look up the closest base game equivalent

4. **If the part is mechanical** (engine, trans, brakes): use the scaling table above, anchoring to a comparable base game part

5. **If game falls back to $700**: that's the hardcoded default in `valueCalculator.lua:142` (0.40.6). Any non-trivial part that costs more to repair than $700 needs an explicit `value`.
