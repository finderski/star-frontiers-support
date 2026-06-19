# Expanded Rules — Mechanics Catalog

A bridge between the Basic-first plan and the Expanded layer. Every Expanded mechanic is tagged so you know whether to act on it now (Phase 1 schema) or defer.

## Classification key

- **(a) Schema-affecting NOW** — fold into Phase 1 schemas so we don't have to migrate later. Even if the mechanic is gated off in Basic, the field shape needs to exist.
- **(b) Config / data-only** — handled by adding rows to compendium content or `CONFIG.SF` tables. No schema impact.
- **(c) Phase 6+ deferred** — purely Expanded; build only when Expanded is enabled.

---

## 1. Character generation changes

| Mechanic | Tag | Notes |
|---|---|---|
| Players can move points between abilities **within a pair** at character creation | (a) | Add `system.abilities.<key>.swapPool` or compute via `base + offset` with offset signed. The schema already supports `base` vs `value`; just add `swap: Number` per pair to record the transfer for the wizard. |
| Starting cash 250 Cr buys the Standard Equipment Pack in Expanded | (b) | Char-gen wizard branch on `rulesEdition`. |
| Starting PSA + 2 skills at level 1 (one in PSA, one anywhere) | (a) | Skill schema must support PSA membership and level 1 default. |
| XP-based advancement | (a) | `actor.system.experience: { earned, spent, total }` instead of single Number. |

## 2. Race special abilities (the big one)

These were free text in Basic; in Expanded they are real mechanics. Promote `race.racialAbilities[]` to a structured collection now.

### Dralasite

| Ability | Tag | Schema impact |
|---|---|---|
| **Elasticity** — limbs = `ceil(DEX / 10)`; one limb at a time, 5 minutes to grow/absorb; declare arm vs leg; max 2 weapons fired regardless of arms | (a) | Add `derivedLimbs: Number` to character data; add per-actor `limbs: Array<{ kind: "arm"|"leg", length, dominant: Bool }>` populated by sheet. |
| **Lie Detection** — 5% (improvable with XP) chance to detect a lie face-to-face | (a) | New "trained ability" pattern on the Race item: a tracked numeric ability with its own roll and XP cost. **This pattern is reused by Vrusk Comprehension and Yazirian Battle Rage.** |

### Human

