# MW Weapons

### Development Sections Per Weapon
1) Modeling
2) Materials & Texturing
3) Scripting (.cs files)
4) Supporting Files (.sbc)
5) Particles
6) Audio
7) Custom Animation

Sections 1 - 4 are required.
Section 7 is completely optional.

### Theme
Harder Sci-Fi, doesn't focus on any specific type of weapon.

### Naming Scheme
SubtypeIds and display names are built from the same parts but don't have to match.

SubtypeId: `MW_<Family>_<Size><Style>_G<Generation>_E<Edition>`, plus `_SG` for small grid\
Display name: `<Family> <Size> <Style> (Gen #, E#)`, with `SG, ` in front of the generation for small grid

Examples:
- `MW_Anvil_SCan_G2_E1` - Anvil Small Cannon (Gen 2, E1)
- `MW_Rattler_SRep_G2_E1_SG` - Rattler Small Repeater (SG, Gen 2, E1)

Family - One word per weapon line; each family has exactly one Type and one Style (see Families). A new Type/Style combination gets a new family.\
Size - One letter: T/S/M/L/X/C/W (see Size Guidelines)\
Style - Three-letter code (see Style Codes)\
Generation - `G1` = original crude models, `G2` = detailed remodels and newer weapons\
Edition - `E1`, `E2`, ... - Counts up for each weapon with the same Family, Size, Style and Generation\
Related parts follow the block's SubtypeId, e.g. `MW_Anvil_SCan_G2_E1_Ammo`

Renamed 2026-12-15 from the old `<Family> <Size><Variant>` form (e.g. `Anvil S2` / `MW_Anvil_S2`). Blocks placed under the old IDs don't carry over to the new ones.

### Style Codes
Can - Cannon\
Art - Artillery\
Rep - Repeater/Autocannon\
Rgn - Railgun\
Msl - Missile\
Bmb - Bomb/Mortar\
Lsr - Laser\
Emp - Ion/EMP

### Families
| Family | Type | Style | Notes |
|---|---|---|---|
| Anvil | Kinetic | Can | Cannon turret |
| Hammer | Kinetic | Art | Heavy cannon / artillery |
| Rattler | Kinetic | Rep | Repeater/autocannon |
| Scrapper | Kinetic | Rep | Anti-fighter repeater turret |
| Hornet | Kinetic | Msl | Missile |
| Thumper | Kinetic | Bmb | Unguided bomb launcher / mortar |
| Ember | Energy | Can | Energy cannon |
| Lumen | Energy | Lsr | Laser |
| Lance | Hybrid | Rgn | Railgun |
| Vorpal | EWAR | Emp | Ion / EMP |

### Size Guidelines (LG)
T - Tiny (up to 1x1x2)\
S - Small (Up to 3x3x3)\
M - Medium (Up to 5x5x5)\
L - Large (Up to 7x7x7)\
X - X-Large (Up to 9x9x9)\
C - Capital (Anything larger)\
W - Super Weapon (Special)

### Tallies (Existing Weapons Only)
LG: 14\
SG: 2

Kinetic: 12\
Energy: 3\
Hybrid: 1\
EWAR: 0

Cannon: 8\
Laser: 2\
Repeater/Autocannon: 2\
Railgun: 1\
Gatling/PDC: 0\
Missile: 2\
Bomb/Mortar: 1

Tiny: 7\
Small: 5\
Medium: 3\
Large: 1\
X-Large: 0\
Capital: 0\
Super Weapon: 0

### Full Weapon List
Grouped by generation, then family, then size (smallest to largest). Format: SubtypeId - display name - former names.

#### Gen 1 (original crude models)
- Anvil
  - `MW_Anvil_TCan_G1_E1` - Anvil Tiny Cannon (Gen 1, E1) - Anvil T1, TKC_07_Mk1
  - `MW_Anvil_SCan_G1_E1` - Anvil Small Cannon (Gen 1, E1) - Anvil S1, SKC_02_Mk1
- Hammer
  - `MW_Hammer_TArt_G1_E1` - Hammer Tiny Artillery (Gen 1, E1) - Hammer T1, TKC_09_Mk1
- Ember
  - `MW_Ember_TCan_G1_E1` - Ember Tiny Cannon (Gen 1, E1) - Ember T1, TEC_01_Mk1
- Lumen
  - `MW_Lumen_TLsr_G1_E1` - Lumen Tiny Laser (Gen 1, E1) - Lumen T1, TEL_03_Mk1
  - `MW_Lumen_MLsr_G1_E1` - Lumen Medium Laser (Gen 1, E1) - Lumen M1, MEL_04_Mk1
- Hornet
  - `MW_Hornet_TMsl_G1_E1` - Hornet Tiny Missile (Gen 1, E1) - Hornet T1, TKM_06_Mk1

#### Gen 2 (detailed models)
- Anvil
  - `MW_Anvil_TCan_G2_E1` - Anvil Tiny Cannon (Gen 2, E1) - Anvil T2, TKC_10_Mk1
  - `MW_Anvil_SCan_G2_E1` - Anvil Small Cannon (Gen 2, E1) - Anvil S2, SKC_02_Mk2
- Hammer
  - `MW_Hammer_MArt_G2_E1` - Hammer Medium Artillery (Gen 2, E1) - Hammer M1
  - `MW_Hammer_LArt_G2_E1` - Hammer Large Artillery (Gen 2, E1) - Hammer L1
