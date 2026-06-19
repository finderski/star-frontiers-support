# FoundryVTT v14 Architecture Notes

The bits of v14 that matter for this system, distilled. Keep this file open while building Phases 0–3.

---

## 1. System manifest (`system.json`)

- Required keys: `id`, `title`, `version`, `compatibility`, `esmodules` (or `scripts`).
- v14: declare document subtypes inside `documentTypes` instead of relying on `template.json` field initialization.
- The legacy `template.json` field-init shape is in its **deprecation period in v14**. Subtype schemas should be defined via `TypeDataModel`. You can still ship a `template.json` containing only `{ "Actor": { "types": [...] }, "Item": { "types": [...] } }` for back-compat with v13, but the canonical fields live in code.
- Pack declarations: `name`, `label`, `type` (Actor | Item | JournalEntry | RollTable | Cards | Macro | Playlist | Scene), and `system` (your system id).
- Grid: `grid: { distance: 5, units: "m" }` (preferred) — Star Frontiers uses 5-meter squares verbatim.

---

## 2. DataModels (the most important v14 change)

Use `foundry.abstract.TypeDataModel` for each subtype.

```js
// module/data/item/weapon.mjs
const { fields } = foundry.data;

export class WeaponData extends foundry.abstract.TypeDataModel {
  static defineSchema() {
    return {
      description: new fields.HTMLField({ required: false, blank: true }),
      weaponType: new fields.StringField({
        required: true,
        choices: ["pistol", "rifle", "grenade", "melee"],
        initial: "pistol"
      }),
      damageFormula: new fields.StringField({ required: false, blank: true, initial: "1d10" }),
      rangeBands: new fields.SchemaField({
        pb:      this.#band({ minNullable: true }),
        short:   this.#band(),
        medium:  this.#band(),
        long:    this.#band(),
        extreme: this.#band()
      }),
      ammo: new fields.SchemaField({
        uses:     new fields.StringField({ choices: ["clip", "powerpack", "none"], initial: "none" }),
        capacity: new fields.NumberField({ integer: true, min: 0, initial: 0 }),
        consumed: new fields.NumberField({ integer: true, min: 0, initial: 0 }),
        clipItem: new fields.StringField({ required: false, blank: true })
      }),
      cost:        new fields.NumberField({ integer: true, min: 0, initial: 0 }),
      twoHanded:   new fields.BooleanField({ initial: false }),
      mechanics: new fields.SchemaField({
        tags:           new fields.SetField(new fields.StringField()),
        onHitEffectIds: new fields.ArrayField(new fields.StringField())
      }),
      rulesEdition: new fields.StringField({ choices: ["basic", "expanded"], initial: "basic" })
    };
  }

  static #band({ minNullable = false } = {}) {
    return new fields.SchemaField({
      min: new fields.NumberField({ integer: true, nullable: minNullable, initial: minNullable ? null : 0 }),
      max: new fields.NumberField({ integer: true, nullable: true, initial: null }),
      mod: new fields.NumberField({ integer: true, initial: 0 })
    });
  }

  prepareDerivedData() {
    // example: clamp consumed
    this.ammo.consumed = Math.max(0, Math.min(this.ammo.consumed, this.ammo.capacity));
  }
}
```

Register in `init`:

```js
Hooks.once("init", () => {
  CONFIG.Item.dataModels.weapon = sf.data.WeaponData;
});
```

> Tip: `prepareBaseData` runs before parent prep; `prepareDerivedData` runs after. Use `prepareDerivedData` for anything that depends on parent (Actor) state.

---

## 3. ApplicationV2 + ActorSheetV2

- `foundry.applications.api.ApplicationV2` is the new base class for windows.
- `foundry.applications.sheets.ActorSheetV2` provides actor-specific drag/drop (`.draggable`), permission checks, item dragging, sorting, document drop.
- Mix in `HandlebarsApplicationMixin` for Handlebars rendering. Templates load on `_preRender`, not `_preFirstRender`.
- ApplicationV2 form validation strips nested item data, so **edits to embedded items must go through `Item#update` paths**, not the actor form pipeline.

Skeleton:

