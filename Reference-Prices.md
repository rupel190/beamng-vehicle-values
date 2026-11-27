# Reference Prices

All `Value` fields are in USD from the base game `info_*.json` files. Ranges shown are min–max across all configs of that vehicle.

**How to query any vehicle live:**
```bash
model=us_semi   # replace with model folder name
for f in $(unzip -Z1 content/vehicles/${model}.zip "vehicles/${model}/info_*.json" 2>/dev/null); do
  echo -n "$(basename $f .json | sed 's/info_//'):  "
  unzip -p content/vehicles/${model}.zip "$f" | grep -oP '"Value"\s*:\s*\K\d+'
done | sort -t: -k2 -n
```

---

## All Vanilla Vehicles — Price Ranges

### Cars (Hatchback / Sedan / Coupe / Shooting Brake)

| Vehicle | Range | Configs |
|---------|-------|---------|
| Ibishu Covet | $12,000 – $145,000 | 35 |
| Autobello Piccolina | $16,500 – $350,000 | 17 |
| Ibishu Wigeon | $19,000 – $45,000 | 7 |
| Ibishu Miramar | $24,500 – $135,000 | 26 |
| Ibishu Pessima | $24,300 – $204,500 | 34 |
| Hirochi Sunburst | $25,500 – $120,000 | 39 |
| Ibishu BX-Series | $28,500 – $85,000 | 34 |
| Bruckell LeGran | $29,800 – $145,000 | 30 |
| Bruckell Moonhawk | $33,000 – $205,000 | 22 |
| ETK 800-Series | $34,000 – $198,000 | 29 |
| Gavril Barstow | $34,000 – $255,000 | 20 |
| Bruckell Bastion | $34,500 – $138,500 | 20 |
| Soliad Wendover | $36,000 – $350,000 | 23 |
| Gavril Bluebuck | $39,000 – $208,000 | 33 |
| Gavril Grand Marshal | $39,900 – $165,000 | 21 |
| Burnside Special | $41,000 – $155,000 | 21 |
| Bruckell Nine | $45,000 – $120,000 | 25 |
| ETK I-Series | $49,900 – $196,000 | 34 |
| ETK K-Series | $50,000 – $170,000 | 17 |
| Cherrier FCV | $23,500 – $203,600 | 35 |
| Hirochi SBR4 | $48,500 – $406,000 | 22 |
| Civetta Bolide | $180,000 – $490,000 | 20 |
| Civetta Scintilla | $180,000 – $615,000 | 15 |

### SUVs / Pickups / Vans

| Vehicle | Range | Configs |
|---------|-------|---------|
| Ibishu Pigeon | $10,000 – $38,000 | 10 |
| Gavril H-Series (van) | $33,000 – $117,500 | 37 |
| Gavril Roamer | $40,000 – $137,000 | 34 |
| Ibishu Hopper | $37,800 – $230,000 | 25 |
| Gavril D-Series | $31,000 – $230,000 | 72 |
| Autobello Stambecco (van) | $60,000 – $175,000 | 20 |

### Trucks / Commercial

| Vehicle | Range | Configs |
|---------|-------|---------|
| Gavril MD-Series (medium duty) | $70,000 – $465,000 | 33 |
| **Gavril T-Series (semi)** | **$160,000 – $625,000** | **40** |
| Wentward DT40L (bus) | $400,000 – $835,000 | 7 |
| Hirochi HT-55 (haul truck) | $735,000 – $1,200,000 | 9 |
| Hirochi WL-40 (wheel loader) | $900,000 – $1,200,000 | 6 |

### Off-Road / Specialty

| Vehicle | Range | Configs |
|---------|-------|---------|
| FPU Wydra (ATV) | $13,900 – $65,000 | 7 |
| Hirochi Aurata (buggy) | $21,000 – $70,000 | 7 |
| SP Rockbasher (buggy) | $80,000 – $100,000 | 3 |
| SP Dunekicker (trophy) | $425,000 – $605,000 | 3 |

### Trailers

| Vehicle | Range | Configs |
|---------|-------|---------|
| Tanker Trailer | $15,000 – $46,150 | 20 |
| Flatbed Trailer | $32,000 – $51,300 | 22 |
| Container Trailer | $37,000 – $59,000 | 11 |
| Dry Van Trailer | $43,000 – $83,100 | 13 |
| Log Trailer | $45,000 – $60,001 | 14 |
| Frameless Dump Trailer | $55,500 – $59,500 | 3 |

---

## T-Series Detailed Configs

Key anchor points for commercial truck comparisons:

| Config | Configuration Name | Value |
|--------|--------------------|-------|
| t82_base | T82 Base (M) | $170,000 |
| tc83_base | TC83 Base | $225,000 |
| t83_base | T83 Base (M) | $235,000 |
| t83_sleeper | T83 Sleeper (M) | $302,000 |
| tc83_longhaul | TC83 Long Haul | $320,000 |
| t83_longhaul | T83 Long Haul (M) | $325,000 |
| t83_longhaul_custom | T83 Long Haul Custom | $375,000 |
| t83_custom | T83 Custom (M) | $480,000 |

---

## Sizing Up a Modded Vehicle

1. **Identify the vehicle class** — use the table above to find the right bracket
2. **What drivetrain?** 4x2 < 6x4 < 8x4/8x8 (more axles = more expensive)
3. **What engine rating?** "18.480" = 480hp — higher = pricier; +10–20% per tier
4. **Spec level?** Fleet < Base < High End (+10–25%); standard < offroad (+10–15%); +crane (+15–25%)
5. **Compare to the closest T-Series or MD-Series config**

