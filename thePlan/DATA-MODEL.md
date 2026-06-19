# Data Model

`TypeDataModel` schemas for every Actor and Item subtype, derived from the Alpha Dawn Basic Rules **with Expanded-rules hooks baked in** (see `EXPANDED-NOTES.md` for the rationale behind each Expanded field — every field marked `[X]` is dormant in Basic but live in Expanded).

> Field type shorthand below uses the `foundry.data.fields` namespace:
> `String → StringField`, `Number → NumberField`, `Bool → BooleanField`, `Object → SchemaField`, `Array<T> → ArrayField(T)`, `Set<T> → SetField`, `HTML → HTMLField`.
>
> Markers: `[B]` = Basic, `[X]` = Expanded-only field (present but unused in Basic), `[B+X]` = used in both (semantics may differ).

## Actor types at a glance

Five actor subtypes, each with its own sheet and schema. Pick the right type for what you're authoring — they are deliberately not interchangeable:

| Subtype | Use for | Sheet style | Has 8 abilities? | Has skills/XP? | Tracks ammo / kit? |
|---|---|---|---|---|---|
| `character` | Player characters of the four playable races | Full character sheet (existing shell) | yes | yes | yes |
| `npc` | **Intelligent** NPCs of the playable races (humans, Dralasites, Vrusk, Yazirians, Sathar agents): shopkeepers, raiders, Star Law officers, etc. | Slimmed character sheet (reuses Character partials) | yes | optional | optional |
| `creature` | **Non-intelligent** alien fauna and the "Designing Your Own Creature" stat block: hydra, sandshark, funnel worm, etc. | Compact one-page stat block | **no** — only DEX & STA | **no** | **no** |
| `robot` | Programmed machines under the Robotics rules | Mission/Functions editor with attached programs | partial (DEX, STA, level) | follows program list | n/a |
| `vehicle` | Tokenized skimmers, ground cars, jetcopters, etc. — anything that drives onto the map and can take damage | Compact dashboard: speed, controls, structural points, occupants | **no** | **no** | n/a |

**Rule of thumb for content authors:** if it has a Personality score and a wallet, it's an `npc`. If it bites things and lays eggs, it's a `creature`. If it has a serial number, it's a `robot`. If it has a steering wheel and a parking brake, it's a `vehicle` actor (or a `vehicle` *Item* if it's parked in someone's inventory — see below).

The `creature`, `robot`, and `vehicle` schemas are intentionally minimal so sheets stay readable — most stat-block fields collapse to a single page. `npc` deliberately reuses the `character` schema so an interesting NPC can be promoted to a recurring contact without re-keying.

### Item `vehicle` vs Actor `vehicle`

Vehicles exist in two forms in the system, and the distinction matters:

- **Item `vehicle`** lives in someone's inventory or in a compendium pack. It's a *catalog entry* — a parked skimmer, a rental listing, a vehicle the GM hasn't placed on the map yet. No token, no live damage tracking, no occupants.
- **Actor `vehicle`** is a *token-on-the-map* instance. It has structural-point tracking, current speed, a list of occupant tokens, and Active Effects for engine/steering damage. When a player drags a vehicle item to the canvas, the system creates a vehicle actor seeded from the item's stats.

Phase 0–3 only need the Item form. Phase 4+ ships the Actor form for combat use.



---

## Actor: `character`

The PC actor type.

```text
system: {
  race:                  String        // [B+X] item id reference
  handedness: {                                          // [B+X]
    kind:                String        // "left" | "right" | "ambi"  (Vrusk default ambi)
  }
  sex:                   String        // [B+X] free text
  pay:                   { perDay: Number, perHour: Number }   // [B+X]

  psa:                   String        // [X] "military" | "technological" | "biosocial" | ""

  abilities: {
    str: { base: Number(1..100), value: Number(1..100), swap: Number, label: "Strength" }
    sta: { base: Number, value: Number, swap: Number, label: "Stamina" }
    dex: { base: Number, value: Number, swap: Number, label: "Dexterity" }
    rs:  { base: Number, value: Number, swap: Number, label: "Reaction Speed" }
    int: { base: Number, value: Number, swap: Number, label: "Intuition" }
    log: { base: Number, value: Number, swap: Number, label: "Logic" }
    per: { base: Number, value: Number, swap: Number, label: "Personality" }
    ldr: { base: Number, value: Number, swap: Number, label: "Leadership" }
  }
  // swap field is [X]: signed offset within an ability pair (Expanded chargen lets players
  // move points between e.g. STR and STA). Validation: |swap| <= base of the partner; pair sum
  // must remain == 2 * pair-base.

  stamina:               { value: Number, max: Number, temp: Number }   // [B+X]
  unconscious:           Bool                                            // [B+X] derived: stamina.value <= 0
  stabilized:            Bool                                            // [B+X] Staydose flag

  // Derived in prepareDerivedData()
  derived: {
    initiativeMod:       Number        // [B+X] ceil(rs.value / 10) − 3 if weapon holstered/slung [X]
    walking:             Number        // [B+X] from race
    running:             Number        // [B+X] from race
    isWounded:           Bool          // [X] true if stamina.value <= stamina.max / 2
    derivedLimbs:        Number        // [X] Dralasite only: ceil(dex.value / 10)
    paired:              { strSta, dexRs, intLog, perLdr }  // pair max convenience
  }

  // [X] Dralasite-only — players manage which limbs are arms vs legs
  limbs: Array<{
    kind:                String        // "arm" | "leg"
    length:              Number        // cm
    dominant:            Bool
  }>

  defenses: {
    suit:                String        // [B] free text; [X] Item id of armor item
    screen:              String        // [B] free text; [X] Item id of screen item
    energy:              { value: Number, max: Number }   // [X] SEU pool on attached pack
  }

  credits:               Number        // [B+X]
  ledger:                Array<{ ts: Number, delta: Number, reason: String }>   // [B+X]

  experience: {                                              // [X] (Basic ignores)
    earned:              Number
    spent:               Number
    total:               Number        // earned + spent
  }

  personalFile:          { racialAbilities: HTML, notes: HTML, injuries: HTML }   // [B+X]

  combatProfile: {                                           // [X] additive bonuses from skills/effects
    meleeBonus:          Number
    rangedBonus:         Number
    special:             HTML
  }

  rulesEdition:          String        // "basic" | "expanded"  (mirrors world setting) | "knightHawks"
}
```