| Ability | Tag | Schema impact |
|---|---|---|
| +5 to **one** ability score (player's choice) | (a) | Race item supports a `bonusPicks: Array<{ amount: Number, slots: Number }>` so Human can specify "+5 to one". Char-gen wizard handles the choice. |

### Vrusk

| Ability | Tag | Schema impact |
|---|---|---|
| **Ambidexterity** — no off-hand penalty | (a) | Add `system.handedness.kind: "left"|"right"|"ambi"`; combat code reads it. |
| **Comprehension** — starts at 15%, used as a Logic-style check; XP-improvable | (a) | Same "trained ability" pattern as Lie Detection. |

### Yazirian

| Ability | Tag | Schema impact |
|---|---|---|
| **Battle Rage** — starts at 5% chance to trigger; +20 to hit in melee while raging; lasts until 5 min rest | (a) | Trained ability + Active Effect (`yazirian-battle-rage`) granting `+20` to melee to-hit; expires after 5 minutes of game time without combat. |
| **Gliding** — distance vs gravity table | (b) | Pure data table on the Race item: `glide.maxDistanceByGravity: { ".6": 150, ".7": 100, ... }`. |
| **Light sensitivity** — −15 DEX/RS in bright light without goggles | (a) | Active Effect `yazirian-light-sensitivity` toggled by GM/scene flag. Goggles are a `gear` item with tag `lightProtection`. |

### Sathar (NPC-only)

| Ability | Tag | Schema impact |
|---|---|---|
| LDR must be ≥ PER + 20; ability mods STR/STA 0, DEX/RS −5, INT/LOG −5, PER/LDR +10 | (a) | Already covered by `race.modifiers`; add a validation hook for the LDR vs PER constraint. |
| **Hypnotism** (classified) | (b) | NPC ability flag, no schema change. |

### "Trained ability" pattern (NEW item subtype)

Promote racial abilities like Lie Detection / Comprehension / Battle Rage to a first-class concept. They are not skills (no PSA), but they have:

- a percentage success rate,
- XP cost to improve,
- a roll that can be made,
- optional "always-on" effect when triggered.

```text
Item subtype: trainedAbility
system: {
  description:   HTML
  raceKey:       String          // e.g. "yazirian"
  baseChance:    Number          // 5 for Battle Rage, 15 for Comprehension
  currentChance: Number
  xpPerPoint:    Number          // cost to raise by +1
  rollType:      String          // "passive" (referee rolls) | "active" (player rolls)
  triggersEffectId: String       // e.g. "yazirian-battle-rage"
  cap:           Number          // 100 by default
}
```

This subtype is **(a) — add now**. It is empty in Basic and fills in for Expanded.

## 3. Skills (the second big one)

13 skills, three PSAs.

```text
Military PSA:        Beam Weapons, Demolitions, Gyrojet Weapons, Martial Arts,
                     Melee Weapons, Projectile Weapons, Thrown Weapons.
Technological PSA:   Computer, Robotics, Technician.
Biosocial PSA:       Environmental, Medical, Psycho-Social.
```

Levels 1–6. PSA cost table (PSA / non-PSA in parentheses):

| Level | Military | Technological | Biosocial |
|---|---|---|---|
| 1 | 3 (6) | 4 (8) | 5 (10) |
| 2 | 6 (12) | 8 (16) | 10 (20) |
| 3 | 9 (18) | 12 (24) | 15 (30) |
| 4 | 12 (24) | 16 (32) | 20 (40) |
| 5 | 15 (30) | 20 (40) | 25 (50) |
| 6 | 18 (36) | 24 (48) | 30 (60) |

Each skill has subskills with success-rate formulas like `40% + skill level - target level`. **Tag (a)** for the skill schema; **tag (b)** for the formulas (live in compendium content + a small formula resolver).

### Patch to `skill` schema (Phase 1)

Add now:

```text
system: {
  ...existing fields...
  psa:           String          // "military" | "technological" | "biosocial"
  isPsaForOwner: Bool            // computed in prepareDerivedData from owner's PSA
  subskills: Array<{
    key: String                  // "setCharge" | "operateComputer" | "firstAid" | ...
    label: String
    successFormula: String       // "30 + 10*level"  -- read by a formula resolver
    modifiers: HTML              // free-text caveats
  }>
  xpCost: { perLevel: Array<Number> }   // populated from rules table
  weaponSkillType: String        // "beam" | "gyrojet" | "projectile" | "thrown" | "melee" | null
  isHeavyWeaponSkill: Bool       // for the -1 level penalty when firing heavy weapons untrained
}
```

In Basic, this all sits dormant. In Expanded, the to-hit pipeline reads `weaponSkillType` and adds `+10 × level`.

## 4. Combat additions

Many combat modifiers from Expanded want to be **(a)** schema or **(b)** config but don't reshape Basic.

| Mechanic | Tag | Notes |
|---|---|---|
| Movement modifier table (stationary +10, walking 0, running −10, dodging −20) | (b) | `CONFIG.SF.movementMods`. The to-hit dialog already takes `movingMod`. |
| Animal-speed modifiers (medium −10, fast −20, very fast −30) | (b) | `CONFIG.SF.animalSpeedMods`. |
| Vehicle attacker modifiers (slow −10 / fast −20) | (b) | Add to vehicle item. |
| Careful Aim (+15) | (b) | Boolean toggle in the to-hit dialog. |
| Bursts (+20 to hit, 5d10/+1d10 split among up to 5 targets) | (a) | Weapon item needs `mechanics.burst: { available: Bool, dice: String, perAdditional: String, maxTargets: Number }`. |
| Hard cover (−20) vs soft cover (−10) | (a) | Already had a single `coverMod`; widen `cover` to an enum `none | soft | hard`. |
| Target size (tiny/small/medium/large/giant: −10/−5/0/+5/+10) | (a) | Add `system.size: String` to creature actor type (Basic creature schema already has `size`; expose values). |
| Prone target (−5) | (b) | Token flag only. |
| Wounded attacker (−10 if STA ≤ half) | (a) | Already derivable; expose `isWounded` in derived data. |
| Wrong hand (−10), unless Vrusk | (a) | `handedness` already added above. |
| Two weapons (−10 each) | (b) | Sheet toggle. |
| Telescopic sights (range band shifts down by 1) | (a) | Weapon item: `accessories: Array<{ key, effect }>` to support scopes, bipods, etc. |
| Rate of fire per weapon | (a) | Add `mechanics.rateOfFire: Number` to weapon. |
| Auto-miss on 96–00 (Expanded adds this; Basic doesn't have explicit auto-miss but uses the same threshold for "always misses on a 96–00 weapon-skill check") | (b) | Add to `CONFIG.SF.autoMissThreshold`. |
| Anesthetic cancels wounded penalty for 5h | (a) | Active Effect `anesthetic-window`. |
| Falling damage (`1d5 + 1 per meter`); 15+ STA = sprained leg, 25+ = broken bone, 30+ = chance to KO | (b) | Macro/utility, not schema. |
| Swimming / holding breath | (b) | Macro/utility. |
| Gravity scaling (carry, leap, fall damage by .1 g) | (b) | World setting + utility. |

## 5. Weapons (Expanded set)

The Expanded list is far longer. **All of these are (b) compendium content** since the existing `weapon` schema with the patches in §4 covers them.

### Beam weapons (need Beam Weapons skill)
Electrostunner, Laser Pistol, Laser Rifle, Heavy Laser, Sonic Stunner, Sonic Disruptor, Sonic Devastator.

### Projectile weapons
Automatic Pistol, Automatic Rifle, Needler Pistol, Needler Rifle, Machine Gun, Recoilless Rifle, Bow, Musket.

### Gyrojet weapons
Gyrojet Pistol, Gyrojet Rifle, Grenade Rifle, Grenade Mortar, Rocket Launcher.

### Thrown
All grenades (frag, doze, tangler, smoke, incendiary, etc.), thrown axes, knives, spears.

### Melee (need Melee Weapons skill)
Axe, Bottle/Mug, Brass Knuckles, Chain/Whip, Chair, Club, Electric Sword, Knife, Nightstick, Pistol Butt, Polearm, Rifle Butt, Shock Gloves, Sonic Knife, Sonic Sword, Spear, Spray Hypo, Stunstick, Sword, Vibroknife.

### Schema patch (Phase 1)

Tag **(a)** — promote weapon's `weaponType` enum:

```text
weaponType: "pistol" | "rifle" | "grenade" | "melee" | "heavy" | "thrown"
weaponSkillKey: "beam" | "gyrojet" | "projectile" | "thrown" | "melee" | "" 
mechanics: {
  ...existing tags...
  isHeavy:        Bool           // applies the -1 level penalty when not trained
  variableDamage: { min: String, max: String, perSEU: String }   // laser/sonic settings
  rateOfFire:     Number
  burst:          SchemaField as above
  defenseTypes:   SetField<String>  // damage types this weapon deals: "laser" | "sonic" | "inertia" | "gauss" | "needler" | ...
}
```

`defenseTypes` is the key bridge to the new defenses.

## 6. Defenses, screens and armor (NEW)

This is one of the most schema-significant Expanded additions and absolutely warrants a Phase 1 widening.

| Defense | Counters | Power | Notes |
|---|---|---|---|
| **Skeinsuit** | inertia (half) | passive | Worn armor; halves inertia damage including crash damage. |
| **Albedo Suit** | laser (full up to capacity) | absorbs first 100 pts | Worn full body. |
| **Albedo Screen** | laser | 1 SEU per 5 pts | Belt screen. |
| **Inertia Screen** | inertia | belt | Halves inertia; needles can't penetrate. |
| **Gauss Screen** | gauss/A-S (electric, sonic stunsticks etc.) | belt | |
| **Sonic Screen** | sonic | belt | |
| **Chameleon Screen** | (visual concealment) | worn cape | Different form factor — cape, not belt. |
| **Toxy-Rad Gauge** + suits | radiation/poison gas detection / protection | gear | |

### NEW Item subtype: `screen` (separate from `armor`)

The two are mechanically distinct: armor is passive and worn; screens are powered (consume SEU) and are mutually exclusive (one at a time).

```text
Item subtype: screen
system: {
  description:   HTML
  screenType:    String     // "albedo" | "inertia" | "gauss" | "sonic" | "chameleon"
  defends:       SetField<String>   // damage types
  reduction:     String     // "half" | "full" | "absorbsN"
  capacity:      Number     // points absorbed before draining 1 SEU, or total absorbable (albedo)
  seuPerHit:     Number
  power: {
    source:      String     // "clip" | "beltpack" | "powerpack"
    capacityRef: String     // Item id of attached power source
    seuRemaining: Number
  }
  donTime:       Number     // turns to put on/take off (default 5)
  cost:          Number
}
```

### Patch existing `armor` subtype

Already (a)-tagged in Basic. Now we know the actual Expanded armors:

```text
armor.armorType:    String   // "skeinsuit" | "lightInertia" | ...
armor.reductions: Array<{ damageType: String, mode: "half"|"full"|"flat", amount: Number|null }>
armor.cost:         Number
```

## 7. Power and SEU economy (NEW)

Expanded introduces **SEU (Standard Energy Unit)** as the universal energy currency.

| Source | Capacity | Notes |
|---|---|---|
| Power Clip | 20 SEU | One-shot rechargeable. |
| Power Beltpack | 50 SEU | Cabled to weapon/screen. |
| Power Backpack | 100 SEU | Heavy version. |
| Parabattery Type 1 | (vehicle) 600 Cr | Cycles. |
| Parabattery Type 2 | 1,200 Cr | Cars. |
| Parabattery Type 3 | 2,300 Cr | Trucks. |
| Parabattery Type 4 | 4,500 Cr | Aircars. |

Lasers spend SEU per damage die: **`1d10 per SEU`** for laser pistol/rifle (variable setting). Heavy laser variable per SEU as well.

### Schema impact (Tag (a))

Promote ammo to a more general "power source" schema:

```text
Item subtype: powerSource    // replaces or supplements ammo for SEU items
system: {
  sourceType:   String       // "powerclip" | "beltpack" | "powerpack" | "parabatteryT1..T4" | "ammoClip"
  capacity:     Number       // SEU or rounds
  remaining:    Number
  rechargeable: Bool
  cost:         Number
  weight:       Number
}
```

Old `ammo` subtype stays — it covers gyrojet rounds, needler clips, projectile rounds. Add `powerSource` for SEU-backed items. Weapon `ammo.uses` enum gains `"seu"`.

In `weapon`:

```text
ammo: {
  uses:           "clip" | "powerpack" | "seu" | "rounds" | "none"
  seuPerShot:     Number      // for laser/sonic
  variableSetting: { min: Number, max: Number, current: Number }   // SEU spent per shot, picks damage dice
}
```

## 8. Vehicles (Expanded set)

Expanded supplants the Basic Skimmer with a full vehicle catalog. **All (b) compendium content + (a) widening of the existing `vehicle` schema.**

| Vehicle | Top spd (m/turn) | Turn spd | Cargo | Notes |
|---|---|---|---|---|
| Ground Car | 175 | 80 | 2 m³ | |
| Ground Cycle | 200 | 100 | 1 m³ | |
| Ground Transport | 125 | 50 | 35 m³ | |
| Hover Car (Skimmer) | 250 | 70 | 1 m³ | Replaces Basic skimmer values. |
| Hover Cycle | 175 | 90 | .5 m³ | |
| Hover Transport | 250 | 40 | 35 m³ | |
| Explorer (ATV) | 150 | 100 | varies | Can pivot. |
| Glijet | n/a | n/a | n/a | Rocket+glider, 50 m climb/turn, 20-turn fuel. |
| Jetcopter | (varies) | n/a | varies | VerTOL. |
| Aircar | (varies) | n/a | varies | VerTOL. |

### Schema patch

```text
vehicle.system:
  movement: {
    accel:        Number       // m/turn^2
    decel:        Number
    topSpeed:     Number       // m/turn
    turnSpeed:    Number       // m/turn cap for normal turns
    backwardMax:  Number       // 50 m/turn
  }
  capabilities: {
    pivot:        Bool
    skidTurn:     Bool
    flying:       Bool         // for jetcopter/aircar/glijet
    waterCapable: Bool
  }
  parabatteryType: Number       // 1..4 (or null for non-electric)
  rangeKm:        Number
  damage: {
    type:         String        // "ground" | "flying"
    structuralPoints: Number
  }
```

A separate "vehicle damage table" (ground vs flying) lives in `CONFIG.SF.vehicleDamageTables` — **(b)**.

## 9. Computers (NEW)

Computers are a real subsystem in Expanded.

- Computers have **levels 1–6** and a function-point budget.
- Programs occupy function points; computer level = sum of program function points.
- 14 program types (Analysis, Bureaucracy, Commerce, Communication, Computer Security, Industry, Information Storage, Installation Security, Language, Law Enforcement, Life Support, Maintenance, Robot Management, Transportation).
- Structural points = weight in kg.
- Computer Skill subskills (8 of them) hit programs and computers with skill-level vs computer-level / program-level math.

### Schema impact

NEW Item subtypes (Tag (c) — Phase 6, but stub the type names now so `documentTypes` doesn't change):

```text
Item subtype: computer
system: {
  level:           Number
  functionPoints:  { used: Number, max: Number }
  installedPrograms: Array<String>   // Item ids
  weight:          Number
  structuralPoints: Number
  powerSource:     String            // "parabatteryT1..T4" | "generatorT1..T2"
}

Item subtype: program
system: {
  programType:     String     // "analysis" | "bureaucracy" | ...
  level:           Number
  functionPoints:  Number
  cost:            Number
  description:     HTML
}
```

Add `computer` and `program` to `documentTypes.Item` in `system.json` from day 1, with empty schemas in Basic.

## 10. Robots (NEW, Phase 6)

8 robot types, levels 1–6, mission/function/security model.

- **Robot Levels 1–6**, with rising autonomy.
- Each robot has a Mission and Functions (sub-orders).
- Subject to Robotics skill (identify, add equipment, repair, activate/deactivate, remove security lock, list functions, alter functions, alter mission).
- Malfunction Table on failed alter.

Tag (c). Add `robot` actor subtype now (empty), populate later.

## 11. NPC catalog (Tag b)

The Expanded book ships ready-made NPC stat lines for: Computer Operator, Demolitions Expert, Environmentalist, Martial Artist, Medic, Non-skilled, Psycho-Sociologist, Roboticist, Sharpshooter, Space Marine, Star Soldier, Technician, Weaponeer.

Each is a leveled template with daily wages and "skilled NPC availability" percentages — perfect for a `npcs/templates` compendium pack.

Also: **Racial Reaction Modifiers table** (Human/Dralasite/Vrusk/Yazirian/Sathar pairwise). This is `CONFIG.SF.racialReactions` and a small chat-card macro.

## 12. Creature catalog (Tag b)

Average creatures table by Type×Size — Tiny/Small/Medium/Large/Giant for Herbivore/Carnivore/Omnivore. The Basic `creature` schema already covers it. Just author content.

The "9-step creature designer" maps onto the existing creature schema; ship a **Journal handout** with the worksheet.

## 13. Starships and space combat (Tag c)

Expanded references space travel and NPCs reaching them, but full starship combat is in a separate volume. Treat as fully out-of-scope until Phase 7.

---

## Summary of schema patches required NOW (Phase 1 changes)

These are the changes that should be applied to `DATA-MODEL.md` immediately so we don't migrate later. See `DATA-MODEL.md` (already updated by this pass) for the resulting text.

1. **Character actor:** add `experience: { earned, spent, total }`, add `handedness.kind` enum incl. `"ambi"`, add derived `isWounded` and `derivedLimbs`, add `psa: String` for chargen.
2. **Race item:** add structured `racialAbilities[]` referencing `trainedAbility` items + `bonusPicks[]` + `gliding` block + `lightSensitivity` block.
3. **NEW Item subtype `trainedAbility`** for Lie Detection, Comprehension, Battle Rage.
4. **Skill item:** add `psa`, `subskills[]`, `xpCost.perLevel[]`, `weaponSkillKey`, `isHeavyWeaponSkill`.
5. **Weapon item:** add `weaponSkillKey`, `mechanics.isHeavy`, `mechanics.rateOfFire`, `mechanics.burst`, `mechanics.variableDamage`, `mechanics.defenseTypes`, `accessories[]`.
6. **NEW Item subtype `screen`** distinct from `armor`.
7. **NEW Item subtype `powerSource`** to formalize SEU.
8. **Weapon `ammo.uses`** gains `"seu"` and `"rounds"`; add `seuPerShot`, `variableSetting`.
9. **Armor item:** convert to typed `reductions[]`.
10. **Vehicle item:** add `movement{ accel/decel/topSpeed/turnSpeed/backwardMax }`, `capabilities{ pivot/skidTurn/flying/waterCapable }`, `parabatteryType`, `damage{ type/structuralPoints }`.
11. **NEW Item subtypes (empty in Basic):** `computer`, `program`, plus actor subtype `robot`. Declare them in `documentTypes` from day 1; build out later.
12. **Cover model:** widen from boolean to `"none" | "soft" | "hard"` enum.
13. **Active Effects vocabulary:** add `yazirian-battle-rage`, `yazirian-light-sensitivity`, `anesthetic-window`.

## Summary of (b) config items to add

- `CONFIG.SF.movementMods`, `animalSpeedMods`, `vehicleAttackerMods`, `targetSizeMods`, `coverMods`.
- `CONFIG.SF.autoMissThreshold = 95`.
- `CONFIG.SF.racialReactions` matrix.
- `CONFIG.SF.skillCosts.perPSA[level]` (the 6×3 table).
- `CONFIG.SF.vehicleDamageTables.{ ground, flying }`.

## Summary of (c) deferred work

- Computer skill subsystem (programs, security, interfacing).
- Robotics subsystem (functions, mission, malfunction table).
- Starship combat.
- Vehicle combat tables UX (data is in (b); the fancy "loss-of-control" dialog is c).
- Full skill subskill resolver UI (basic formula evaluation can ship in Phase 6 part 1).

---

## Compendium pack additions for Expanded (when activated)

Beyond the Basic packs, Expanded adds:

- `skills` — the 13 PSA skills with all subskills.
- `trained-abilities` — Dralasite Lie Detection, Vrusk Comprehension, Yazirian Battle Rage.
- `weapons-expanded` — full beam/projectile/gyrojet/thrown/melee catalog.
- `armor-and-screens` — skeinsuit, albedo suit/screen, inertia/gauss/sonic/chameleon screens.
- `power-sources` — clips, beltpacks, powerpacks, parabatteries.
- `toolkits` — techkit, robcomkit, medkit, envirokit (each as a `gear` kit item).
- `computers` and `programs`.
- `robots`.
- `vehicles-expanded` — the 9-vehicle catalog.
- `npcs-expanded` — the leveled NPC templates.
- `creatures-expanded` — worked examples per Type×Size cell.