```js
const { HandlebarsApplicationMixin } = foundry.applications.api;
const { ActorSheetV2 } = foundry.applications.sheets;

export class CharacterSheet extends HandlebarsApplicationMixin(ActorSheetV2) {
  static DEFAULT_OPTIONS = {
    classes: ["star-frontiers", "sheet", "character"],
    position: { width: 720, height: 800 },
    actions: { roll: this.#onRoll, attack: this.#onAttack },
    form: { submitOnChange: true, closeOnSubmit: false }
  };

  static PARTS = {
    header:    { template: "systems/star-frontiers/templates/actor/parts/header.hbs" },
    abilities: { template: "systems/star-frontiers/templates/actor/parts/abilities.hbs" },
    weapons:   { template: "systems/star-frontiers/templates/actor/parts/weapons.hbs" },
    defenses:  { template: "systems/star-frontiers/templates/actor/parts/defenses.hbs" },
    equipment: { template: "systems/star-frontiers/templates/actor/parts/equipment.hbs" },
    skills:    { template: "systems/star-frontiers/templates/actor/parts/skills.hbs" },
    personal:  { template: "systems/star-frontiers/templates/actor/parts/personal.hbs" }
  };

  async _prepareContext(options) {
    const ctx = await super._prepareContext(options);
    ctx.actor = this.document;
    ctx.system = this.document.system;
    ctx.weapons = this.document.items.filter(i => i.type === "weapon");
    ctx.race = this.document.items.find(i => i.type === "race");
    return ctx;
  }

  static async #onAttack(event, target) {
    const itemId = target.dataset.itemId;
    const weapon = this.document.items.get(itemId);
    return sf.combat.attackFlow({ actor: this.document, weapon });
  }
}
```

Register sheet in `init`:

```js
Actors.unregisterSheet("core", foundry.applications.sheets.ActorSheetV2);
Actors.registerSheet("star-frontiers", CharacterSheet, { types: ["character"], makeDefault: true });
```

---

## 4. Combat context composition (operator vs chassis)

Star Frontiers needs the same to-hit pipeline to handle two cases:

1. **Personal weapon:** a character fires a weapon they own. The operator and the "platform" are the same actor.
2. **Mounted weapon:** a character seated in a vehicle position fires a vehicle-mounted weapon. The operator (character) and the platform (vehicle) are different actors.

To avoid two parallel implementations, the combat module accepts a `ContextSource` shape and composes inputs from whichever sources the caller supplies:

```js
// module/combat/context.mjs
export function buildAttackContext({ operator, weaponSnapshot, platform = null, target, skillKey, mountModifiers = {} }) {
  const ctx = {
    chance: 0,
    breakdown: []   // {source, label, delta} entries — surfaced on the chat card
  };

  // Operator contributions
  ctx.chance += halfOrFull(operator.system.abilities.dex.value);
  ctx.breakdown.push({ source: "operator", label: "DEX base", delta: ... });

  const skillLevel = operator.items
    .filter(i => i.type === "skill" && i.system.weaponSkillKey === skillKey)
    .reduce((max, s) => Math.max(max, s.system.level), 0);
  ctx.chance += skillLevel * 10;

  if (operator.system.derived.isWounded) ctx.chance -= 10;
  // ... etc

  // Platform (vehicle) contributions
  if (platform?.type === "vehicle") {
    if (platform.system.speed > 0)        ctx.chance -= 10;
    if (platform.system.speed > 150)      ctx.chance -= 10;   // -20 total in Expanded
    if (mountModifiers.arcPenalty)        ctx.chance += mountModifiers.arcPenalty;
  }

  // Target contributions (range, cover, size, prone) handled elsewhere
  return ctx;
}
```

The vehicle dashboard's "Fire" handler builds:

```js
sf.combat.attackFlow({
  operator: positionOccupant,
  platform: vehicleActor,
  weaponSnapshot: mount.weaponSnapshot,
  skillKey: mount.requiresSkill,
  mountModifiers: { arcPenalty: arcCheck(mount.arc, target) },
  ammoSink: mount,         // decrement happens against the mount, not the operator
  target: targetToken
});
```

A handheld attack just omits `platform` and `mountModifiers`. **Same code path either way** — the difference is which documents contribute.

This is the architectural reason the vehicle actor stores a `template` snapshot of static stats and a list of `weaponMounts` with `weaponSnapshot` blobs: the combat module reads from documents but never mutates them, so passing a snapshot is equivalent to passing a live item.

---

## 5. Roll API

- `foundry.dice.Roll` is the entry point. `await new Roll("1d100", data).evaluate()`.
- Percentile: `1d100` (or the legacy `d%` shorthand). Check `<= chance` for a hit.
- Auto-hit on 01–05: do the comparison after the roll, not as part of the formula, so it's transparent in the chat card.

