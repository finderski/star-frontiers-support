# Phased Roadmap

Each phase ends in a runnable, demoable system. "Done" means the listed acceptance checks pass on a clean Foundry world.

---

## Phase 0 — Project skeleton and manifest

**Goal:** Foundry recognizes the system and loads it without errors.

### Tasks
1. Repo init: `package.json`, `.editorconfig`, `.gitignore`, `LICENSE`, `README.md`.
2. Decide build pipeline. Recommended: minimal `esbuild` (or `rollup`) bundling `module/star-frontiers.mjs`. Skip TypeScript v0 unless team prefers it.
3. Author `system.json` with: `id`, `title`, `description`, `version`, `compatibility.minimum/verified`, `authors`, `esmodules`, `styles`, `languages`, `packs`, `documentTypes`, `socket: false` (for now), `gridDistance: 5`, `gridUnits: "m"`, `primaryTokenAttribute: "stamina"`.
4. Add empty `lang/en.json`.
5. Add a single empty stylesheet `styles/star-frontiers.css`.
6. Wire `module/star-frontiers.mjs` with a `Hooks.once("init", () => { console.log("SF | init"); })`.
7. Drop the existing character sheet shell into `templates/actor/character-sheet.hbs` (rename to match conventions; do not yet bind data).

### Acceptance
- System appears in Foundry's "Game Systems" list with correct title and version.
- Creating a world with this system loads with **zero** console errors.
- The character sheet shell renders for a new actor (data may be empty).

### Reference: minimum `system.json` shape (v14)

```json
{
  "id": "star-frontiers",
  "title": "Star Frontiers (Alpha Dawn)",
  "description": "Community system for the classic TSR Star Frontiers RPG.",
  "version": "0.0.1",
  "compatibility": { "minimum": "13", "verified": "14" },
  "authors": [{ "name": "Rich" }],
  "esmodules": ["module/star-frontiers.mjs"],
  "styles": ["styles/star-frontiers.css"],
  "languages": [{ "lang": "en", "name": "English", "path": "lang/en.json" }],
  "packs": [],
  "documentTypes": {
    "Actor": { "character": {}, "npc": {}, "creature": {}, "robot": {}, "vehicle": {} },
    "Item":  {
      "race": {}, "skill": {}, "trainedAbility": {},
      "weapon": {}, "armor": {}, "screen": {}, "ammo": {}, "powerSource": {},
      "gear": {}, "consumable": {}, "vehicle": {},
      "computer": {}, "program": {}
    }
  },
  "grid": { "distance": 5, "units": "m" },
  "primaryTokenAttribute": "stamina"
}
```

> v14 note: the legacy top-level `gridDistance` / `gridUnits` keys still work but the nested `grid` object is preferred going forward.

---

## Phase 1 — Data models

**Goal:** Every Actor/Item subtype has a working `TypeDataModel` with proper field types, defaults, and `prepareDerivedData`. Documents create, save, reload, and validate.

### Tasks
1. `module/data/abilities.mjs` — a small helper for the eight abilities and the four pairs.
2. `module/data/actor/character.mjs` extends `foundry.abstract.TypeDataModel`. Implement schema per `DATA-MODEL.md → Character`.
3. `module/data/actor/npc.mjs` — slim character variant.
4. `module/data/actor/creature.mjs` — implements the "Designing Your Own Creature" schema.
5. `module/data/item/{race,skill,weapon,armor,ammo,gear,consumable,vehicle}.mjs` — one file per Item subtype.
6. Register all of them in the `init` hook:

   ```js
   Hooks.once("init", () => {
     CONFIG.Actor.dataModels.character = sf.data.CharacterData;
     CONFIG.Actor.dataModels.npc = sf.data.NpcData;
     CONFIG.Actor.dataModels.creature = sf.data.CreatureData;
     CONFIG.Item.dataModels.race = sf.data.RaceData;
     // ... etc
   });
   ```

7. Implement `prepareDerivedData()` on `CharacterData`:
   - `initiativeMod = Math.ceil(reactionSpeed / 10)`
   - `walking`, `running` derived from `race` (lookup table).
   - `currentStaminaMax = stamina` (with a `staminaTemp` overlay for Stimdose).
8. Migration shim: ship a no-op `migrations.mjs` so we can add migrations in Phase 5+ without churn.

### Acceptance
- Creating a Character actor in the world UI lets you set STR/STA, DEX/RS, INT/LOG, PER/LDR.
- Setting `race = "yazirian"` and `dexReact = 50` reflects `initiativeMod = 5`, `walking = 2`, `running = 6` in the prepared data (verifiable in console: `actor.system.derived.initiativeMod`).
- Validation rejects negative ability scores and out-of-range values (1–100).
- All eight Item subtypes can be created in the world's items directory and round-trip save/reload.

