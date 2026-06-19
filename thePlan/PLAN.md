# Master Plan

## 1. Scope

A FoundryVTT v14 system named **`star-frontiers`** (working ID — change at will) that supports playing Star Frontiers: Alpha Dawn **Basic** rules at the table, with extension points kept open for the **Expanded** rules.

### In scope (Basic)

- Four playable races (Human, Dralasite, Vrusk, Yazirian) with their ability modifiers and movement rates.
- Eight abilities in four pairs (STR/STA, DEX/RS, INT/LOG, PER/LDR), with initiative modifier derivation.
- Combat resolution: percentile to-hit roll (Dexterity − range mod − movement mod − cover mod), automatic hit on 01–05, damage rolls.
- Weapons (Gyrojet Pistol, Laser Pistol, Laser Rifle, Needler Pistol, Doze Grenade) with range bands and ammo tracking.
- Equipment (Standard Equipment Pack, First Aid Pak, Stimdose, Staydose, Chronograph/Communicator, ID Card, Pocket Tool, Coveralls, Survival Rations).
- Vehicles (Skimmer, Monorail) as actor type or item type — see §3.
- Stamina damage / unconsciousness / Staydose stabilization.
- Healing rules (Stimdose effect window, hospital cost-per-point).
- Money (Credits) with simple ledger.
- NPCs and creatures including the "Designing Your Own Creature" schema.

### Out of scope (Phase ≤4)

- Expanded skills system, advanced combat (burst fire, melee, special weapons), starships, character advancement (XP), planet/system tools.

### Hooks reserved for Expanded (revised after reviewing Expanded PDF)

After cataloguing the Expanded rules, the following design changes are folded into Phase 1 schemas so we don't have to migrate later. Full detail in `EXPANDED-NOTES.md`.

- **Trained-ability item subtype** (NEW): supports Dralasite Lie Detection, Vrusk Comprehension, Yazirian Battle Rage as proper percentage abilities with XP costs and trigger Active Effects.
- **Skill schema** widened with `psa`, `subskills[]`, `xpCost`, `weaponSkillKey`, `isHeavyWeaponSkill` (dormant in Basic).
- **Race item** widened with structured `racialAbilities[]`, `bonusPicks[]` (Human +5), Yazirian `gliding` and `lightSensitivity` blocks, Dralasite `elasticity`.
- **Weapon item** widened with `weaponSkillKey`, `damageType`, `isHeavy`, `rateOfFire`, `burst`, `variableSetting` (laser SEU dial), `accessories[]`, `defenseTypes`.
- **Cover** widened from boolean to `none | soft | hard` enum.
- **Screen item subtype** (NEW) — separate from `armor` because screens are powered (SEU draw) and mutually exclusive.
- **PowerSource item subtype** (NEW) — formalizes SEU economy (clips, beltpacks, powerpacks, parabatteries T1–T4).
- **Vehicle item** widened with the Expanded movement model (accel/decel/topSpeed/turnSpeed), `capabilities` (pivot/skidTurn/flying/water), `parabatteryType`, `damage{type, structuralPoints}`.
- **Computer/Program item subtypes and Robot actor subtype** declared in `documentTypes` from day 1 (empty schemas) so Phase 6 doesn't change the manifest.
- **Active Effects vocabulary** expanded to include `yazirian-battle-rage`, `yazirian-light-sensitivity`, `anesthetic-window`, `careful-aim`, `dodging`, `stunned`.
- A **`rulesEdition` setting** (`"basic" | "expanded"`) read by sheets and roll formulas to gate features.

## 2. Design principles

1. **Data model first, sheet second.** The schemas in `DATA-MODEL.md` are authored before any sheet logic, so the existing character sheet shell can be wired progressively without churn.
2. **Foundry v14 idioms.** Use `TypeDataModel` subclasses (not `template.json` field init), `ApplicationV2`/`ActorSheetV2` with `HandlebarsApplicationMixin`, and the v14 `Roll` API for percentile rolls.
3. **Transparent rolls.** Every to-hit and damage roll is a real `Roll` instance with a chat card showing operands (DEX, range mod, cover, etc.), so rules-lawyering and house-ruling stay easy.
4. **Compendium-driven content.** Races, weapons, equipment, NPCs, and creatures live in compendium packs (LevelDB). The system code never hard-codes content rows.
5. **Data > code for stat blocks.** "Designing Your Own Creature" is a data shape, not an alternate code path — one creature actor type covers everything.
6. **Localization-ready.** All user-visible strings go through `lang/en.json`, even in v0.