### Validation policy (applies to all actor and item schemas)

The system distinguishes two strictness levels:

- **Hard validation** (DataModel rejects the update): only for things that would corrupt state — e.g., negative ability scores, a Stamina max of 0, malformed Active Effect references.
- **Soft validation / advisory warnings**: rules-book constraints that the GM may legitimately want to override for an unusual NPC, hybrid race, custom ruling, etc. These run during `prepareDerivedData` and surface via `actor.system.warnings: Array<{ key, message }>` plus a `Hooks.callAll("starFrontiers.validationWarning", actor, warning)` so sheets can show a non-blocking banner.

Every advisory warning can be silenced per-actor with a flag: `actor.flags.starFrontiers.silencedWarnings: Set<String>`. The character sheet shows a small "GM override" toggle next to each warning.

### Validation

**Hard:**
- All ability `base` and `value` fields: integer 1..100, default 30.
- `stamina.value` is clamped to `[Math.min(0, value), max + temp]`.
- `race` references must resolve to a Race item or be empty; if missing, sheet falls back to defaults.

**Advisory (warnings, GM-overridable):**
- Sathar NPCs: `LDR ≥ PER + 20`. Surfaced as `warnings.push({ key: "sathar-ldr-per", message: "Sathar Leadership should be at least 20 higher than Personality." })`. The GM can silence per-actor.
- Dralasite: `derivedLimbs > 5` is unusual; warn if the character's declared limbs exceed `derivedLimbs`.
- Yazirian gliding: warn if a glide attempt is logged on a planet with gravity outside the 0.6–1.0 g range.
- Pair sum integrity (Expanded chargen): `abilities.<a>.value + abilities.<b>.value` should equal `2 × pair-base` after `swap`. Warn if it drifts (covers manual edits + Active Effect interactions).

### Prepared (derived) values

```js
prepareDerivedData() {
  const s = this;
  s.derived.initiativeMod = Math.ceil((s.abilities.rs.value || 0) / 10);

  const race = this.parent.items.find(i => i.type === "race");
  s.derived.walking = race?.system.movement.walking ?? 2;
  s.derived.running = race?.system.movement.running ?? 6;

  s.unconscious = (s.stamina.value <= 0);
}
```

---

## Actor: `npc`

For intelligent humanoids — Sathar agents, the Adventure 1 raiders, Star Law officers, shopkeepers, NPC technicians, Pan-Galactic contacts. Reuses the `character` schema so promoting an NPC to a player ally is one type-change away. Slimmed where bookkeeping that matters for a player would clutter the GM view.

```text
system: {
  // Same as character with the following changes:
  pay:          OMITTED     // GM doesn't pay NPCs
  ledger:       OMITTED     // No personal credits ledger
  personalFile: { notes: HTML }      // racialAbilities/injuries dropped; combine into notes

  disposition:  String      // "hostile" | "neutral" | "friendly"
  role:         String      // "merchant" | "raider" | "agent" | "guard" | "official" | "expert" | ...
  loadout:      HTML        // GM's quick-reference for what they're carrying
  cr:           Number      // optional challenge tier (informational; Basic doesn't use it)
  template:     String      // optional reference to an Expanded "typical NPC" template
                            //  ("computerOperator", "spaceMarine", "starSoldier", etc.)
  templateLevel: Number     // 1..6 — for Expanded NPC level banding & wages
}
```

NPCs intentionally **keep the eight abilities, race reference, racial abilities, skills, weapons, equipment, defenses, and combat profile** of a character. The only difference is omitted player-bookkeeping fields and added GM metadata.

### Active Effects

NPCs use the same Active Effects vocabulary as Characters — Battle Rage on a Yazirian raider, Stim windows on a wounded agent, etc. If you can do it to a PC, you can do it to an NPC.

### Sathar specifics

Sathar are NPC-only by rules. The advisory warning `sathar-ldr-per` (LDR ≥ PER + 20) fires for any NPC whose `race` resolves to the Sathar Race item. The GM can silence it per-actor via the sheet's "GM override" toggle for unusual specimens.

---

## Actor: `creature`

For **non-intelligent** alien fauna. Models the rules-book "Designing Your Own Creature" 9-step worksheet verbatim so the hydra, the desert wildlife, and Expanded creature designs all share one schema. Deliberately minimal — no eight abilities, no skills, no inventory.

> **Why a separate type?** A character sheet built around STR/DEX/INT pairs, racial abilities, and skill tables would be ~80% empty for a creature. A bespoke type keeps the creature sheet to one screen and prevents content authors from accidentally giving a Funnel Worm a Personality score.

