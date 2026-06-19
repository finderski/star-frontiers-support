# Star Frontiers — FoundryVTT System Development Plan

A scaffold for building a FoundryVTT v14 system implementing the **Star Frontiers: Alpha Dawn** Basic rules first, with hooks for the Expanded rules later.

## What's in this folder

| File | Purpose |
|---|---|
| `README.md` | This index. |
| `PLAN.md` | Master plan: scope, principles, success criteria, sequencing rationale. |
| `PHASES.md` | Phased roadmap (Phase 0 → Phase 6) with concrete task breakdowns and definitions of done. |
| `DATA-MODEL.md` | Detailed `TypeDataModel` schemas for every Actor and Item subtype, drawn from the Basic rules **with Expanded-rules hooks baked in** (`[B]`, `[X]`, `[B+X]` markers). |
| `EXPANDED-NOTES.md` | Catalog of every Expanded mechanic, classified `(a)` schema-affecting now, `(b)` config-only, or `(c)` deferred to Phase 6+. |
| `COMPENDIUM-CONTENT.md` | Content backlog: every Race, Skill (placeholder for Expanded), Weapon, Equipment, Currency, NPC, Creature, etc., with the data needed to author each compendium entry. |
| `FOUNDRY-V14-NOTES.md` | v14 architecture notes: ApplicationV2, DataModels, system.json shape, packs (LevelDB), CLI, dice/rolls. |
| `BACKLOG.md` | Cross-phase backlog of features, polish items, and deferred decisions. |

## How to use this scaffold

1. Read `PLAN.md` to confirm scope and ordering.
2. Work through `PHASES.md` top-to-bottom; each phase ends in a runnable, testable system.
3. Treat `DATA-MODEL.md` as the source of truth when building `TypeDataModel` classes.
4. Treat `COMPENDIUM-CONTENT.md` as the authoring backlog once the data model is stable.
5. Park anything that's "nice to have" or unresolved in `BACKLOG.md`.

## Assumptions (please confirm/correct)

- You already have a character sheet shell (HTML/Handlebars + ApplicationV2 ActorSheetV2) that this plan will hook data into.
- Target Foundry version: **v14** (using `TypeDataModel` rather than legacy `template.json` field initialization).
- Initial scope: **Alpha Dawn Basic Rules**. Expanded rules come after.
- License/IP: Star Frontiers content was released by WotC under a non-commercial fan use policy; this plan assumes a **non-commercial, GitHub-hosted** system. No core rule text, art, or trademarks are bundled — only mechanical data and original prose.