## 3. Key architectural decisions

| Decision | Choice | Rationale |
|---|---|---|
| Foundry version | v14 | Current major; aligns with v14 API doc the dev will reference. |
| Schema mechanism | `TypeDataModel` per subtype | v14 deprecates legacy `template.json` field init; DataModels give validation and `prepareDerivedData`. |
| Sheet framework | `ActorSheetV2` + `HandlebarsApplicationMixin` | Existing shell can be ported into this; built-in drag/drop and item handling. |
| Vehicles | `Item` subtype `vehicle` for owned/parked vehicles + `Actor` subtype `vehicle` for tokenized ones | Item = catalog/inventory entry; Actor = token-on-the-map with live damage and occupants. Both subtypes are declared in `documentTypes` from day 1; the Actor schema is a placeholder until Phase 4. |
| Compendium format | LevelDB packs built from YAML/JSON sources via the `foundryvtt-cli` tool | Authoring as flat files keeps content in git and reviewable; CLI compiles to LevelDB on build. |
| Roll formula style | `1d100` for to-hit, named damage like `2d10` for damage | Matches the rules verbatim; chat card shows the modifier breakdown. |
| Active Effects | Used sparingly: doze grenade unconsciousness, Stimdose +10 STA window, Staydose stabilize | Time-bounded mechanical changes map cleanly to Active Effects with duration. |

## 4. Sequencing rationale (why this order)

A v14 system is most fragile when you build a sheet against a schema you haven't finalized — every schema change cascades through the sheet template, prepare functions, and any seeded compendium data. So the plan front-loads:

1. **Manifest + DataModels with no UI** (Phase 0–1). Validates that documents save, load, and round-trip.
2. **Sheet wiring on a skeleton** (Phase 2). Connects the existing shell to fields that already exist; less rework.
3. **Combat/dice** (Phase 3). The most rules-heavy code; postponed until data is settled.
4. **Compendium content** (Phase 4). Authored against a stable shape.
5. **Polish + Active Effects** (Phase 5).
6. **Expanded rules layer** (Phase 6+).

## 5. Success criteria for v0.1 ("Basic playable")

- [ ] A player can roll a Yazirian, a Vrusk, a Human, and a Dralasite, with correct ability modifiers and movement rates auto-applied.
- [ ] All five Basic-rule weapons resolve to-hit and damage from the sheet.
- [ ] Range, cover, running/skimmer movement modifiers are surfaced in the to-hit dialog and reflected in the chat card.
- [ ] Stamina goes down when damage hits; at ≤0, the actor is flagged unconscious.
- [ ] A doze grenade applies a 1-hour unconscious Active Effect on hit.
- [ ] Stimdose grants +10 STA for 3 hours, then expires; Staydose stabilizes a downed actor for 24 hours.
- [ ] Adventure 1 (Pan-Galactic Security Breach) is fully playable using only the system + bundled compendium.

## 6. Open questions to resolve before Phase 1

(These belong in `BACKLOG.md` if not answered; listing here so they aren't lost.)

1. System ID and display name. Suggested: `id: "star-frontiers"`, `title: "Star Frontiers (Alpha Dawn)"`.
2. License posture (MIT for code; CC-BY-NC for original prose; no bundled rule text).
3. Repository name and primary maintainer.
4. Whether the existing character sheet shell uses ApplicationV1 (legacy `ActorSheet`) or v2 (`ActorSheetV2`) — if v1, schedule a port in Phase 2.
5. Token movement: stick with grid squares = 5 m as the rules state, or convert to 1 m grid with multipliers?
6. Do we want a "Reader/Referee" mode toggle in settings (programmed-adventure mode for solo/duet)?