```text
system: {
  // Identification (Expanded creature-design steps 1, 2, 9)
  description:           HTML           // [B+X] short fluff: appearance, habits, lair
  ecology:               String         // [X] "herbivore" | "carnivore" | "omnivore" | "other"
  size:                  String         // [B+X] "tiny" | "small" | "medium" | "large" | "giant"
  nativeWorld:           String         // [X] free text
  groupSize: {                          // [X] Expanded step 3
    min: Number, max: Number, typical: Number
  }

  // Movement (Expanded step 4)
  movementCategory:      String         // [X] "verySlow" | "slow" | "medium" | "fast" | "veryFast"
  movement:              Number         // [B+X] squares per turn (Basic) / m per turn (Expanded)
                                        // Sheet displays meters using grid distance setting.
  movementMode:          String         // [X] "walk" | "swim" | "fly" | "burrow" | "swing" | "stationary"

  // Vital stats (Expanded step 5) — purposely minimal
  initiativeMod:         Number         // [B+X] explicit, not derived
  abilities: {
    dex:                 { value: Number }              // doubles as RS for the IM/DEX block
    sta:                 { value: Number, max: Number }
  }
  attackScore:           Number         // [X] base "to hit" used by the Attack column on stat blocks
                                        //  (replaces 1/2 DEX for non-intelligent creatures)

  // Attacks (Expanded step 6)
  attacks: Array<{
    label:               String          // "Bite", "Acid Spray", "Sonic Beam"
    type:                String          // "natural" | "darts" | "acidSpray" | "sonicBeam"
                                         //  | "gasCloud" | "constriction" | "poison" | "custom"
    damage:              String          // dice formula
    damageType:          String          // [X] "inertia" | "laser" | "sonic" | "acid" | "poison" | "other"
    rangeBands: {                        // empty/null bands = melee-only
      pb:      { min: Number|null, max: Number|null }
      short:   { min: Number|null, max: Number|null }
      medium:  { min: Number|null, max: Number|null }
      long:    { min: Number|null, max: Number|null }
      extreme: { min: Number|null, max: Number|null }
    }
    sideEffect:          String          // [X] effect id to apply on hit ("poisoned", "stunned", "constricted", ...)
    notes:               HTML
  }>
  numAttacksPerTurn:     Number         // [X] some creatures attack with multiple appendages

  // Defense (Expanded step 7)
  defense: {
    immunities:          SetField<String>     // "needler" | "gyrojet" | "laser" | "sonic" | ...
    halves:              SetField<String>     // damage types reduced 50%
    regenerate:          Number               // flat reduction per hit
    armorPoints:         Number               // [X] generic damage reduction (e.g. carapace)
    sizeToHitMod:        Number               // [X] convenience: -10 tiny, -5 small, 0 medium, +5 large, +10 giant
    notes:               HTML
  }

  // Special abilities (Basic uses the hydra picker; Expanded step 8 is freeform)
  specialAbilities: Array<{
    key:                 String          // hydra picker keys + "custom"
    label:               String
    detail:              HTML
  }>

  // Goal (Basic creature designer; carries through Expanded for adventure framing)
  goal: {
    key:                 String          // "layEggs" | "findSomeone" | "buildNest"
                                         //  | "destroyTown" | "destroySkimmers" | "custom"
    progress:            Number
    target:              Number
    notes:               HTML
  }

  // PC-count scaling (Hydra-style)
  scaling: {
    staminaPerPC:        Number          // 30 in the rules-sample hydra
    attacksPerPC:        Number          // 1 in the sample
  }

  // GM-only notes
  gmNotes:               HTML
  reactionDisposition:   String          // [X] "timid" | "curious" | "aggressive" | "territorial"
}
```

### Validation (creature)

**Hard:**
- `size` must be one of the five enum values.
- `attacks[]` requires at least one entry to be useful in combat (warning if zero — see advisory).

**Advisory (warnings):**
- `attackScore > 100` (rules cap).
- A "fast" creature with 0 movement (likely an authoring slip).
- An immunity list that contradicts the creature's stated `damageType` (e.g., immune to laser but its only attack is a laser).

### Sheet layout (one screen)

Recommended creature sheet sections, top-to-bottom:

1. Header: name, size, ecology, native world.
2. Stat strip: IM / DEX / STA / Attack / Movement.
3. Attacks table: one row each with damage and range bands.
4. Defense block: immunities, halves, armor points.
5. Special abilities: bullet list.
6. Goal + GM notes (collapsible).

This explicitly does **not** include: ability pairs, skills, racial abilities, inventory, defenses-as-items, ledger, XP, personality tracking. If you find yourself wanting any of those, you probably want the `npc` type instead.

---

## Item: `race`

The four playable races plus future Expanded races.

```text
system: {
  description:           HTML
  modifiers: {
    str:                 Number  // signed; e.g. Yazirian = -10 to STR/STA
    dex:                 Number  // applied to both DEX and RS
    int:                 Number  // applied to both INT and LOG
    per:                 Number  // applied to both PER and LDR
  }
  movement: {
    walking:             Number
    running:             Number
  }

  racialAbilities: Array<{                  // [B+X] structured collection
    key:                 String              // "lieDetection" | "comprehension" | "battleRage"
                                            //  | "elasticity" | "ambidexterity" | "gliding" | ...
    label:               String
    description:         HTML
    trainedAbilityRef:   String              // [X] Item id of a trainedAbility item if applicable
    effectId:            String              // [X] Active Effect to enable (if always-on or trigger)
    isPassive:           Bool                // [B+X] true for free-text Basic notes; false if mechanical
  }>

  bonusPicks: Array<{                        // [X] Human-style "+5 to one ability"
    amount:              Number
    slots:               Number              // how many ability scores receive the bonus
    appliesTo:           String              // "any" | "abilityPair" — restricts the picker UI
  }>

  // Yazirian-specific data; ignored for other races
  gliding: {                                 // [X]
    available:           Bool
    minStartHeight:      Number              // 10 m
    maxDistanceByGravity: { ".6": Number, ".7": Number, ".8": Number, ".9": Number, "1.0": Number }
    forbiddenBelow:      Number              // 0.6 g
    forbiddenAbove:      Number              // 1.0 g
  }
  lightSensitivity: {                        // [X]
    affected:            Bool
    penalty:             Number              // -15 to DEX/RS
    mitigations:         SetField<String>    // "darkGoggles" | ...
  }

  // Dralasite-specific
  elasticity: {                              // [X]
    available:           Bool
    limbsPerDexBucket:   Number              // 10 (1 limb per 10 DEX)
    limbGrowMinutes:     Number              // 5
    maxFiringLimbs:      Number              // 2
  }
}
```

### Seed values from the rulebook

| Race | STR/STA | DEX/RS | INT/LOG | PER/LDR | Walk | Run |
|---|---|---|---|---|---|---|
| Human | +0 | +0 | +0 | +0 | 2 | 6 |
| Dralasite | +5 | −5 | +0 | +0 | 1 | 4 |
| Vrusk | −5 | +5 | +0 | +0 | 3 | 7 |
| Yazirian | −10 | +5 | +5 | +0 | 2 | 6 |

---

## Item: `skill`

Basic only uses this as scaffolding; Expanded fills it out as the 13-skill PSA system.