---

## Phase 2 — Sheet wiring

**Goal:** The existing character sheet shell binds to the schema; players can fill out a character without touching the document data directly.

### Tasks
1. Convert sheet to `ActorSheetV2` + `HandlebarsApplicationMixin` if not already there. (If the shell is v1, port now — v14 is the right time.)
2. Define `parts` (header, abilities, weapons, defenses, equipment, skills/personal). Bind via `static PARTS = {...}`.
3. `_prepareContext(options)`: assemble a context object with computed fields the template expects.
4. Drag/drop:
   - Items dropped on the sheet route to the right collection.
   - "Race" item — only one allowed; dropping a second replaces the first.
5. Inline edits use `data-edit` / `name="system.x.y"` form bindings; remember v2 form validation strips nested item data, so item edits go through `Item#update` paths rather than the actor form.
6. Item sheets: build a thin `ItemSheetV2` per subtype (or one generic with subtype-specific partials).
7. NPC sheet: a stripped variant that reuses Character partials.
8. Creature sheet: a single page mirroring the "Designing Your Own Creature" schema (attack/defense/specials/goal pickers).

### Acceptance
- Editing any visible field on the character sheet persists after a refresh.
- Adding a Weapon item shows up in the Weapons section with damage and range columns populated.
- Switching the Race item updates ability modifiers in the header (driven by Phase 1 derivation, not the sheet).
- The sheet renders cleanly at 1280×800 and 1920×1080.

---

## Phase 3 — Combat and dice

**Goal:** The five Basic weapons can be fired from the sheet, producing rules-correct chat cards and applying damage.

### Tasks
1. `module/dice/percentile.mjs`:
   - `rollToHit({ dexterity, range, isMoving, hasCover, autoHitFloor = 5 })` returns a `Roll` instance.
   - Output formula example: `1d100cs<=@chance` with operands surfaced in flavor.
   - Auto-hit on roll 01–05 regardless of modifiers.
2. `module/dice/damage.mjs` — wraps damage formulas (`1d10`, `2d10`, weapon-specific) and emits a chat card with an "Apply to Selected" button.
3. `module/system/range.mjs` — pure function `rangeBand(distanceInSquares, weapon) → { band, modifier }` driven by data on the weapon item (no hard-coded weapons).
4. Token-distance helper: `getTargetingContext(attackerToken, targetToken)` returns `{ squares, hasCover, attackerMoving }` using the v14 distance API.
5. Attack flow:
   - Player clicks "Attack" on a weapon row.
   - Dialog opens (ApplicationV2) showing computed chance with toggleable modifiers.
   - Roll is made; chat card has Damage button.
   - Damage button rolls weapon damage and offers "Apply to Targets".
6. Apply damage: subtract from `actor.system.stamina.value`. If ≤0, set `unconscious` flag and add an Active Effect.
7. Grenade bounce: when a doze grenade misses, prompt for a `1d10` bounce roll using the rules' diagram (data table per "throw direction").

### Acceptance
- All five weapons fire from the sheet and produce correct damage rolls.
- Modifier breakdown on the chat card matches the example in the rules ("Eusyl is shooting a gyrojet pistol at a target eight squares away…").
- Auto-hit on 01–05 fires regardless of negative chance to hit.
- Cover (`-10`), running/skimmer (`-10`), range modifiers all stack correctly.
- Doze grenade miss prompts a bounce direction and lands in the resulting square.

---

## Phase 4 — Compendium content (Basic)

**Goal:** A new world has all Basic-rule races, weapons, equipment, sample NPCs, and the hydra creature available out of the box.

### Tasks
1. Stand up the LevelDB pack pipeline using `foundryvtt-cli`:
   - Source: `packs-source/*.yaml` (one file per entry, or one per pack).
   - Build: `fvtt package pack -n <pack> --in packs-source/<pack> --out packs/<pack>`.
   - Add npm scripts: `pack`, `unpack`, `build`.
2. Create packs:
   - `races` (4 entries — see `COMPENDIUM-CONTENT.md`)
   - `weapons` (5 entries)
   - `equipment` (Standard Equipment Pack contents)
   - `consumables` (Stimdose, Staydose)
   - `ammo` (clips and powerpacks)
   - `vehicles` (Skimmer)
   - `npcs` (the four PGC raiders from Adventure 1)
   - `creatures` (Hydra preset; Funnel Worm, Sandshark, Winged Ripper from desert sample)
3. Author each entry in YAML matching `DATA-MODEL.md`; keep a script to round-trip extract → edit → recompile.
4. Standard Equipment Pack: ship as a Roll Table that auto-creates the items, OR as a single "kit" gear item that splits into its parts on drag-to-actor (preferred — simpler).

