# Fix Workflow

## Step 1 — Find which vehicle ID to patch

```bash
python3 -c "
import json, os
BASE = '/home/rupel/.local/share/BeamNG/BeamNG.drive/current/settings/cloud/saves/<savename>/autosave2/career'
for f in sorted(os.listdir(BASE + '/vehicles')):
    vid = f.replace('.json','')
    try:
        v = json.load(open(BASE + '/vehicles/' + f))
        print('id=' + vid + '  model=' + str(v.get('model')) + '  niceName=' + str(v.get('niceName')) + '  configBaseValue=' + str(v.get('configBaseValue')))
    except: pass
"
```

## Step 2 — Read insurance entries

```bash
python3 -c "
import json
ins = json.load(open('<BASE>/career/insurance.json'))
for vid, e in sorted(ins['invVehs'].items()):
    print('id=' + vid + '  initialValue=' + str(e.get('initialValue')) + '  name=' + str(e.get('name')))
"
```

## Step 3 — Find the correct Value from the mod

```bash
# Check the info.json for the specific config (e.g. 4x2_fifthwheel_he)
unzip -p path/to/mod.zip vehicles/<model>/info_<config>.json | grep '"Value"'

# List ALL configs and their Value fields at once
for f in $(unzip -Z1 path/to/mod.zip 'vehicles/<model>/info_*.json'); do
  echo -n "$f: "
  unzip -p path/to/mod.zip "$f" | grep '"Value"'
done
```

## Step 4 — RLS career: check where the dealer price comes from

If the target is RLS career (2.8+), editing info.json `Value` alone does NOT change the dealer price for configs with ≥3 valued parts. Either scale the mod's part values (this also changes repair costs) or override `catalogValueFor`. See [Value-System.md](Value-System.md).

**Recommended: rescale part values, don't override RLS** (decided 2026-11-27; goal "most realistic while balanced prices"). For each mod, multiply `information.value` of every part under `vehicles/<model>/` by one factor:

```
factor = median over the mod's configs of  (target price − 0.72 × fixed parts) / (0.72 × own parts)

own parts   = summed value of the config's parts under vehicles/<model>/
fixed parts = summed value of the config's parts under vehicles/common/
```

- This keeps the mod author's relative part prices, and repair and part-shop costs scale with the car.
- **Never scale parts under `vehicles/common/`**: other cars share them.
- If fewer than about half of a mod's parts carry a `value`, first fill the missing ones by part category (base-game medians, see [JBeam-Part-Values.md](JBeam-Part-Values.md)), then scale. Of the 33 repriced mods, 30 have values on 96–100% of their parts; the sparse ones are EvoIX (23%), Peugeot_205_GTi_Beta (30%) and raiiiu_e30_revamp (15%).
- Some per-config drift is expected and acceptable: a beater or restoration config can't be expressed through part values, and RLS applies its own age and mileage depreciation on top of the catalog price.

Verify live through the in-game MCP server (`http://127.0.0.1:29292/mcp`, tool `run_lua`):

```lua
extensions.load("overhaul_career_market_valueCalculator")
overhaul_career_market_valueCalculator.getVehicleCatalogProfile("<model>", "<config>")
```

It returns `catalogValue`, `catalogSource` (`"parts"` / `"partsCappedVocationalOutlier"` / `"configFallbackSparseParts"` / `"configFallback"` / `"missing"`), `partsRetailValue` and `installedPartCount`. With `catalogSource = "parts"`, the info.json `Value` has no effect on that config's dealer price.

## Step 5 — Fix the mod's info.json (source of truth)

If the `Value` is wrong in the mod zip (e.g. `"Value":4` instead of `$255000`), the zip must be updated:

```bash
# Extract, edit, and repack the zip
cd /tmp && mkdir man_fix && cd man_fix
unzip /path/to/mod.zip vehicles/man/info_4x2_fifthwheel_he.json
# Edit the file: change "Value":4  →  "Value":255000
# Repack (update only this file in the zip)
zip -u /path/to/mod.zip vehicles/man/info_4x2_fifthwheel_he.json
```

## Step 6 — Patch the savegame

Patch **both** autosave slots. For each slot patch **two** files:

### vehicles/N.json — configBaseValue and niceName
```python
import json
v = json.load(open(f'{BASE}/{slot}/career/vehicles/3.json'))
v['configBaseValue'] = 255000
v['niceName'] = 'MAN TGS Euro 6'
json.dump(v, open(f'{BASE}/{slot}/career/vehicles/3.json', 'w'), separators=(',', ':'))
```

### insurance.json — initialValue and name
```python
import json
ins = json.load(open(f'{BASE}/{slot}/career/insurance.json'))
ins['invVehs']['3']['initialValue'] = 255000
ins['invVehs']['3']['name'] = 'MAN TGS Euro 6'
json.dump(ins, open(f'{BASE}/{slot}/career/insurance.json', 'w'), separators=(',', ':'))
```

> Always patch **both** `configBaseValue` and `initialValue`. They can drift apart if the mod was changed after the vehicle was first loaded. Set them to the **same** target value.

## Step 7 — Verify

```bash
python3 -c "
import json
for slot in ['autosave2', 'autosave3']:
    v = json.load(open(f'<BASE>/{slot}/career/vehicles/3.json'))
    ins = json.load(open(f'<BASE>/{slot}/career/insurance.json'))
    print(slot, 'niceName:', v['niceName'], '| configBaseValue:', v['configBaseValue'],
          '| ins.name:', ins['invVehs']['3']['name'],
          '| ins.initialValue:', ins['invVehs']['3']['initialValue'])
"
```

## Common pitfalls

| Issue | Symptom | Fix |
|-------|---------|-----|
| Tier number in info.json | `Value:4`, `Value:2` etc. | Set to actual dollar price; rebuild zip |
| Only patched insurance, not vehicles/N.json | Vehicle shown at wrong value in garage | Patch both files |
| Only patched one autosave slot | Reverting to other slot breaks again | Always loop over both slots |
| niceName not updated | Wrong name in garage UI | Patch `vehicles/N.json` `niceName` key |
| Forgot to exit game before patching | Game overwrites your patch on save | Always patch with game closed |