```text
system: {
  description:           HTML
  psa:                   String       // [X] "military" | "technological" | "biosocial"
  isPsaForOwner:         Bool         // [X] derived in prepareDerivedData (vs. owner.system.psa)
  category:              String       // [B] "racial" (Basic-only convenience) | "psa" (Expanded)
  level:                 Number       // [B+X] 0 in Basic, 1..6 in Expanded
  ability:               String       // [B+X] bound ability key for rolls ("dex", "log", ...)
  bonus:                 Number       // [B+X] flat % bonus, signed
  rollFormula:           String       // [B+X] optional override

  weaponSkillKey:        String       // [X] "beam" | "gyrojet" | "projectile" | "thrown" | "melee" | ""
                                       // weapons reference this to look up skill bonuses
  isHeavyWeaponSkill:    Bool         // [X] applies the -1 effective level when firing heavy weapons untrained

  subskills: Array<{                  // [X] populated for Expanded skills
    key:                 String        // e.g. "setCharge", "operateComputer", "firstAid"
    label:               String
    successFormula:      String        // "30 + 10*level"
    notes:               HTML
  }>

  xpCost: {                           // [X] cost-per-level lookup
    perLevel: Array<Number>            // index 0..5 maps to level 1..6
    nonPsaPerLevel: Array<Number>      // doubled costs
  }

  uses:    { value: Number, max: Number, per: String }   // [B+X]
  rulesEdition:          String       // "basic" | "expanded" | "knightHawks"
}
```

---

## Item: `trainedAbility` (NEW)

For Dralasite Lie Detection, Vrusk Comprehension, Yazirian Battle Rage and similar percentage-based, XP-improvable racial abilities.

```text
system: {
  description:           HTML
  raceKey:               String       // "dralasite" | "vrusk" | "yazirian" | "human" | "sathar"
  baseChance:            Number       // 5 (Lie Detection), 15 (Comprehension), 5 (Battle Rage)
  currentChance:         Number       // capped at cap
  cap:                   Number       // 100 default
  xpPerPoint:            Number       // XP cost to raise by +1
  rollType:              String       // "passive" (referee rolls) | "active" (player rolls)
  triggersEffectId:      String       // optional: AE to apply on success (e.g. yazirian-battle-rage)
  cooldown: {
    duration:            Number       // seconds
    perEncounter:        Bool
  }
  rulesEdition:          String       // "expanded" | "knightHawks" — empty in Basic
}
```

---

## Item: `weapon`

```text
system: {
  description:           HTML
  weaponType:            String  // [B+X] "pistol" | "rifle" | "grenade" | "melee" | "heavy" | "thrown"
  weaponSkillKey:        String  // [X] "beam" | "gyrojet" | "projectile" | "thrown" | "melee" | ""

  damageFormula:         String  // [B+X] "1d10", "2d10", "1d10 per SEU"
  damageType:            String  // [X] "laser" | "sonic" | "inertia" | "gauss" | "needler" | "other"

  rangeBands: {
    pb:       { min: Number|null, max: Number|null, mod: Number }
    short:    { min: Number, max: Number, mod: Number }
    medium:   { min: Number, max: Number, mod: Number }
    long:     { min: Number, max: Number, mod: Number }
    extreme:  { min: Number, max: Number, mod: Number }
  }

  ammo: {
    uses:                String   // [B+X] "clip" | "powerpack" | "seu" | "rounds" | "none"
    capacity:            Number
    consumed:            Number
    clipItem:            String
    seuPerShot:          Number   // [X] for laser/sonic
    variableSetting: {            // [X] laser/sonic variable damage
      min:               Number   // SEU floor
      max:               Number
      current:           Number
    }
  }

  cost:                  Number
  twoHanded:             Bool

  mechanics: {
    tags:                SetField<String>   // "ranged", "areaEffect", "automatic", "burst"
    onHitEffectIds:      Array<String>      // Active Effect IDs to apply on hit
    isHeavy:             Bool               // [X] applies -1 effective level when firing untrained
    rateOfFire:          Number             // [X] shots per turn (1, 2, 3)
    burst: {                                // [X]
      available:         Bool
      dice:              String              // "5d10"
      perAdditional:     String              // "1d10"
      maxTargets:        Number              // 5
      areaWidth:         Number              // 10 m
    }
    accessories: Array<{                    // [X] scopes, bipods, etc.
      key:               String              // "scope" | "bipod"
      effect:            String              // "shiftRangeBandDown" | "+5"
    }>
    defenseTypes:        SetField<String>   // [X] damage types this weapon deals; matches screen/armor.defends
  }

  rulesEdition:          String
}
```

### Seed values from the rulebook

| Weapon | Damage | PB | Short | Medium | Long | Extreme | Capacity | Cost (Cr) |
|---|---|---|---|---|---|---|---|---|
| Gyrojet Pistol | 2d10 | — | — | 2–10 | 11–20 | 21–30 | 10 | 200 |
| Laser Pistol | 1d10 | — | 2–4 | 5–10 | 11–20 | 21–40 | 20 | 600 |
| Laser Rifle | 1d10 | 1–2 | 3–8 | 9–20 | 21–40 | 41–80 | 10 | 800 |
| Needler Pistol | 2d10 | — | 2–3 | 4–6 | 7–12 | 13–20 | 10 | 200 |
| Doze Grenade | special | — | — | 2–3 | 4–5 | 6–10 | 1 | 10 |

Range modifiers are universal across weapons in Basic: PB `0`, Short `−10`, Medium `−20`, Long `−40`, Extreme `−80`.

---

## Item: `armor`

Passive worn armor (no power source). Distinct from `screen` (powered).

```text
system: {
  description:           HTML
  armorType:             String        // [X] "skeinsuit" | "lightInertiaArmor" | ...
  reductions: Array<{                  // [X] one row per damage type
    damageType:          String         // "inertia" | "needler" | "laser" | ...
    mode:                String         // "half" | "full" | "flat"
    amount:              Number|null    // for "flat" mode; null for "half" / "full"
  }>
  cost:                  Number
  weight:                Number
  mechanics: { tags: SetField<String> }
}
```

---

