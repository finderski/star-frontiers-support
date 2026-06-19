# Backlog

Cross-phase items that aren't on the critical path but should not be lost. Pull from here when a phase is "done early" or when polishing.

## Open questions

- [ ] Confirm Foundry version target (v14 assumed). If supporting v13 also, lock the legacy `template.json` shape too.
- [ ] Confirm system id (`star-frontiers`) and final title.
- [ ] Confirm license posture (suggested: MIT for code, CC-BY-NC for original prose).
- [ ] Decide whether the existing sheet shell is ApplicationV1 or V2; if V1, schedule a port in Phase 2.
- [ ] Solo/duet "Reader" mode — is it worth shipping a programmed-adventure reader UI?
- [ ] Grid units: 5 m squares (rules-faithful) vs 1 m squares with multipliers (modern-VTT-friendly)?
- [ ] Active Effects UX: the doze grenade in Basic uses "1 hour" — convert to game-time or real-time?

## Quality / Engineering

- [ ] CI: lint + test on push (GitHub Actions). Tests around `prepareDerivedData` and the to-hit pipeline.
- [ ] esbuild watch script for dev (`npm run dev`).
- [ ] Foundry release packaging script (`zip` of `dist/` + `system.json`).
- [ ] Generate API docs from JSDoc comments.
- [ ] `JSON Schema` export of every DataModel for editor tooling and content authors.

## UX / Sheet

- [ ] Combat tracker integration: post-roll "Apply damage to selected" buttons.
- [ ] "Range from selected token" pre-fill in the to-hit dialog (uses v14 distance API).
- [ ] Char-gen wizard (8 steps from the rules).
- [ ] Inline help tooltips quoting the rules section number.
- [ ] Compact "minimal" mode for the sheet (one-page summary).
- [ ] Token HUD shortcut for "Use Stimdose".

## Content

- [ ] Pre-built actors for Adventure 1's reader-side opponents.
- [ ] Adventure 2 hydra prefab and zoo handler NPC.
- [ ] Generic NPC stat block journal entry library (cop, technician, shopkeeper).
- [ ] Reference Roll Tables for "Shop Owner Loans You a Gun" Personality check (Adventure 2).
- [ ] Sample world: Port Loren scene (custom map asset) with monorail terminals as macros.

## Mechanics polish

- [ ] Initiative implementation: highest-IM-rolls-1d10 model from the rules, not Foundry default. Implement a custom Combat class or `Combatant#getInitiativeRoll`.
- [ ] Side-based initiative (PCs vs NPCs) rather than per-actor.
- [ ] "Damage applied at end of turn" rule from the tied-initiative case.
- [ ] Grenade scatter: implement the rotated 1d10 bounce diagrams as data and apply correctly per throw direction.
- [ ] Hospital macro (1 Cr/STA point).
- [ ] Stimdose pharmacology rule (lose 10 STA after 3 h + 24 h enforced rest).

## Active Effects to author

- [ ] `unconscious-doze` (1 h)
- [ ] `unconscious-wounds` (until cleared)
- [ ] `stim-window` (3 h, +10 STA)
- [ ] `stabilized` (24 h)
- [ ] `cover` (situational, manual toggle)
- [ ] `running` (situational, manual toggle)

## Expanded rules (Phase 6+) — refined after Expanded PDF review

### 6a Skills & advancement
- [ ] Subskill formula resolver (`30 + 10*level - target.level`).
- [ ] XP ledger and chargen PSA picker.
- [ ] 13 PSA skills authored with subskills.
- [ ] NPC wages and "Skilled NPC Availability" macros.

### 6b Trained abilities
- [ ] Lie Detection (Dralasite), Comprehension (Vrusk), Battle Rage (Yazirian) as `trainedAbility` items.
- [ ] Roll-and-trigger Active Effects (`yazirian-battle-rage` etc).
- [ ] Yazirian gliding gravity table macro.
- [ ] Yazirian light sensitivity scene flag.
- [ ] Dralasite limb manager UI.
- [ ] Sathar LDR ≥ PER+20 validation.

### 6c Combat additions
- [ ] Cover enum wired (none/soft/hard).
- [ ] Burst-fire damage splitter (5d10 / +1d10).
- [ ] Careful Aim (+15) / Dodging (-20) toggles.
- [ ] Heavy weapon untrained penalty.
- [ ] Auto-miss on 96–00.
- [ ] Anesthetic 5h Active Effect.
- [ ] Stunned Active Effect (sonic stunner / electrostunner).
- [ ] Two-weapon penalty.
- [ ] Wrong-hand penalty (waived for Vrusk).
- [ ] Telescopic-sight range-band shift.
- [ ] Target size (tiny/small/medium/large/giant) modifier.