```js
async function rollToHit({ actor, weapon, dexterity, rangeMod, movingMod, coverMod }) {
  const chance = dexterity + rangeMod + movingMod + coverMod;
  const roll = await new Roll("1d100").evaluate();
  const r = roll.total;
  const hit = (r <= 5) || (r <= chance);
  await roll.toMessage({
    speaker: ChatMessage.getSpeaker({ actor }),
    flavor: `${weapon.name} — chance ${chance}% (DEX ${dexterity} ${signed(rangeMod)} range ${signed(movingMod)} move ${signed(coverMod)} cover)`
  });
  return { roll, hit, chance };
}
```

---

## 6. Active Effects

- v14 supports duration in seconds, rounds, and turns. Use **seconds** for hour-long effects (Stimdose 3 h, Doze 1 h, Staydose 24 h) and the world clock for ticking.
- An Active Effect changes a path (e.g., `system.stamina.temp`) by a numeric amount.
- For Stimdose:

  ```js
  const effect = await actor.createEmbeddedDocuments("ActiveEffect", [{
    name: "Stimdose",
    icon: "icons/svg/stoned.svg",
    duration: { seconds: 3 * 60 * 60 },
    changes: [{ key: "system.stamina.temp", mode: 2 /* ADD */, value: 10 }],
    flags: { starFrontiers: { kind: "stim-window" } }
  }]);
  ```

- The system should expose a "Toggle Effect" macro and a sheet button to apply preset effects.

---

## 7. Compendium packs (LevelDB)

- v11+ packs are LevelDB by default.
- The official `foundryvtt-cli` (`npm i -g @foundryvtt/foundryvtt-cli`) is the supported way to:
  - `fvtt package unpack` an existing pack into source files.
  - `fvtt package pack` a folder of source files into a `.db` LevelDB pack.
- Source format options: JSON or YAML — YAML is recommended for hand-authoring (multiline strings, comments).
- Add npm scripts:

  ```json
  {
    "scripts": {
      "pack":   "node ./tools/pack-all.mjs",
      "unpack": "node ./tools/unpack-all.mjs",
      "build":  "esbuild module/star-frontiers.mjs --bundle --outdir=dist && npm run pack"
    }
  }
  ```

---

## 8. Token / grid

- Set `system.json` grid `distance: 5, units: "m"`.
- For Skimmers and Monorails, drive movement via tile/region or by constraining token movement on the road squares programmatically. A simple v0 approach: drop a "Skimmer" token on the road, owners drag it, the system doesn't enforce road-only movement (left for GM).
- Token bar attribute: `system.stamina.value` / `system.stamina.max`. Set `primaryTokenAttribute: "stamina"` in the manifest.

---

## 9. Logging, namespaces, and globals

- Reserve a single global for system internals: `globalThis.sf = { data, dice, combat, util }` populated in `init`.
- Use the `CONFIG.SF` object for tunables that compendium content needs to read (e.g., race tables, range modifier table).

```js
CONFIG.SF = {
  rangeMods: { pb: 0, short: -10, medium: -20, long: -40, extreme: -80 },
  raceMovement: {
    human:     { walking: 2, running: 6 },
    dralasite: { walking: 1, running: 4 },
    vrusk:     { walking: 3, running: 7 },
    yazirian:  { walking: 2, running: 6 }
  }
};
```

---

## 10. Migrations

Even in Basic, expect to add fields. Pattern:

```js
// module/migrations/index.mjs
export const MIGRATIONS = {
  "0.2.0": migrateTo020,   // adds combatProfile
  "0.3.0": migrateTo030,   // adds ledger
};

Hooks.once("ready", async () => {
  if (!game.user.isGM) return;
  const last = game.settings.get("star-frontiers", "lastMigration");
  for (const [v, fn] of Object.entries(MIGRATIONS)) {
    if (foundry.utils.isNewerVersion(v, last)) await fn();
  }
});
```

Register a `lastMigration` world setting in `init`.

---

## 11. v14 deprecation watch list

Track these for the project's lifetime:

- `template.json` field initialization — deprecated; switch fully to DataModels.
- Old `Application` (v1) class — keep new sheets on V2.
- The `roll.evaluate({ async: true })` pattern — `evaluate()` is async by default.
- `socket: true` only if you actually open a socket; v14 may warn for unused sockets.

---

## 12. Useful repositories to read

- `asacolips-projects/boilerplate` — the canonical "minimum viable system" reference.
- `foundryvtt/dnd5e` — a polished, large-scale system using v14 idioms; good for migration patterns.
- `foundryvtt-starfinder/foundryvtt-starfinder` — close-genre cousin (Starfinder PF2-flavored, not Alpha Dawn) with combat modifier UX worth borrowing.
- `foundryvtt/foundryvtt-cli` — official CLI for pack management.