## Item: `screen` (NEW)

Powered defensive screens. Mutually exclusive — only one screen can be active at a time per character.

```text
system: {
  description:           HTML
  screenType:            String        // "albedo" | "inertia" | "gauss" | "sonic" | "chameleon"
  defends:               SetField<String>   // matches weapon.mechanics.defenseTypes
  reduction:             String        // "half" | "full" | "absorbsN"
  capacity:              Number        // total absorbable (albedo: 100 pts) or per-hit threshold
  seuPerHit:             Number        // SEU drained per damaging hit (or per N points)
  power: {
    source:              String        // "clip" | "beltpack" | "powerpack"
    capacityRef:         String        // Item id of attached powerSource
    seuRemaining:        Number
  }
  donTime:               Number        // turns to put on/take off (default 5)
  active:                Bool          // is the screen currently on?
  cost:                  Number
}
```

---

## Item: `powerSource` (NEW)

SEU energy storage and ammunition rolled into one. Replaces the implicit "powerpack" reference in Basic.

```text
system: {
  description:           HTML
  sourceType:            String        // "powerclip" | "beltpack" | "powerpack"
                                       //  | "parabatteryT1" | "parabatteryT2"
                                       //  | "parabatteryT3" | "parabatteryT4"
                                       //  | "ammoClip"
  capacity:              Number        // SEU or rounds
  remaining:             Number
  rechargeable:          Bool
  cost:                  Number
  weight:                Number
}
```

> The Basic `ammo` subtype stays for non-SEU consumables (gyrojet rounds, needler clips, projectile rounds). For SEU-using items, point at a `powerSource`.

---

## Item: `ammo`

```text
system: {
  description:           HTML
  ammoType:              String  // "gyrojetClip" | "needlerClip" | "laserPowerpack"
  shots:                 Number  // total shots in a fresh pack
  cost:                  Number
}
```

### Seed values

| Ammo | Type | Shots | Cost (Cr) |
|---|---|---|---|
| Gyrojet Clip | gyrojetClip | 10 | 10 |
| Needler Clip | needlerClip | 10 | 10 |
| Laser Powerpack | laserPowerpack | 20 (pistol) / 10 (rifle) | 20 |

> The laser powerpack is the same item; shots-per-pack depends on the weapon firing it. Track this on the **weapon** (`ammo.capacity`) rather than the ammo item, so Expanded heavy weapons can declare different shots/pack values.

---

## Item: `gear`

Catch-all for non-consumable, non-weapon equipment.

```text
system: {
  description:           HTML
  weight:                Number   // kg (informational; Basic doesn't enforce encumbrance)
  cost:                  Number
  qty:                   Number
  isKit:                 Bool     // true for Standard Equipment Pack
  contents: Array<{ ref: String, qty: Number }>   // populated only if isKit
  mechanics: { tags: SetField<String> }
}
```

### Seed values (Standard Equipment Pack)

A single `isKit: true` gear item containing references to: Chronograph/Communicator, Coveralls, Doze Grenade, First Aid Pak, ID Card, Pocket Tool, Survival Rations.

---

## Item: `consumable`

For Stimdose, Staydose, food, ammo-as-consumed-resource if you decide that's cleaner than the `ammo.consumed` counter.

```text
system: {
  description:           HTML
  uses:                  { value: Number, max: Number }
  cost:                  Number
  effectIds:             Array<String>   // Active Effect IDs applied on use
  consumeOnUse:          Bool
}
```

### Seed values

| Consumable | Effect | Cost (Cr) |
|---|---|---|
| Stimdose | +10 STA for 3 hours; cannot exceed `stamina.max`; will not revive someone at ≤0 STA from wounds | (in First Aid Pak) |
| Staydose | Stabilize: keeps an actor at ≤0 STA alive for 24 hours | (in First Aid Pak) |
| First Aid Pak | Container/kit: provides 1× Stimdose + 1× Staydose | 20 |
| Survival Rations (5 days) | None mechanical | 5 |

---

## Item: `vehicle`

Used for owned vehicles. When tokenized, prefer the optional Phase 4 `vehicle` actor.

```text
system: {
  description:           HTML
  vehicleClass:          String        // "skimmer" | "monorail" | "groundCar" | "groundCycle"
                                       //  | "groundTransport" | "hoverCar" | "hoverCycle"
                                       //  | "hoverTransport" | "explorer" | "glijet"
                                       //  | "jetcopter" | "aircar"
  passengers:            Number

  // Basic uses squares-per-turn; Expanded uses meters-per-turn. Both fields exist;
  // a derivation in prepareDerivedData ties them together using world grid distance.
  speedSquaresPerTurn:   Number        // [B]
  turnPenalty:           Number        // [B] squares allowed when turning (Skimmer = 5)

  movement: {                          // [X]
    accel:               Number         // m/turn² (per-turn delta)
    decel:               Number
    topSpeed:            Number         // m/turn
    turnSpeed:           Number         // m/turn cap for normal turns
    backwardMax:         Number         // 50 m/turn typical
  }
  capabilities: {                      // [X]
    pivot:               Bool           // hover vehicles + Explorer
    skidTurn:            Bool           // ground cars/cycles + Explorer
    flying:              Bool           // jetcopter/aircar/glijet
    waterCapable:        Bool
  }
  parabatteryType:       Number|null   // [X] 1..4, or null for non-electric (glijet)
  rangeKm:               Number        // [X] 1000 km on a fresh parabattery for most
  damage: {                            // [X]
    type:                String         // "ground" | "flying"
    structuralPoints:    Number
    accumulatedDamage:   Number
  }

  cover:                 Bool          // [B+X] gives cover to occupants (hard cover = "metalVehicle")
  shotPenaltyDriver:     Number        // [B+X] -10 if driver fires
  cost:                  Number
  rentalCostPerDay:      Number        // [B+X]
}
```

### Seed values

| Vehicle | Speed | Turn Penalty | Passengers | Cover |
|---|---|---|---|---|
| Skimmer | 10 | 5 | 5 | yes |
| Monorail Car | 10 | n/a | 6 | n/a (cannot fire in/out) |

