# Compendium Content Backlog

What goes into each pack, with the canonical numbers from the Basic Rules. Pack names match those declared in `system.json`'s `packs[]` array.

> Authoring convention: each entry is a YAML file in `packs-source/<pack>/<slug>.yaml`. Build them into LevelDB with the official `foundryvtt-cli` (`fvtt package pack`).

---

## Pack `races` — 4 entries

| Entry | STR/STA | DEX/RS | INT/LOG | PER/LDR | Walk | Run | Notable racial abilities (free-text in Basic) |
|---|---|---|---|---|---|---|---|
| Human | +0 | +0 | +0 | +0 | 2 | 6 | Generalist baseline. |
| Dralasite | +5 | −5 | +0 | +0 | 1 | 4 | Shape-changing pseudopods, philosophical bent (no mechanical effect in Basic). |
| Vrusk | −5 | +5 | +0 | +0 | 3 | 7 | Eight-legged dexterity; "ambidextrous" if a house rule is wanted. |
| Yazirian | −10 | +5 | +5 | +0 | 2 | 6 | Light-sensitive eyes; gliding membranes (informational in Basic). |

Each entry's `description` block holds the prose fluff (write originally — do not paste rule text verbatim).

---

## Pack `skills` — empty in Basic, scaffolded for Expanded

Ship one example "Basic-mode Racial Ability" placeholder so the schema is exercised, e.g., `Yazirian Battle Rage` with `category: "racial"`, `level: 0`, `bonus: 0`.

---

## Pack `weapons` — 5 entries

| Entry | type | damage | PB | Short | Medium | Long | Extreme | Capacity | Cost |
|---|---|---|---|---|---|---|---|---|---|
| Gyrojet Pistol | pistol | 2d10 | — | — | 2–10 | 11–20 | 21–30 | 10 | 200 |
| Laser Pistol | pistol | 1d10 | — | 2–4 | 5–10 | 11–20 | 21–40 | 20 | 600 |
| Laser Rifle | rifle | 1d10 | 1–2 | 3–8 | 9–20 | 21–40 | 41–80 | 10 | 800 |
| Needler Pistol | pistol | 2d10 | — | 2–3 | 4–6 | 7–12 | 13–20 | 10 | 200 |
| Doze Grenade | grenade | special | — | — | 2–3 | 4–5 | 6–10 | 1 | 10 |

Universal range modifiers: PB `0`, Short `−10`, Medium `−20`, Long `−40`, Extreme `−80`.

Doze Grenade specifics: hit = `unconscious-doze` Active Effect on the target's square; miss = roll bounce direction (1d10) and bounce distance by the table — Short 1 sq, Medium 2 sq, Long 3 sq, Extreme 4 sq.

---

## Pack `ammo` — 3 entries

| Entry | ammoType | shots | Cost |
|---|---|---|---|
| Gyrojet Clip | gyrojetClip | 10 | 10 |
| Needler Clip | needlerClip | 10 | 10 |
| Laser Powerpack | laserPowerpack | 20 (pistol) / 10 (rifle) | 20 |

---

## Pack `equipment` — Standard Equipment Pack and its parts

The Standard Equipment Pack itself is a single `gear` item with `isKit: true` referencing the parts below.

| Entry | Type | Notes |
|---|---|---|
| Standard Equipment Pack | gear (kit) | Bundles all entries below. Auto-issued at character creation. |
| Chronograph/Communicator | gear | 5 km comms range, watch, calculator, summons rental skimmer/police. |
| Coveralls | gear | Climate-rated jumpsuit. |
| First Aid Pak | consumable (kit) | 1× Stimdose + 1× Staydose; 20 Cr to replace. |
| ID Card | gear | Credit card + monorail/skimmer auth (thumbprint-locked). |
| Pocket Tool | gear | Multi-tool; 25 m flashlight beam. |
| Survival Rations (5 days) | consumable | 1 Cr/day equivalent. |
| Doze Grenade | weapon | Already in `weapons`; pack just references it. |

---

## Pack `consumables` — 2 entries

- **Stimdose** — `effectIds: ["stim-window"]`, `consumeOnUse: true`. Cannot exceed `stamina.max`. Won't revive a wounds-unconscious actor.
- **Staydose** — `effectIds: ["stabilized"]`, `consumeOnUse: true`. Must be administered within 10 turns of falling to ≤0 STA.

---

## Pack `vehicles` — 2 entries

| Entry | speed | turnPenalty | passengers | cover | Notes |
|---|---|---|---|---|---|
| Skimmer | 10 | 5 | 5 | yes | 10 Cr/day rental; magnetic field slowing at intersections; driver cannot fire. |
| Monorail Car | 10 | — | 6 | — | 1 Cr/day all-day pass; cannot fire in or out; ID-locked boarding. |

---

## Pack `npcs` — Adventure 1 raiders

The four PGC security raiders, statted directly from Adventure 1.

| Name | Race | Weapon | IM | DEX | STA | Walk/Run |
|---|---|---|---|---|---|---|
| Konchinho | Dralasite | Laser Pistol | 5 | 45 | 35 | 1 / 4 |
| Gramic | Vrusk | Laser Pistol | 6 | 55 | 40 | 3 / 7 |
| Geiger | Human | Laser Pistol | 5 | 50 | 55 | 2 / 6 |
| Manetoe | Yazirian | Laser Pistol | 4 | 40 | 65 | 2 / 6 |