### 6d Defenses, screens, power
- [ ] `screen` items: albedo, inertia, gauss, sonic, chameleon.
- [ ] `armor` items: skeinsuit and friends with typed reductions.
- [ ] `powerSource` items: powerclips, beltpacks, powerpacks, parabatteries T1–T4.
- [ ] Variable-setting laser/sonic damage dial UI.
- [ ] Damage-type vs defense-type pipeline.
- [ ] Mutual-exclusion enforcement: only one screen active.

### 6e Vehicles
- [ ] Expanded movement: accel, decel, top speed, turn speed enforced (or warned).
- [ ] Pivot, skid turn, slip, stunt actions.
- [ ] Vehicle damage table (ground).
- [ ] Vehicle damage table (flying).
- [ ] Crash injury macro.
- [ ] Glijet flight rules.
- [ ] Jetcopter/aircar tactical movement.

### Vehicle integration (Phase 4 + ongoing — partial in 6e)
- [ ] **Vehicle actor sheet shell** with positions panel and weapon mounts panel (Phase 4).
- [ ] **Seating flow:** drag a token onto a position card; `vehicle.seatActor()`/`unseat()` API; `starFrontiers.actorSeated` hook.
- [ ] **Required-position immobility:** flag vehicle as inoperable when a `required: true` position is empty.
- [ ] **Mounted-weapon firing:** `attackFlow` accepts `operator` + `platform` + `weaponSnapshot`; reuses the same code path as handheld weapons.
- [ ] **Mount ammo tracking** independent of operator inventory.
- [ ] **Arc check** utility — does target fall within `mount.arc` from vehicle facing?
- [ ] **Driver dashboard actions:** set speed, accel/decel, turn, special maneuvers, emergency stop, RS check helpers.
- [ ] **Operate Machinery skill check** for the driver position (Technician).
- [ ] **Vehicle-mounted heavy-weapon penalty** for untrained gunners.
- [ ] **Crash damage propagation** to all `position.occupantActorId`s (uses character damage pipeline so skeinsuit/inertia screen reductions apply).
- [ ] **Mount status states** (operational / damaged / destroyed / jammed) wired to the Vehicle Damage Table.
- [ ] **Weapon-mount snapshot refresh** button — re-pull stats from the source weapon item.
- [ ] **Validation warnings** for position/mount drift (link drift, skill mismatch).
- [ ] **Compendium pack `weapon-mounts`** for canonical vehicle mounts (forward laser turret, ventral missile pod, etc.) authored as starter `weaponMounts` snippets.

### 6f Computers & robots
- [ ] `computer` items with function-point budget.
- [ ] 14 program types as `program` items.
- [ ] Computer Skill subskill UI: Operate, Defeat Security, Bypass, Display, Manipulate, Interface, Repair, Write Program.
- [ ] Computer Security overrides.
- [ ] `robot` actor sheet with Mission and Functions editor.
- [ ] Robotics subskills: Identify, Add Equipment, Repair, Activate/Deactivate, Remove Lock, List/Alter Functions, Alter Mission.
- [ ] Robot Malfunction Table macro.

### 6g World content
- [ ] Toolkit `gear` items (techkit, robcomkit, medkit, envirokit) with their inventories.
- [ ] Racial Reaction Modifiers macro (5×5 matrix).
- [ ] Falling/jumping/swimming/holding-breath utility macros.
- [ ] Gravity scaling utilities.

## Phase 7+ (truly out-of-scope until Expanded ships)

- [ ] Starship combat.
- [ ] Knight Hawks rules (separate volume).
- [ ] World/system generation tables.

## Risks

- [ ] **License risk:** ensure no rule text/art is bundled. Ship original-language descriptions.
- [ ] **Schema churn:** every new field after v0.1 needs a migration. Bake the migration scaffold in Phase 5.
- [ ] **Foundry breakage between v14 minor releases:** subscribe to the release notes; pin `verified` carefully.
- [ ] **Volunteer time:** Phases 1 and 3 are the highest-effort; consider getting a contributor onboarded before starting Phase 3.

## Nice-to-haves (low priority)

- [ ] Starship deck plan support.
- [ ] Voice chat ping for "out of ammo" event.
- [ ] Token portrait generator using race-themed silhouettes (CC0 art only).
- [ ] PWA-style offline reference document for Adventure 1 included as a Journal.
- [ ] Localization to one additional language as a proof of i18n.