- Hornet
  - `MW_Hornet_TMsl_G2_E1` - Hornet Tiny Missile (Gen 2, E1) - Hornet T2
- Rattler
  - `MW_Rattler_SRep_G2_E1_SG` - Rattler Small Repeater (SG, Gen 2, E1) - Rattler S1 (SG), SKR_08_Mk1_S
- Lance
  - `MW_Lance_SRgn_G2_E1` - Lance Small Railgun (Gen 2, E1) - Lance S1, SHR_11_Mk1
- Thumper
  - `MW_Thumper_MBmb_G2_E1_SG` - Thumper Medium Bomb (SG, Gen 2, E1) - Thumper M1 (SG)
- Scrapper
  - `MW_Scrapper_SRep_G2_E1` - Scrapper Small Repeater (Gen 2, E1) - Scrapper S1

#### Not Yet Modeled
- Vorpal
  - `MW_Vorpal_CEmp_G?_E1` - Vorpal Capital EMP (Gen ?, E1) - Vorpal C1, CEE_05_Mk1


### Weapons & Descriptions
Format: display name - SubtypeId - Size Type Style - Mount - description

#### Gen 1
- `Anvil Tiny Cannon (Gen 1, E1)` - `MW_Anvil_TCan_G1_E1` - Tiny Kinetic Cannon - Turret - Ember Tiny Cannon (Gen 1), but a physical projectile instead of energy.
- `Anvil Small Cannon (Gen 1, E1)` - `MW_Anvil_SCan_G1_E1` - Small Kinetic Cannon - Turret - A double-barreled turret, resembling a cruder version of old naval warship turrets.
- `Hammer Tiny Artillery (Gen 1, E1)` - `MW_Hammer_TArt_G1_E1` - Tiny Kinetic Artillery - Fixed - Broadside-style fixed cannon, very heavy cannon but unable to rotate or elevate. Low speed, very high damage, very long reload.
- `Ember Tiny Cannon (Gen 1, E1)` - `MW_Ember_TCan_G1_E1` - Tiny Energy Cannon - Turret - A basic energy cannon that doesn't do much on its own, but can be lined up for devastating broadsides.
- `Lumen Tiny Laser (Gen 1, E1)` - `MW_Lumen_TLsr_G1_E1` - Tiny Energy Laser - Turret - A Laser turret with long firing length, but relatively low damage.
- `Lumen Medium Laser (Gen 1, E1)` - `MW_Lumen_MLsr_G1_E1` - Medium Energy Laser - Turret - Triple-barreled laser turret with long range but relatively low damage.
- `Hornet Tiny Missile (Gen 1, E1)` - `MW_Hornet_TMsl_G1_E1` - Tiny Kinetic Missile - Fixed - 8 Micro Missile burst designed for targeting SG. Individual low damage. Reduced damage to LG.

#### Gen 2
- `Anvil Tiny Cannon (Gen 2, E1)` - `MW_Anvil_TCan_G2_E1` - Tiny Kinetic Cannon - Turret - Light artillery turret.
- `Anvil Small Cannon (Gen 2, E1)` - `MW_Anvil_SCan_G2_E1` - Small Kinetic Cannon - Turret - Upgraded Anvil Small Cannon (Gen 1).
- `Hammer Medium Artillery (Gen 2, E1)` - `MW_Hammer_MArt_G2_E1` - Medium Kinetic Artillery - Turret - Medium artillery turret; a 5x5 Hammer with one long barrel on each elevating arm.
- `Hammer Large Artillery (Gen 2, E1)` - `MW_Hammer_LArt_G2_E1` - Large Kinetic Artillery - Turret - Heavy quad-barrel artillery turret (7x7x4). Two elevating arms with two stacked long barrels each, elevation -10 to +65.
- `Hornet Tiny Missile (Gen 2, E1)` - `MW_Hornet_TMsl_G2_E1` - Tiny Kinetic Missile - Fixed - 6-tube version of the Hornet Tiny Missile (Gen 1) micro missile launcher.
- `Rattler Small Repeater (SG, Gen 2, E1)` - `MW_Rattler_SRep_G2_E1_SG` - Small Kinetic Repeater (SG) - Fixed - Similar to vanilla autocannon, but fires a 5-shot burst with a short reload.
- `Lance Small Railgun (Gen 2, E1)` - `MW_Lance_SRgn_G2_E1` - Small Hybrid Railgun - Turret - Charged railgun turret firing a heavy sabot round.
- `Thumper Medium Bomb (SG, Gen 2, E1)` - `MW_Thumper_MBmb_G2_E1_SG` - Medium Kinetic Bomb (SG) - Fixed - Forward-facing mortar-style chute that lobs unguided "dumb" bombs. Large conveyor port on the back.
- `Scrapper Small Repeater (Gen 2, E1)` - `MW_Scrapper_SRep_G2_E1` - Small Kinetic Repeater - Turret - Dual-barrel rapid-fire Anti-Fighter turret with high tracking for its size.

#### Not Yet Modeled
- `Vorpal Capital EMP (Gen ?, E1)` - `MW_Vorpal_CEmp_G?_E1` - Capital EWAR Ion/EMP - Fixed - Single-Shot Ion Cannon capable of temporarily disabling small ships or sections of larger ships.