> Note: the PDF lists Geiger's IM as 5 with DEX 50 — that yields IM 5 (`ceil(50/10)`); shipped values match the printed table.

Optional: a "PGC Agent (Generic)" template NPC with full standard kit + laser pistol for the GM to clone.

---

## Pack `creatures` — 4 entries

### Hydra (signature creature)

```yaml
size: huge
movement: 4
initiativeMod: 5
abilities:
  dex: { value: 40 }
  sta: { value: 90, max: 90 }   # 30 per PC; world initialization scales this
attacks:
  - label: Nematocyst Dart
    type: darts
    damage: 1d10
    rangeBands: { pb: [1,2], short: [3,5], medium: [6,10], long: [11,20], extreme: [21,40] }
defense:
  immunities: [laser]
  notes: |
    Laser hits do no damage but cause budding: gain 10 STA and one new attack.
    Single needler/gyrojet shot dealing 15+ damage shears off a head and one attack.
    Three doze grenades on the same turn in the hydra's square knock it out.
specialAbilities:
  - key: growsStronger
    detail: "Hits by an immune weapon add +10 STA."
  - key: growsNewAttack
    detail: "Hits by an immune weapon add +1 attack."
goal:
  key: findSomeone
  notes: "Hunts its handler in the medical complex."
scaling: { staminaPerPC: 30, attacksPerPC: 1 }
```

### Funnel Worm

```yaml
size: large
movement: 0           # ambush only; sits in pit
initiativeMod: 4
abilities: { dex: { value: 45 }, sta: { value: 120, max: 120 } }
attacks:
  - label: Bite
    type: darts
    damage: 3d10
    rangeBands: { pb: [1,1], short: [], medium: [], long: [], extreme: [] }
defense: { notes: "Has cover (pit)." }
```

### Sandshark

```yaml
size: medium
movement: 6
initiativeMod: 5
abilities: { dex: { value: 50 }, sta: { value: 80, max: 80 } }
attacks:
  - label: Bite
    type: darts
    damage: 2d10
defense: { immunities: [needler] }
```

### Winged Ripper

```yaml
size: small
movement: 6
initiativeMod: 6
abilities: { dex: { value: 60 }, sta: { value: 30, max: 30 } }
attacks:
  - label: Talons
    type: darts
    damage: 1d10
defense: { notes: "−20 to be hit (small + flying)." }
```

### Authoring template (for any new creature)

```yaml
size: ""
movement: 0
initiativeMod: 0
abilities:
  dex: { value: 0 }
  sta: { value: 0, max: 0 }
attacks: []
defense:
  immunities: []
  regenerate: 0
  notes: ""
specialAbilities: []
goal: { key: "custom", progress: 0, target: 0, notes: "" }
scaling: { staminaPerPC: 0, attacksPerPC: 0 }
```

---

## Pack `tables` — Roll Tables

Ship a small set of Roll Tables that come up directly in the Basic rules:

1. **Ability Score Table** — d100 → base score (per the rulebook table).
2. **Grenade Bounce Direction** — 1d10 → relative direction (driven by which side the throw came from; ship one table for "from south" and have the system call it; orient via flags).
3. **Desert Event Table** — d100 → event (Lost, Sandstorm, Cool Cave, Funnel Worm, Mirage, Sandshark, Sunstroke, Winged Rippers, Poison Water, Oasis, Circle, No Event) per the "Creating Your Own Adventures" sample.
4. **NPC Reaction (Personality test)** — pass/fail descriptors keyed by margin.

---

## Pack `journal` — Reference handouts

A `journal` pack with rules-distilled reference (not verbatim rulebook text):

- "Combat Summary" card (Dexterity → range mod → movement mod → cover → roll d100 → damage).
- "Range Modifiers" cheat sheet.
- "Standard Equipment Pack" contents handout.
- "Healing & Drugs" reference.
- "Designing Your Own Creature" worksheet (matching the `creature` schema).

---

## Pack inclusion in `system.json`

```json
"packs": [
  { "name": "races",       "label": "Races",       "type": "Item",    "system": "star-frontiers" },
  { "name": "skills",      "label": "Skills",      "type": "Item",    "system": "star-frontiers" },
  { "name": "weapons",     "label": "Weapons",     "type": "Item",    "system": "star-frontiers" },
  { "name": "ammo",        "label": "Ammo",        "type": "Item",    "system": "star-frontiers" },
  { "name": "equipment",   "label": "Equipment",   "type": "Item",    "system": "star-frontiers" },
  { "name": "consumables", "label": "Consumables", "type": "Item",    "system": "star-frontiers" },
  { "name": "vehicles",    "label": "Vehicles",    "type": "Item",    "system": "star-frontiers" },
  { "name": "npcs",        "label": "NPCs",        "type": "Actor",   "system": "star-frontiers" },
  { "name": "creatures",   "label": "Creatures",   "type": "Actor",   "system": "star-frontiers" },
  { "name": "tables",      "label": "Tables",      "type": "RollTable","system": "star-frontiers" },
  { "name": "journal",     "label": "Reference",   "type": "JournalEntry","system": "star-frontiers" }
]
```