---

## Item: `computer` (NEW, stub-in-Basic)

Placeholder in Basic so v0.1 declares the subtype. Schema fills out in Phase 6.

```text
system: {
  description:           HTML
  level:                 Number       // [X] 1..6
  functionPoints:        { used: Number, max: Number }   // [X]
  installedPrograms:     Array<String>   // [X] Item ids of `program` items
  weight:                Number       // [X] kg; also doubles as structuralPoints
  structuralPoints: { value: Number, max: Number }   // [X]
  powerSource:           String       // [X] reference to a powerSource Item id
}
```

---

## Item: `program` (NEW, stub-in-Basic)

```text
system: {
  description:           HTML
  programType:           String       // [X] "analysis" | "bureaucracy" | "commerce" | "communication"
                                       //  | "computerSecurity" | "industry" | "informationStorage"
                                       //  | "installationSecurity" | "language" | "lawEnforcement"
                                       //  | "lifeSupport" | "maintenance" | "robotManagement"
                                       //  | "transportation"
  level:                 Number       // [X] 1..6
  functionPoints:        Number       // [X]
  cost:                  Number
}
```

---

## Actor: `robot` (NEW, stub-in-Basic)

```text
system: {
  description:           HTML
  robotType:             String       // [X] "maintenance" | "security" | "service" | ...
  level:                 Number       // [X] 1..6
  mission:               HTML         // [X]
  functions:             Array<HTML>  // [X]
  installedPrograms:     Array<String>   // [X] Item ids
  weapons:               Array<String>   // [X] Item ids
  structuralPoints:      { value: Number, max: Number }   // [X]
  securityLock:          Bool         // [X]
  abilities: { dex: { value: Number }, sta: { value: Number, max: Number } }
}
```

---

## Actor: `vehicle` (NEW, placeholder — fills out in Phase 4+)

The token-on-the-map form of a vehicle. The schema is **lean by design** — most static stats (top speed, turn speed, parabattery type, cost) live on the **Item** `vehicle` it was created from. The actor records only what changes during play: current speed, accumulated damage, steering condition, who's aboard.

When a player drags an Item `vehicle` to the canvas, the system creates an Actor `vehicle` and copies the static stats into a `template` snapshot. If the underlying Item is later updated, the actor can opt-in to re-sync via a sheet button.

```text
system: {
  description:           HTML

  // Snapshot of the source Item — re-syncable
  templateRef:           String        // Item id of the source vehicle item
  template: {                          // [B+X] frozen copy at instantiation time
    vehicleClass:        String         // "skimmer" | "groundCar" | "hoverCar" | "jetcopter" | ...
    passengers:          Number
    speedSquaresPerTurn: Number         // Basic
    turnPenalty:         Number         // Basic
    movement: {                         // Expanded
      accel:             Number
      decel:             Number
      topSpeed:          Number
      turnSpeed:         Number
      backwardMax:       Number
    }
    capabilities: {
      pivot:             Bool
      skidTurn:           Bool
      flying:            Bool
      waterCapable:      Bool
    }
    parabatteryType:     Number|null
    rangeKm:             Number
    structuralPointsMax: Number
    cover:               Bool
    shotPenaltyDriver:   Number
  }

  // Live state — what actually changes during a session
  speed:                 Number         // [B+X] current speed (squares/turn in Basic, m/turn in Expanded)
  facing:                Number         // [B+X] degrees (0–360); informational, not enforced in Basic
  altitude:              Number         // [X] meters (flying vehicles)
  fuelOrPower: {                        // [X] generic energy budget
    value:               Number         // SEU remaining or fuel turns remaining (glijet)
    max:                 Number
    units:               String         // "seu" | "fuelTurns" | "km"
  }
  structuralPoints:      { value: Number, max: Number }   // [B+X]

  // Damage flags from the Vehicle Damage Table (Expanded), but useful in Basic too
  damageFlags: {
    steeringJammed:      String         // "" | "left" | "right" | "straight"
    accelDelta:          Number         // signed; reduces template.movement.accel
    topSpeedDelta:       Number         // signed
    turnSpeedDelta:      Number         // signed
    burning:             Bool
    forcedLanding:       Bool           // [X] flying only
    outOfControl:        Bool
  }

  // Crew positions — structured seats that other actors can occupy
  positions: Array<{
    key:                 String         // unique within vehicle: "driver" | "co-pilot" | "gunner-1" | "passenger-3"
    label:               String         // display name
    role:                String         // "driver" | "co-pilot" | "gunner" | "passenger" | "engineer" | "comms"
    required:            Bool           // vehicle won't move without this seat filled (true for driver)
    occupantActorId:     String|null    // character/npc actor id currently seated; null = empty
    occupantTokenId:     String|null    // optional token id when the seated actor is a tokenized presence
    controls:            SetField<String>   // which controls this seat can operate:
                                         //  "drive" | "navigate" | "fireMounted" | "comms" | "scan" | "loadCargo"
    weaponMountKeys:     Array<String>  // keys into weaponMounts[] this seat can fire
    canDisembark:        Bool           // false for "strapped in" passengers (NPC prisoners, etc.)
    notes:               HTML
  }>

  // Mounted weapons — vehicle-attached weapons that integrate with occupants' skills
  weaponMounts: Array<{
    key:                 String         // unique: "forward-laser" | "ventral-turret" | "co-axial"
    label:               String

    // Source weapon — stored as both a reference and a frozen snapshot so the mount keeps working
    // even if the source item is later changed or deleted
    weaponItemRef:       String         // Item id (or compendium ref) of the underlying weapon item
    weaponSnapshot:      Object         // frozen copy of weapon.system at mount time
                                        //   (damageFormula, rangeBands, ammo, mechanics, defenseTypes...)

    // Mount-specific overrides on top of the snapshot
    arc:                 String         // "forward" | "rear" | "left" | "right" | "turret360" | "fixed"
    rangeOverride:       Object|null    // optional new rangeBands (heavy laser variants, etc.)
    damageOverride:      String|null    // optional override damage formula
    isHeavy:             Bool           // mounted heavy weapons; affects skill penalty for untrained
    twoHanded:           Bool           // informational; vehicle mounts usually ignore

    // Independent ammo/power tracking — separate from any character's pack
    ammo: {
      uses:              String         // "clip" | "powerpack" | "seu" | "rounds" | "none"
      capacity:          Number
      consumed:          Number
      reservoirRef:      String|null    // [X] optional powerSource Item id for SEU draw
    }

    // Wiring to crew
    operatedByPositionKey: String|null  // key of the position that fires this; null = unmanned/auto
    requiresSkill:       String         // weaponSkillKey for to-hit math: "beam" | "gyrojet" | ...

    // State
    status:              String         // "operational" | "damaged" | "destroyed" | "jammed"
    structuralDelta:     Number         // damage taken; full destruction at structuralCapacity
    structuralCapacity:  Number

    // Visuals / metadata
    icon:                String         // path to small icon on the dashboard
    notes:               HTML
  }>

  // Convenience accessor for the legacy `driver` shortcut (kept for back-compat with code that ships in Phase 0–3)
  driver:                String         // mirrors positions.find(p => p.role === "driver")?.occupantActorId

  // Cargo
  cargo: {
    massKg:              Number         // [X]
    volumeM3:            Number         // [X]
    notes:               HTML
  }

  // Disposition (so vehicles can act as "creatures" in a chase scene)
  disposition:           String         // "neutral" | "hostile" | "friendly"
  controlledByGm:        Bool           // true for unmanned/runaway vehicles
}
```