### Acceptance
- Opening any of the bundled packs in a fresh world shows the listed contents.
- Dragging the "Yazirian" race onto a new character applies STR/STA −10, INT/LOG +5, DEX/RS +5, walking 2, running 6.
- Adventure 1 can be played using only the bundled NPCs and weapons.

---

## Phase 5 — Polish, effects, healing, money

**Goal:** Time-bounded effects, healing flows, and economy work without manual GM bookkeeping.

### Tasks
1. Active Effects:
   - Doze grenade hit → 1-hour `unconscious` effect with `system.flags.disabled = true` overlay.
   - Stimdose → `+10 stamina.value` for 3 hours, then expires; on expiry, restore baseline (cannot exceed `stamina.max`).
   - Staydose → `stabilized` flag for 24 hours that keeps a ≤0 actor alive.
2. Hospital macro / dialog: input "credits to spend → STA points restored" (1 Cr per point).
3. Credits ledger: a small log on the character sheet (date, delta, reason).
4. Settings:
   - `rulesEdition` (`"basic"` | `"expanded"` — Expanded grayed out for now)
   - `automateAmmo` (boolean)
   - `automateActiveEffects` (boolean)
   - `defaultGridUnits` (`"m"` | `"squares"`)
5. Lighting/vision presets for Yazirian sensitivity (informational; not auto-applied unless requested).
6. Char-gen wizard: a small ApplicationV2 dialog that walks through the eight rules-book steps.

### Acceptance
- Dropping a doze grenade Active Effect and advancing world time by 1 hour clears it.
- A Stimdose toggle adds 10 STA, persists for 3 hours of game time, then auto-removes.
- Adventure 1 can be GM'd end-to-end using only the system (no spreadsheet).

---

## Phase 6 — Expanded rules layer (designed now, built later)

**Goal:** When you turn on `rulesEdition = "expanded"`, the system surfaces additional fields and behaviors without breaking existing characters. The schema patches in `EXPANDED-NOTES.md` are already in Phase 1, so this phase is mostly behavior, content, and UI.

### Phase 6a — Skills + advancement
1. Subskill formula resolver (`30 + 10*level - target.level`).
2. XP earn/spend ledger and chargen wizard PSA + 2-skill picker.
3. Skill cost table from `CONFIG.SF.skillCosts.perPSA`.
4. Weapon-skill bonuses fold into the to-hit pipeline.
5. Compendium content: 13 PSA skills with subskills authored.

### Phase 6b — Trained abilities
1. `trainedAbility` items for Lie Detection, Comprehension, Battle Rage.
2. Roll macros and Active Effect triggers (`yazirian-battle-rage`).
3. Race items reference each via `racialAbilities[].trainedAbilityRef`.

### Phase 6c — Expanded combat polish
1. Cover enum (already in schema) wired into to-hit dialog.
2. Bursts (5d10 / +1d10 split among up to 5 targets).
3. Careful Aim (+15), dodging (-20) toggles.
4. Heavy weapons skill-level penalty.
5. Stunned / anesthetic Active Effects.
6. Auto-miss on 96–00.

### Phase 6d — Defenses, screens, power
1. `screen` items with SEU draw.
2. `powerSource` items linked from weapons/screens.
3. Variable-setting laser dial UI.
4. Damage-type vs defense-type resolution.

### Phase 6e — Expanded vehicles
1. Acceleration/deceleration/turn-speed enforcement (or at least surfaced as warnings).
2. Vehicle damage tables (ground vs flying) wired up.
3. Crash injury macro.

### Phase 6f — Computers and robots
1. `computer` and `program` item content.
2. Computer Skill subskill UI.
3. `robot` actor sheet with Mission/Functions editor.
4. Malfunction Table.

### Phase 7+ (post-Expanded)
1. Starships and space combat (separate volume).
2. Planet/system generators (RollTables in a `generators` pack).

---

## Suggested order of attack (the "what should I work on first" answer)

1. **Phase 0** (1–2 sessions): manifest, repo, sheet shell loads.
2. **Phase 1** (3–5 sessions): all DataModels with `prepareDerivedData`. **This is the highest-leverage step.** Get it right and everything downstream is easier.
3. **Phase 2** (3–5 sessions): wire the existing sheet shell to the data model. Iterate on UX.
4. **Phase 3** (4–8 sessions): combat and dice. Treat as a separate mini-project.
5. **Phase 4** (2–4 sessions): compendium content authoring once the schema is locked.
6. **Phase 5** (3–5 sessions): Active Effects and polish.
7. **Phase 6**: open-ended.

If you want a single thing to do **today**, it is Phase 0 + the schema headers in Phase 1 — the manifest and the empty `TypeDataModel` files. Everything else builds on that floor.

---

## Phase 7 - Knight Hawks

1. catalog Knight Hawks rules when ready