### MAN TGS estimated values

| Config | Configuration | Estimate |
|--------|---------------|----------|
| 4x2_cargobox | 18.320 4x2 Cargo Box | ~$130,000 |
| 4x2_fifthwheel | 18.420 4x2 Fifth Wheel | ~$175,000 |
| 4x2_fifthwheel_fleet | 18.440 Fleet | ~$195,000 |
| **4x2_fifthwheel_he** | **18.480 High End** | **~$245,000** |
| 4x2_fifthwheel_longhaul | 18.420 Long Haul | ~$225,000 |
| 4x2_fifthwheel_longhaul_he | 18.480 Long Haul HE | ~$285,000 |
| 6x4_fifthwheel | 33.400 6x4 | ~$305,000 |
| 6x4_fifthwheel_longhaul_he | 33.500 6x4 LH HE | ~$410,000 |
| 8x4_fifthwheel_hd | 41.500 8x4 HD | ~$490,000 |
| 8x8_dumper_quarry | 41.500 8x8 Quarry | ~$585,000 |

> These are estimates based on T-Series comparison. Adjust for economy balance.

## Mod Vehicles — Reviewed & Fixed Prices

Mods that have been checked against vanilla prices and patched. Backup of originals kept as `*_original_bak.zip`.

> These are info.json `Value`s. Under RLS 2.8+ they only reach the dealer where a config has fewer than 3 valued parts, unless the mod's part values were rescaled or a `catalogValueFor` override is installed. See [Value-System.md](Value-System.md). The part values in all of these zips were rescaled on 2026-11-27 so RLS's dealer price lands near these `Value`s; see [Part-value rescale](#part-value-rescale-2026-11-27) below.

### Cars / Rally

| Vehicle | Mod File | Config | Fixed Value | Vanilla Anchor | Notes |
|---------|----------|--------|-------------|----------------|-------|
| Peugeot Quasar 1984 concept (AWD) | `PeugeotQuasar_BAIXXO_v2.zip` | Base/Road-legal/Track (PC7) | $125k–$135k | ETK K-Series top $170k | 4 configs; broken field names (ConfigType→Config Type, Name→Configuration); all missing PC/Drivetrain/Transmission; biturbo 1.8 + Covet Stage3 |
| Peugeot Quasar 1984 concept | `PeugeotQuasar_BAIXXO_v2.zip` | Extreme (PC8) | $165,000 | — | Stage3 internals + sequential; highest spec |
| Peugeot 205 1983–98 (FWD) | `Peugeot205JP.zip` | Base models: XE/XL/XR/diesel (PC2) | $9,500–$16,000 | Covet base $12k | 33 configs; all at PC3 placeholder; 10 engine tiers; base/diesel → PC2, GTI 1.9 family → PC4, Cup/Rally → PC5 |
| Peugeot 205 | `Peugeot205JP.zip` | Mid perf: GTX/GTI 1.6/Rallye (PC3) | $15,000–$19,500 | — | |
| Peugeot 205 | `Peugeot205JP.zip` | GTI 1.9 family + specials (PC4) | $22,500–$38,000 | — | LeMans ↓ from $34k; Tolman ↓ from $76k (130hp doesn't warrant BMW M3 money) |
| Peugeot 205 | `Peugeot205JP.zip` | Cup (stage1 race) / Rally (cage+comp) (PC5) | $38,000–$40,000 | — | Full race builds |
| Peugeot 205 GTi 1.9 (FWD) | `Peugeot_205_GTi_Beta_061.zip` | 1.9L (M) (PC4) | $22,500 | 205JP GTi 1.9 anchor | Single config; beta mod (v0.61) by Teh Daemon; $2,100 placeholder; XU9J4 ~129hp confirmed via torque curve; no .pc files |
| Renault Mégane Scénic RTX 1996–99 (FWD) | `ScenicJP.zip` | RTX (M) (PC4) | $34,000 | LeGran base $29,800 | Single config; $2,300 placeholder; turbo 2.0L + LSD + 6MT — info metadata (Power/Fuel/Induction) is wrong but left as-is |
| VW Scirocco II 1981–92 (FWD) | `SciroccoRemaster.zip` | 53 configs — all had dev-scale prices ($100–$5k) | $8,500–$82,000 | Covet anchor | Scaled to career range; PC fixed for 14 configs (Drift was PC1→PC5); 4 engine tiers |
| Mercedes-AMG SL 63 2022+ (631hp AWD) | `Mercedes Benz SL63_V1.3 Release.zip` | SL63 / SL63 US (PC8) | $158,000 | Civetta Bolide base $180k | All were "Custom" Config Type; Mansory/Maybach prices were inverted; $+1 US trick removed |
| Mercedes-AMG SL 63 | `Mercedes Benz SL63_V1.3 Release.zip` | SE Performance / SE Performance US (PC8) | $198,000 | — | |
| Mercedes-AMG SL 63 | `Mercedes Benz SL63_V1.3 Release.zip` | SL680 Maybach (PC8) | $265,000 | — | Factory luxury variant |
| Mercedes-AMG SL 63 | `Mercedes Benz SL63_V1.3 Release.zip` | Mansory (PC8) | $325,000 | — | Aftermarket tuner — most expensive, above Maybach |
| Volvo 140 Series 1966–74 (RWD) | `v140sV2.zip` | 2-Door Sedan Base (M/A) (PC3) | $30–31k | LeGran base $29,800 | All 15 at $9,500/PC3 placeholder; created 2 missing wagon info files |
| Volvo 140 Series | `v140sV2.zip` | 2-Door Pickup Base (A) (PC3) | $29,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | 2-Door Pickup A-traktor (M) (PC2) | $18,000 | — | Swedish speed-limited teen vehicle, PC bumped down |
| Volvo 140 Series | `v140sV2.zip` | 4-Door Sedan Base (M/A) (PC3) | $32–33k | — | |
| Volvo 140 Series | `v140sV2.zip` | 4-Door Luxury Sedan Base (A) (PC3) | $38,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | 4-Door Luxury Sedan Stance (M) (PC3) | $42,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | Wagon Base (M/A) (PC3) | $34–35k | — | |
| Volvo 140 Series | `v140sV2.zip` | Wagon Heavy Load (A) (PC3) | $37,000 | — | NEW info file created from scratch |
| Volvo 140 Series | `v140sV2.zip` | Skogscustom 2.0 perf (PC4) | $43,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | Rally 2.0 perf (PC4) | $52,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | Drift 2.0 race ECU (PC5) | $55,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | Pickup 8.9L Diesel bus-engine (PC5) | $65,000 | — | Literally uses BeamNG city bus engine |
| Volvo 140 Series | `v140sV2.zip` | Drag V8 Stage2 (PC6) | $82,000 | — | |
| Volvo 140 Series | `v140sV2.zip` | Wagon V8 Off-road Stage3 (PC6) | $90,000 | — | NEW info file created; most powerful config |
| VW Beetle Type 1 (41–807hp, RWD) | `bug-VW-type1.1.zip` | 1200 EU/US Hardtop (PC2) | $14,500 | Piccolina 110A $16,500 | All 28 configs were $8,500/PC2 placeholder; also fixed PC for high-power variants |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | 1200 Ragtop / 1200 Auto (PC2) | $15,000 | — | Soft top / auto premium |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | 1600 EU/US Hardtop (PC2) | $16,500 | Piccolina 110A $16,500 | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | 1600 Ragtop / 1600 Auto (PC2) | $17,000 | — | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Diesel 36hp (PC2) | $13,000 | — | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Pé de Boi 40hp (PC2) | $12,000 | — | Spartan Brazilian market trim |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Old Rusted (PC2) | $7,500 | — | Damaged barn find |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Old Rusted Restored (PC2) | $22,000 | — | Restoration premium |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Luxury / Police / Polizei / Antarctica / Camping (PC2) | $19k–$21k | Piccolina Carabinieri $19,900 | 79hp luxury/police tier |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Off-Road 138hp (PC4) | $34,000 | Piccolina Baja $49k | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Black Edition 190hp (PC4) | $36,000 | — | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Barebone 236hp (PC5) | $43,000 | Piccolina 150 Corse $42k | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Tuned 303hp (PC6) | $58,000 | Covet MR Turbo $70k | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Herbie 1980 Rusty 594hp (PC7) | $62,000 | — | Herbie movie cars |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Herbie 1977 648hp (PC7) | $78,000 | — | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Herbie 1997 672hp (PC7) | $82,000 | — | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Herbie 1969 696hp (PC7) | $85,000 | — | |
| VW Beetle Type 1 | `bug-VW-type1.1.zip` | Herbie 2005 807hp (PC8) | $95,000 | — | Most powerful Herbie |
| Ford Crown Victoria 1999 (V8 RWD Auto) | `FordCrownVic.zip` | Stock (PC3) | $40,000 | Grand Marshal Fleet $39,900 | No Value at all in original — game falls back to generic default |
| Ford Crown Victoria 1999 (V8 RWD Auto) | `FordCrownVic.zip` | Taxi (PC3) | $42,000 | Grand Marshal Taxi $41,200 | |
| Ford Crown Victoria 1999 (V8 RWD Auto) | `FordCrownVic.zip` | P71 Interceptor Livery 1 (PC4) | $47,000 | Grand Marshal Police Package $46,900 | Police pursuit package; both liveries identical spec |
| Ford Crown Victoria 1999 (V8 RWD Auto) | `FordCrownVic.zip` | P71 Interceptor Livery 2 (PC4) | $47,000 | Grand Marshal Police Package $46,900 | Different livery only |
| VW Polo R WRC (1.6T 315hp, AWD) | `Polo_WRC_refreshd.zip` | Tarmac (M) | $150,000 | Sunburst NGRC1 Gravel $115k / SBR4 NGRC2 Rally $135k | WRC-tier above NGRC1; original was $70k (NGRC2-level, wrong) |
| VW Polo R WRC (1.6T 315hp, AWD) | `Polo_WRC_refreshd.zip` | Gravel (M) | $160,000 | — | +$10k gravel premium over tarmac config |
| Toyota Supra JZA80 1993–98 (RWD) | `estjza80.zip` | SZ / SE NA variants (PC6) | $54k–$62k | ETK K-Series base $50k | All 23 configs stuck at PC7; NA variants corrected to PC6; big builds to PC8 |
| Toyota Supra JZA80 | `estjza80.zip` | Turbo / Turbo Targa (PC7) | $82k–$86k | ETK K-Series mid | Stock 2JZ-GTE twin-turbo ~320hp |
| Toyota Supra JZA80 | `estjza80.zip` | RZ (PC7) | $90,000 | — | Top factory spec, 6-speed |
| Toyota Supra JZA80 | `estjza80.zip` | TRD 3000GT / c1 / Drift (PC7) | $88k–$98k | — | Stage 1–2 builds; Drift was grossly overpriced at $164k |
| Toyota Supra JZA80 | `estjza80.zip` | JUN Akira / Top Secret RB26 (PC8) | $140,000 | — | Stage 3 ST / RB26 swap |
| Toyota Supra JZA80 | `estjza80.zip` | ChargeSpeed / Wangan / Paul F&F (PC8) | $155k–$180k | SBR4 high-spec | Stage 3–4 builds; ChargeSpeed was $280k, Paul was $290k (both massively overpriced) |
| Toyota Supra JZA80 | `estjza80.zip` | Street Drag / Top Secret GT300 (PC8) | $205k / $215k | — | Stage 4 ST — most extreme builds; GT300 was only $110k (severely underpriced) |
| Audi R8 V10 2016–24 (AWD) | `raiiiu_audir8_v3.5.zip` | Standard V10 configs x10 (PC8) | $180,000 | Civetta Bolide base $180k | 11 configs; all missing PC entirely; Factory variants stay Factory; ABT/Vorsteiner/Hycade → Custom; Widebody has race ECU+internals |
| Audi R8 V10 | `raiiiu_audir8_v3.5.zip` | Widebody (PC8, Custom) | $210,000 | — | Race ECU + ultra internals; only mechanically distinct config |
| Audi A8L / S8 2018+ (AWD) | `Audi_A8_V11_RELEASE_PHAIEN.zip` | A8L 50/55 TFSI + Horch — V6 (PC6) | $101k–$171k | ETK K-Series range | 6 configs all at PC8 (wrong); V6 → PC6; Horch is luxury trim of same V6 engine |
| Audi A8L / S8 | `Audi_A8_V11_RELEASE_PHAIEN.zip` | 60 TFSI / S8 / S8 Black — V8 (PC7) | $115k–$161k | — | V8 configs → PC7; values realistic for luxury sedan segment |
| Bentley Bentayga 2016+ (AWD) | `raiiiu_bentleybentaga.zip` | I4/I5 economy swaps (PC4) | $85,000 | — | 20 configs all $191k flat; joke economy engine swaps (TDI, GV80, Santa Fe) → PC4; tuner kits → Custom |
| Bentley Bentayga | `raiiiu_bentleybentaga.zip` | V6 Hybrid / V8 Diesel (PC6) | $175k / $180k | — | V6 hybrid Activity; V8 diesel Activity+Onyx |
| Bentley Bentayga | `raiiiu_bentleybentaga.zip` | V8 petrol (PC7) | $185k–$200k | — | V8 Activity/Design (Factory); V8 Onyx (Custom tuner) |
| Bentley Bentayga | `raiiiu_bentleybentaga.zip` | W12 standard (PC8) | $205k–$220k | Civetta Bolide base $180k | Activity/Black Ed/Signature/Mulliner/Speed; Speed has stage2 internals+sport ECU |
| Bentley Bentayga | `raiiiu_bentleybentaga.zip` | W12 tuner kits / Rally (PC8, Custom) | $215k–$235k | — | Lumma/Mansory/Onyx/Prior/StarTech/Rally → Custom; stage3 turbo, RWD |
| BMW E30 1982–94 (RWD) | `raiiiu_e30_revamp.zip` | Stock (PC3) / Frame (PC3) | $16,000 / $14,000 | Covet range | 5 configs all PC4/$6,200; Stock→Factory; Frame→Custom (stripped) |
| BMW E30 | `raiiiu_e30_revamp.zip` | Stig (PC4) / Drift + Race Group A (PC5) | $24k / $28k–$30k | — | Group A engine in Drift+Race; all non-Stock → Custom |
| Genesis G90 2017+ (AWD/RWD) | `raiiiu_genesisg90_release.zip` | 3.3 TT V6 AWD/RWD (PC5) | $85k–$88k | ETK K-Series mid | 6 configs all $110k flat; V6→PC5, V8→PC6; Azu's supercharged→PC7 |
| Genesis G90 | `raiiiu_genesisg90_release.zip` | 5.0 V8 AWD/RWD (PC6) | $102k–$108k | — | Anti-Chrome cosmetic → Custom |
| Genesis G90 | `raiiiu_genesisg90_release.zip` | Azu's Config — V8 stage3 SC (PC7) | $145,000 | — | Race ECU + stage3 supercharger + ultra mounts |
| Honda Civic (FWD/AWD/RWD) | `raiiiu_hondacivic_betarelease_V15.zip` | Base 1.6 FWD (PC3) / Stripped (PC3) | $15,500 / $13,000 | Covet base $12k | 7 configs all PC3/$11,500; all use 1.8 engine despite "1.6" labels; swap configs→Custom |
| Honda Civic | `raiiiu_hondacivic_betarelease_V15.zip` | AWD/RWD swaps + Tuned + Drift (PC4) | $21k–$25k | — | Turbo stage1–2; drivetrain swaps |
| Honda Civic | `raiiiu_hondacivic_betarelease_V15.zip` | Azu's Ricebox — turbo stage3 + AWD race (PC6) | $34,000 | — | Race ECU + stage2 internals |
| Toyota Camry XV40/XV50 (FWD/AWD) | `raiiiu_camryrevamp_v36.zip` | I4 2.4/2.5 base (PC3) | $15,500–$17,000 | Covet range | 15 configs all PC3/$11,500; Construction/Arab Drift/Stance→Custom; AWD Drivetrain fixed FWD→AWD |
| Toyota Camry | `raiiiu_camryrevamp_v36.zip` | V6 3.5 FWD (PC4) | $23k–$26k | LeGran range | SE/V6/Police/Undercover; Police+Undercover→Factory |
| Toyota Camry | `raiiiu_camryrevamp_v36.zip` | V6 AWD race — Miko/Race (PC5) | $32k–$35k | — | Custom; AWD_race transfer case |
| Toyota Camry | `raiiiu_camryrevamp_v36.zip` | V8 large + stage3 SC (PC7, Custom) | $68,000 | — | Supercharged V8 swap; only config with PC missing originally |
| Volvo XC90 2015+ (AWD) | `raiiiu_xc90revamp.zip` | All 10 configs (PC4) | $58k–$68k | ETK K-Series base | All PC=0 (invalid!); all $19,900 placeholder; no engine differentiation in jbeam; Recharge=PHEV badge only |
| Bugatti Veyron (AWD) | `fps_veyron_PBR_hotfix.zip` | All 6 configs (PC8) | $1,900,000 | — | All missing PC; all W16 max-spec (stage3 TT + ultra internals + race ECU); values flat $1.9M fine |
| Lamborghini Countach 1974–90 (RWD) | `countach_0151.zip` | LP400 variants (PC7) | $220k–$2.25M | — | 28 configs; LP400 engine→PC7; LP5000QV/JOTA/TT/WW→PC8; Powerglow fixed $17M→$1.02M; 2 broken JSON files hand-crafted |
| Lamborghini Countach | `countach_0151.zip` | LP5000QV / JOTA / WW / TT variants (PC8) | $476k–$1.25M | Civetta Bolide top | Higher-powered variants; TT = LP400 engine + turbo stage2 |
| Lamborghini Gallardo 2003–13 (AWD/RWD) | `lamborghini-gallardo-improved.zip` | LP550-2 / LP560-4 / LP570-4 (PC8) | $180k–$500k | Civetta Bolide range | All PC=13/14/18 (invalid!); Polizia was $0; Bicolores too low; LW/Race/TT/Ultra all massively overpriced |
| Mercedes-AMG ONE (RWD hybrid) | `MercedesAMGONE_V10_RELEASE_PHAIEN.zip` | All 6 configs (PC8) | $3.27M–$3.3M | — | All missing PC; all identical F1-hybrid V6 engine; values fine |
| Mitsubishi Evo IX (AWD) | `EvoIX.zip` | All 4 rally configs (PC8) | $100,000 | — | PC7+PC9 (invalid) → all PC8; full WRC-spec rally cars |
| Nissan GT-R R35 (AWD) | `NissanGT-R_R35_fix.zip` | Stock variants (PC7) | $80k–$170k | ETK K-Series top | 13 configs all missing PC; 5 stock variants PC7; Nismo $95k→$145k |
| Nissan GT-R R35 | `NissanGT-R_R35_fix.zip` | Nismo / LW / Track / Drag / Sleeper (PC8) | $145k–$205k | — | Race ECU / stage2+3 builds; LW = Liberty Walk body kit |
| Pagani Huayra (RWD) | `Pagani_Huayra_rework.zip` | All 9 configs (PC8) | $2M–$4.5M | — | All PC=9 (invalid) → PC8; values fine; BC/Race/Drag have upgraded turbos/internals |
| VW Fox 1987–93 (FWD) | `VWFox (1).zip` | Fox GL / Fox Wagon (PC3) | $9,000 / $8,500 | Covet base $12k | All prices were $3.5k–$8.5k placeholders; added PC+Config Type to every config |
| VW Fox 1987–93 | `VWFox (1).zip` | Fox Hotboi Coupe / Hotboi Wagon (PC3) | $11,500 / $12,500 | — | Custom stance builds; same engine as stock |
| VW Fox 1987–93 | `VWFox (1).zip` | Fox Battle Wagon / Fox DTM / Fox Rally (PC5) | $24k / $22k / $25k | Covet Turbo bracket | T3 Turbo ~200hp; cage + rally prep; Config Type: Custom |
| BMW E30 1982–94 (matissator) | `matissator_e30.zip` | M10 1.6/1.8 / M20 2.0 / Eta / M21 diesel (PC3) | $1k–$27.5k | Covet range | 51 configs; base engines→PC3; had PC4 wrong; beater=$1k intentional |
| BMW E30 (matissator) | `matissator_e30.zip` | M20 B23 2.3 / M20 B25 2.5 / Alpina C12.3 (PC4) | $13k–$32.5k | — | 323i/325i family + undercover police |
| BMW E30 (matissator) | `matissator_e30.zip` | S14 / M50 / M30 swaps — Mtech2 / track / drift (PC5) | $18k–$105k | — | 320is+trackday(S14); streetdrift+showcar+tuned(M50 2.5); prodriftberline+Mr_pr1nc(M30 3.x) |
| BMW E30 (matissator) | `matissator_e30.zip` | Custom 3.0 V8-internals builds — Mr_pr1nc_2/szymus (PC6) | $80k–$85k | — | Both use same custom 3.0 + race ECU + internals_44; PC4→PC6 for Mr_pr1nc_2 |
| BMW E30 (matissator) | `matissator_e30.zip` | Alpina B32.7 (PC7) | $100k–$102k | — | M20 B27 Alpina; modder's collector-value choice; intentionally high |
| BMW E30 (matissator) | `matissator_e30.zip` | Sleeper RB26/RB28 HKS (PC8, Custom) | $89,000 | — | PC10→PC8; GT-R engine swap with HKS internals |
| BMW E34 5-series 1988–96 (matissator) | `matissator_e34.zip` | 518i–525i diesel/gas (PC4) | $4k–$11k | Covet range | 90 configs; 11 broken JSONs (missing comma fixed); base trims |
| BMW E34 (matissator) | `matissator_e34.zip` | 525i–540i range (PC5–PC6) | $13k–$38k | ETK range | 525i/530i/535i = PC5; 540i V8 = PC6; Alpina B10 = PC7 |
| BMW E34 (matissator) | `matissator_e34.zip` | M5 / specials (PC8) | $36k–$134k | — | 30 configs fixed PC9→8, PC10→8, PC11→8; M5 touring rare; TMS500 race builds |
| BMW E36 3-series 1990–99 | `bmwe36_revamp_adamplg.zip` | M10/M40/M43/1.7d diesel variants (PC3) | $9.5k–$12k | Covet base | 70 configs all PC6/$39,500; 5 broken JSONs (comma fix); 316→PC3 |
| BMW E36 | `bmwe36_revamp_adamplg.zip` | 318is/1.9is / 2.0M50/52 / 323i / 325i / 325td (PC4) | $12.5k–$18k | — | 1.8is DOHC → PC4; 2.5L M50/M52 → PC4 |
| BMW E36 | `bmwe36_revamp_adamplg.zip` | 328i / M3 3.0 / Alpina B2.8/B3 / track builds (PC5) | $18k–$33k | — | M52 2.8L 328i; S50B30 M3 3.0; S52 US M3 |
| BMW E36 | `bmwe36_revamp_adamplg.zip` | M3 3.2 / Alpina B8 4.6 (PC6) | $38k–$55k | ETK K-Series range | S50B32 Euro M3 3.2; Alpina B8 4.6 V8 |
| BMW E60 5-series 2007–10 | `bmw_5-series_e60_stef_pedro.zip` | 520d/520i (I4, PC4) | $26k–$27k | LeGran range | 27 configs; M5 was PC11; all Config Type "Custom"→"Factory"; values scaled $10–88k |
| BMW E60 | `bmw_5-series_e60_stef_pedro.zip` | 523i / 525d (PC4–PC5) | $30k–$34k | — | N53 I6 = PC4; I6 diesel = PC5 |
| BMW E60 | `bmw_5-series_e60_stef_pedro.zip` | 530d/530i / xDrive variants (PC5) | $37k–$42k | ETK K-Series base | I6 gas and diesel; xDrive +$4k |
| BMW E60 | `bmw_5-series_e60_stef_pedro.zip` | 535d / 535i / 540i (PC6) | $46k–$55k | — | 535d I6 diesel; 535i TT I6; 540i N62 V8 |
| BMW E60 | `bmw_5-series_e60_stef_pedro.zip` | 550i (V8, PC7) | $62k–$63k | — | N62 V8 368hp |
| BMW E60 | `bmw_5-series_e60_stef_pedro.zip` | M5 (V10, PC8) | $85k–$86k | ETK K-Series top | S85 V10 507hp; PC11→PC8 |
| BMW E90/E92/E93 3-series 2006–13 | `bmw_M3_e92_rework_ringt0n_fixed.zip` | 318i (PC3) / 320d/i / 325d (PC4) | $20k–$28k | Covet range | 86 configs; all Config Type "Custom"→"Factory"; values scaled $17–280k |
| BMW E90/E92 | `bmw_M3_e92_rework_ringt0n_fixed.zip` | 325i/xi / 328i/xi / 330d/dx (PC5) | $30.5k–$39k | LeGran range | AWD xDrive +$3k premium |
| BMW E90/E92 | `bmw_M3_e92_rework_ringt0n_fixed.zip` | 330i / 330xi FL / 335d / 335i FL (PC6) | $36.5k–$50k | ETK K-Series base | 335i FL fixed PC6→PC7 for consistency |
| BMW E90/E92 | `bmw_M3_e92_rework_ringt0n_fixed.zip` | 335i/xi pre-FL / 335is (PC7) | $43k–$52k | ETK K-Series mid | 330xi pre-FL fixed PC5→PC6 |
| BMW E92 M3 | `bmw_M3_e92_rework_ringt0n_fixed.zip` | M3 standard (PC8, Factory) | $62k–$65k | — | S65 V8 414hp |
| BMW E92 M3 | `bmw_M3_e92_rework_ringt0n_fixed.zip` | M3 GTS / LB / custom track builds (PC8, Custom) | $88k–$280k | — | GTS factory=$155k; LB kits; m3_tuned 747hp Nighthawk=$280k; PC9/10/16→PC8 |

### Trucks

| Vehicle | Mod File | Config | Fixed Value | Notes |
|---------|----------|--------|-------------|-------|
| MAN TGS Euro 6 | `MAN-TGS_fix_pto_and_pricing.zip` | 4x2 Cargo Box | ~$130,000 | T-Series anchor; see estimates table above |
| MAN TGS Euro 6 | `MAN-TGS_fix_pto_and_pricing.zip` | 4x2 Fifth Wheel | ~$175,000 | |
| MAN TGS Euro 6 | `MAN-TGS_fix_pto_and_pricing.zip` | 4x2 Fifth Wheel HE | ~$245,000 | |
| MAN TGS Euro 6 | `MAN-TGS_fix_pto_and_pricing.zip` | 6x4 Fifth Wheel | ~$305,000 | |
| MAN TGS Euro 6 | `MAN-TGS_fix_pto_and_pricing.zip` | 8x8 Quarry Dumper | ~$585,000 | |

### Part-value rescale (2026-11-27)

RLS 2.8 bypassed most of the April info.json prices (see [Value-System.md](Value-System.md)), so each repriced mod's own parts (`vehicles/<model>/`, never `vehicles/common/`) were multiplied by one factor so that RLS's dealer price lands near the info.json `Value`. Method: [Fix-Workflow.md](Fix-Workflow.md) Step 4. The zips are in `steamapps/common/BeamNG.drive/mods/real-vehicles-repriced/`.

Result, checked live in RLS: for the mods in the tables above, 420 of 720 configs are within ±25% of our `Value` (159 before), median RLS/`Value` ratio 1.01 (was 0.79). For the 30 mods marked "no" below: 2,300 of 2,806 configs within ±25%, median ratio 1.01. One factor per mod can't fit every config, so for a few mods the median error went up (`evo_vi_fox`, `VWFox (1)`, `audi_a6_andronisk_v12`, `bmw_5-series_e60_stef_pedro`, `matissator_e34`).

The rows marked "no" were repriced in April but never entered in the tables above; their prices are in their info.json files and, after the rescale, in `rls_live_prices_after.json`.

- **Record:** `steamapps/common/BeamNG.drive/real-vehicles-BACKUP/rescale-2026-11-27/`: `README.md`, `factors.tsv` (source of the table below), `rls_live_prices_after.json`, and the scripts (`plan_rescale.py`, `apply_rescale.py`, `expected_values.py`, `rls_parts_price.py`). Re-run with `plan_rescale.py` then `apply_rescale.py`, game closed.
- **Backups** in `real-vehicles-BACKUP/`: `<name>_repriced_bak.zip` (April prices, original parts, right before the rescale) and `<name>_original_bak.zip` (author originals, pre-April).
- **Rollback one mod:** copy `<name>_repriced_bak.zip` back over `mods/real-vehicles-repriced/<name>.zip`.
- **Median price error** = median over the mod's configs of |RLS price / `Value` − 1|.

| Mod File | Part factor | Valued parts | Median price error before → after | Configs | In tables above |
|----------|-------------|--------------|-----------------------------------|---------|-----------------|
| `Ananda_Andika_Suzuki_Carry.zip` | ×1.89 | 99% | 47% → 17% | 21 | no |
| `Audi_A8_V11_RELEASE_PHAIEN.zip` | ×1.77 | 100% | 42% → 18% | 6 | yes |
| `Beef_Edited_Poppukorn_Suzuki_Fronx_v104.zip` | ×1.24 | 100% | 18% → 2% | 44 | no |
| `Beef_Innova_Reborn.zip` | ×0.92 | 99% | 13% → 9% | 32 | no |
| `Beef_TNGA_Innova.zip` | ×1.73 | 100% | 42% → 13% | 29 | no |
| `EvoIX.zip` | ×5.90 | 23% (+55 filled) | 97% → 8% | 4 | yes |
| `FordCrownVic.zip` | — | 100% | not rescaled: old-format `.pc`, RLS uses config `Value` (already exact) | 0 | yes |
| `GMA_T50Frix.zip` | ×4.12 | 100% | 76% → 6% | 71 | no |
| `LRDefender110X.zip` | ×1.61 | 99% | 38% → 15% | 43 | no |
| `MAN-TGS_fix_pto_and_pricing.zip` | ×2.15 | 100% | 53% → 13% | 56 | yes |
| `Mercedes Benz SL63_V1.3 Release.zip` | ×2.39 | 100% | 57% → 14% | 6 | yes |
| `MercedesAMGONE_V10_RELEASE_PHAIEN.zip` | ×15.15 | 99% | 93% → 0% | 6 | yes |
| `NissanGT-R_R35_fix.zip` | ×1.70 | 100% | 41% → 31% | 13 | yes |
| `Nissan_silvia_S15.zip` | ×1.56 | 97% | 38% → 33% | 30 | no |
| `Pagani_Huayra_rework.zip` | ×22.81 | 96% | 95% → 10% | 9 | yes |
| `Peugeot205JP.zip` | ×0.64 | 100% | 54% → 19% | 33 | yes |
| `PeugeotQuasar_BAIXXO_v2.zip` | ×0.76 | 99% | 31% → 4% | 4 | yes |
| `Peugeot_205_GTi_Beta_061.zip` | — | 30% | not rescaled | 0 | yes |
| `Polo_WRC_refreshd.zip` | ×1.66 | 100% | 40% → 0% | 1 | yes |
| `Raffa_Toyota_Raize.zip` | ×0.71 | 100% | 41% → 10% | 30 | no |
| `ScenicJP.zip` | ×1.57 | 99% | 36% → 0% | 1 | yes |
| `SciroccoRemaster.zip` | ×2.61 | 99% | 61% → 20% | 53 | yes |
| `VWFox (1).zip` | ×0.87 | 99% | 26% → 34% | 7 | yes |
| `acm_haval_f7_GR_22_07_2025_final.zip` | ×0.84 | 99% | 18% → 11% | 17 | no |
| `audi_a6_andronisk_v12.zip` | ×1.14 | 87% | 18% → 24% | 16 | no |
| `avantime_v206.zip` | ×1.56 | 100% | 36% → 2% | 20 | no |
| `bmw_5-series_e60_stef_pedro.zip` | ×0.96 | 100% | 18% → 21% | 27 | yes |
| `bmw_M3_e92_rework_ringt0n_fixed.zip` | ×0.63 | 100% | 71% → 21% | 85 | yes |
| `bmwe36_revamp_adamplg.zip` | ×0.72 | 100% | 41% → 27% | 70 | yes |
| `bug-VW-type1.1.zip` | ×0.90 | 98% | 24% → 14% | 27 | yes |
| `countach_0151.zip` | ×3.89 | 100% | 74% → 36% | 28 | yes |
| `daciapack_kajto_fastlane.zip` | ×0.38 | 100% | 152% → 6% | 1378 | no |
| `docroswagge_ax1casper_upd6.zip` | ×0.84 | 98% | 19% → 11% | 13 | no |
| `docroswagge_exy10sera.zip` | ×0.81 | 99% | 24% → 4% | 11 | no |
| `estjza80.zip` | ×1.48 | 100% | 31% → 27% | 22 | yes |
| `evo_vi_fox.zip` | ×1.78 | 100% | 51% → 59% | 33 | no |
| `ford_smax_fastlane_kajto.zip` | ×0.98 | 100% | 10% → 10% | 303 | no |
| `fordcrownvictoria.zip` | ×1.22 | 94% | 18% → 5% | 46 | no |
| `fps_veyron_PBR_hotfix.zip` | ×15.31 | 100% | 93% → 3% | 6 | yes |
| `innocent_TriX_lizt_smod_Bugatti_Chiron.zip` | ×31.01 | 100% | 97% → 21% | 28 | no |
| `lamborghini-gallardo-improved.zip` | ×4.31 | 100% | 77% → 14% | 18 | yes |
| `maluch_remastered_16.zip` | ×0.31 | 89% | 194% → 39% | 153 | no |
| `matcharger.zip` | ×3.59 | 100% | 61% → 36% | 72 | no |
| `matissator_e30.zip` | ×1.27 | 100% | 39% → 35% | 51 | yes |
| `matissator_e34.zip` | ×1.04 | 100% | 50% → 52% | 88 | yes |
| `mbclass_fastlane.zip` | ×1.27 | 100% | 20% → 5% | 24 | no |
| `meowbronco.zip` | ×1.74 | 99% | 52% → 25% | 4 | no |
| `mestari_q8_v3.zip` | ×1.77 | 99% | 43% → 22% | 11 | no |
| `nissan-370z_ABfixv2.zip` | ×0.53 | 100% | 87% → 18% | 18 | no |
| `oldsfullsize_demo.zip` | ×11.16 | 99% | 60% → 57% | 101 | no |
| `qashqai16_fastlane.zip` | ×0.69 | 100% | 43% → 7% | 51 | no |
| `raiiiu_audir8_v3.5.zip` | ×0.98 | 100% | 2% → 1% | 11 | yes |
| `raiiiu_bentleybentaga.zip` | ×4.10 | 100% | 75% → 3% | 20 | yes |
| `raiiiu_camryrevamp_v36.zip` | ×0.99 | 99% | 22% → 21% | 15 | yes |
| `raiiiu_e30_revamp.zip` | ×3.32 | 15% (+44 filled) | 0% → 1% | 5 | yes |
| `raiiiu_genesisg90_release.zip` | ×2.36 | 100% | 57% → 2% | 6 | yes |
| `raiiiu_hondacivic_betarelease_V15.zip` | ×0.79 | 99% | 25% → 10% | 7 | yes |
| `raiiiu_xc90revamp.zip` | ×2.10 | 100% | 52% → 6% | 10 | yes |
| `s550.zip` | ×0.85 | 99% | 23% → 21% | 40 | no |
| `skodafabia2rework.zip` | ×1.31 | 100% | 23% → 12% | 38 | no |
| `v140sV2.zip` | ×1.61 | 99% | 35% → 8% | 17 | yes |
| `v_1_1_tgr2020_remods.zip` | ×1.41 | 100% | 28% → 8% | 48 | no |
| `wcharger_lj.zip` | ×2.22 | 100% | 54% → 21% | 45 | no |

### Known broken mods

| Mod File | Problem |
|----------|---------|
| `W124Update4.zip` | Packaged one folder deep (`W124Update4/vehicles/...`), so the game never loads it. The original download already had that layout. |
| `Peugeot_205_GTi_Beta_061.zip` | Ships `info_1p9M.json` but no `.pc` at all, so RLS prices it at $0 (`catalogSource = "missing"`). |

---

## Quick Sanity Check

- Is the value within ±30% of a comparable vanilla config? ✓
- For trucks: `Value > 100,000`? (anything below $50k for a full semi is suspicious) ✓
- Does the config family order make sense? fleet < base < HE; road < offroad < crane ✓