### Crew + mounted-weapon integration

The vehicle sheet is the operational hub: a character takes a seat, the vehicle gains a driver/gunner; that character's relevant skill, ability scores, and Active Effects feed into rolls launched from the **vehicle's** sheet. The character actor stays the source of truth for skills and abilities — the vehicle is the chassis.

#### Seating an actor

Drag a character or NPC token onto a position slot on the vehicle sheet, or call `vehicle.seatActor(positionKey, actorId)`. The system:

1. Validates the position is empty (or prompts to swap).
2. Sets `positions[i].occupantActorId = actorId` and the optional token id.
3. Fires `Hooks.callAll("starFrontiers.actorSeated", { vehicle, position, actor })`.
4. Refreshes the dashboard so weapon mounts wired to that position become live.

`vehicle.unseat(positionKey)` reverses it. If `controlledByGm` is `true` and a position is `required` but empty, the vehicle is flagged immobile.

#### Firing a mounted weapon

When the player clicks "Fire" on a weapon-mount row in the vehicle dashboard:

1. Look up `mount.operatedByPositionKey` → resolve `position.occupantActorId` → resolve the **operator** actor.
2. If the position is empty or the operator is unconscious, the mount can't fire; show a warning.
3. Build the to-hit chance using a **composed context** that pulls from both the operator and the vehicle:

   | Source | Contribution |
   |---|---|
   | Operator | base `½ DEX` (Expanded) or full DEX (Basic) |
   | Operator | weapon-skill bonus `+10 × level` (looked up via `mount.requiresSkill`) |
   | Operator | wounded `−10` if `system.derived.isWounded` |
   | Operator | wrong-hand `−10` (waived for Vrusk; vehicle gunnery typically uses dominant) |
   | Operator's Active Effects | Battle Rage, careful aim, etc. |
   | Mount | `damageFormula`, `rangeBands`, `defenseTypes`, `arc` |
   | Mount | heavy-weapon penalty if `mount.isHeavy && operator.skillLevel(skill) === 0` |
   | Vehicle | `−10` if vehicle is moving (Basic & Expanded), `−20` if Expanded fast (>150 m/turn) |
   | Vehicle | additional arc penalty if target is outside `mount.arc` (referee adjudicates) |
   | Target | range band, cover, size, prone, etc. (standard ranged-attack pipeline) |

4. The combat module's `attackFlow` accepts a `ContextSource` interface so the same code path works for handheld weapons (operator = vehicle = same actor) and mounted weapons (operator and vehicle are different actors). Pseudo-shape:

   ```js
   await sf.combat.attackFlow({
     operator: actor,         // who's pulling the trigger
     weaponSnapshot: mount.weaponSnapshot,
     mountModifiers: { vehicleMoving, vehicleFast, arcPenalty },
     target: targetToken,
     skillKey: mount.requiresSkill,
     ammo: mount.ammo,        // decrement happens against the mount, not the operator
     onHitEffectIds: [...mount.weaponSnapshot.mechanics.onHitEffectIds]
   });
   ```

5. Damage rolls and Active Effects apply to the target as usual; ammo decrement happens against `mount.ammo`, not the operator's inventory.
6. The chat card surfaces both actors: "Bakchu (Yazirian) firing Vrusk Trader's forward laser at Sathar raider — chance 65%."

#### Driver actions

`controls: ["drive"]` positions get extra dashboard buttons:

- **Set speed / accelerate / decelerate** — bounded by the vehicle's `template.movement` and current damage flags.
- **Turn** — checks against `template.movement.turnSpeed`; if exceeded, prompts a Reaction Speed check (rolled against the operator's RS).
- **Special maneuvers** — pivot, skid turn, slip, stunt; gated by `template.capabilities`.
- **Emergency stop** — RS check against the operator.
- **Operate Machinery skill check** — Technician skill from the operator; for unfamiliar vehicles or hot-wiring scenarios.

These all trigger rolls against the operator's stats while the vehicle's sheet is the UI host.

#### Damage to the vehicle vs damage to occupants

When the vehicle takes damage:

1. The Vehicle Damage Table is rolled, applying a `damageFlags` mutation and possibly an Active Effect (`vehicle-burning`, `vehicle-spin`, etc.).
2. Crash damage to occupants is handled by the existing character damage pipeline: each `position.occupantActorId` is iterated and `applyDamage(actor, formula, { source: "crash" })` is called. Skeinsuit / inertia screen reductions apply normally because the **operator's** Active Effects and worn defenses are what gets queried.

This is what "full integration" buys: the vehicle and the actors aboard it stay separate documents, and the vehicle code reaches across to compose the right context per roll instead of duplicating data.

### Active Effects on vehicles

Vehicles use the standard Active Effects pipeline so the Vehicle Damage Table outcomes are mechanically real. Effect keys reserved:

| Key | Source | Mechanical effect |
|---|---|---|
| `vehicle-burning` | damage table 28+ | 1d10 damage to each occupant per turn; vehicle destroyed in 2 turns unless extinguished |
| `vehicle-spin` | damage table 27 | Driver makes RS check or loses control |
| `vehicle-rolling` | damage table 29+ | See Crashes section of Expanded rules |
| `vehicle-forced-landing` | flying damage 29–31 | 10 minutes of flight time before crash |

### Validation (vehicle)

**Hard:**
- `template.structuralPointsMax > 0` (a vehicle with 0 SP can't take damage).
- `speed >= 0`.
- Each `positions[i].key` is unique within the vehicle.
- Each `weaponMounts[i].operatedByPositionKey`, when non-null, must match an existing position key.

**Advisory (warnings):**
- `speed > template.movement.topSpeed` (likely a forgotten damage flag or a manual edit).
- `positions.filter(p => p.occupantActorId).length > template.passengers + 1` (driver counts; warn for a "stuffed clown car" scenario).
- A required position is empty but the vehicle is moving (`speed > 0`).
- `legacy driver` field doesn't match the actor seated in the position with `role === "driver"` (drift after manual edit).
- Vehicle has `flying: true` capability but `altitude === 0` — likely sitting on the ground; harmless, but flag for clarity.
- A weapon mount's `requiresSkill` doesn't match its underlying weapon's `weaponSkillKey` (probably a bad authoring choice).
- A weapon mount has `operatedByPositionKey` set but the position's `weaponMountKeys` does not include this mount key (link drift).

### Sheet layout (one screen)

Recommended dashboard:

1. Header: vehicle name, class, current speed / top speed gauge, structural points bar.
2. **Positions panel**: one card per seat. Each card shows the position label, role, the seated actor's portrait and key stats (DEX, relevant skill level, Stamina), an "Eject" button, and the controls/mounts wired to that seat.
3. **Weapon mounts panel**: one row per mount with arc badge, ammo gauge, "Fire" button, and a mount-status chip (operational / damaged / destroyed / jammed). The Fire button is enabled only when the wired position has a conscious occupant.
4. **Damage flags strip**: chips for steering jammed, accel/topSpeed/turnSpeed reductions, burning, forced landing, out of control. Tapping a chip explains the source roll.
5. **Power/fuel gauge** with refuel/recharge action.
6. **Cargo summary** (collapsible).
7. **Driver actions bar** (visible only when a driver is seated): set speed, accelerate, decelerate, turn, special maneuvers, emergency stop, operate machinery.
8. **Refresh from item** button to re-sync the `template` snapshot.

This sheet is **not** a character sheet. No skills, no abilities, no inventory beyond cargo. Skills and abilities are composed at roll time from the seated operator.

---

> All five actor subtypes (`character`, `npc`, `creature`, `robot`, `vehicle`) and all twelve item subtypes (`race`, `skill`, `trainedAbility`, `weapon`, `armor`, `screen`, `ammo`, `powerSource`, `gear`, `consumable`, `vehicle`, `computer`, `program`) are declared in `system.json`'s `documentTypes` from day one. Stub schemas are fine; Phase 6 fills them in without a manifest change.

---

## Active Effects vocabulary

These are well-known effect keys the system applies and reads. They live as Active Effects with `changes: []` plus `flags.starFrontiers.kind`.

| Key | Source | Duration | Mechanical effect |
|---|---|---|---|
| `unconscious-doze` | doze grenade hit | 1 hour (game time) | Disables actions; clears on Stimdose |
| `unconscious-wounds` | STA ≤ 0 | until Stimdose / hospital | Disables actions; STA recoveries blocked unless `stabilized` |
| `stim-window` | Stimdose used | 3 hours | `system.stamina.temp += 10` while active |
| `stabilized` | Staydose used | 24 hours | Prevents death-on-zero |
| `cover` | token state | turn-by-turn | Now an enum: `none` (0), `soft` (-10), `hard` (-20) |
| `running-or-skimmer` | movement | turn-by-turn | `-10` to outgoing to-hit |
| `yazirian-battle-rage` | Battle Rage triggers | until 5 min rest | `+20` to melee to-hit |
| `yazirian-light-sensitivity` | bright light, no goggles | scene/world | `-15` to DEX and RS |
| `anesthetic-window` | anesthetic dose | 5 hours | Cancels wounded `-10` penalty |
| `careful-aim` | declared at turn start | this turn | `+15` to ranged to-hit; one shot only |
| `dodging` | declared movement | this turn | Move at half running speed; `-20` to enemies' to-hit |
| `stunned` | sonic stunner / electrostunner | duration of stun | No actions; attackers gain `+20` |

---

## Settings (world-scoped)

| Key | Type | Default | Notes |
|---|---|---|---|
| `rulesEdition` | enum | `"basic"` | Toggles Expanded UI/fields. Phase-6 hook. Toggles Knight Hawks UI/fields. Phase-7 hook. |
| `automateAmmo` | bool | `true` | If false, weapons don't auto-decrement clips. |
| `automateActiveEffects` | bool | `true` | If false, Stimdose/doze are flag-only and need manual removal. |
| `gridDistanceMeters` | number | `5` | Should match `system.json` grid; advanced users only. |
| `chargenWizardOnNew` | bool | `true` | Shows the 8-step character builder on new actors. |

---

## Localization keys (initial)

`SF.Ability.Str`, `SF.Ability.Sta`, …, `SF.Ability.Ldr`, `SF.Race.Human/Dralasite/Vrusk/Yazirian`, `SF.Sheet.Tab.Abilities/Weapons/Defenses/Equipment/Skills/Personal`, `SF.Roll.ToHit`, `SF.Roll.Damage`, `SF.Mod.Range.PB/Short/Medium/Long/Extreme`, `SF.Mod.Cover`, `SF.Mod.Movement`, `SF.Effect.UnconsciousDoze`, etc.
