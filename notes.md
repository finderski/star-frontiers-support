# Version Management for FVTT
1. Update system.json with updated version
2. Update system.json with updated version zip URL
3. Stage -> Commit -> Sync with Github
4. In terminal: ```git tag v<version number>```
5. In terminal: ```git push origin v<version number>```

# Item Importer Script JSON Format Requirement:
{
  "name": "Laser Pistol",
  "type": "weapon",
  "img": "icons/svg/item-bag.svg",
  "system": {
    "description": "<p>Standard beam weapon.</p>",
    "carryState": "carried",
    "quantity": 1,
    "weaponType": "beam",
    "weaponSkillKey": "beam",
    "damageFormula": "1d10",
    "damageType": "albedo",
    "rangeBands": {
      "pointBlank": { "min": 0, "max": 5, "damageFormula": "" },
      "short": { "min": 6, "max": 20, "damageFormula": "" },
      "medium": { "min": 21, "max": 50, "damageFormula": "" },
      "long": { "min": 51, "max": 100, "damageFormula": "" },
      "extreme": { "min": 101, "max": 200, "damageFormula": "" }
    },
    "ammo": {
      "uses": "seu",
      "capacity": 20,
      "consumed": 0,
      "clipItem": "",
      "seuPerShot": 1,
      "variableSetting": {
        "min": 1,
        "max": 10,
        "current": 1
      }
    },
    "cost": 600,
    "mass": 1,
    "twoHanded": false,
    "mechanics": {
      "isHeavy": false,
      "rateOfFire": 2,
      "burst": {
        "available": false,
        "dice": "",
        "perAdditional": "",
        "maxTargets": 0,
        "areaWidth": 0
      },
      "accessories": [],
      "defenseTypes": []
    }
  }
}

## Multi-item import JSON format
{
  "items": [
    {
      "name": "Laser Pistol",
      "type": "weapon",
      "system": {}
    },
    {
      "name": "Powerclip",
      "type": "ammo",
      "system": {}
    }
  ]
}

# Character Sheet
* ~~The generate button should be right-aligned and the Player's Name field can be longer.~~
* ~~The Generate Stats button should roll dice and output the info to the Chat, the info should include what was rolled and what the result is (e.g. STR/STA (91) => 60)~~

## Medical Record Section
* ~~Let's move the ```<textarea>``` under the "Other Injuries" label so you don't get weird text higher than the label.~~

## Weapons Section 
* Need to double-check the rules on Current Stamina - if someone needs to roll STA, is it based on the current values or the maximum value?
* ~~Need an Attack Button that rolls the linked skill and provides a button to roll damage. This can be the Weapon Name field, since the field isn't editable, just have the name of the weapon be the button.~~
* Need to incorporate Rate of Fire for Expanded rules.
* Need to fix the Ammo/Ammo used fields
* See if we can incorporate targeting a token and have that autocalculate the distance and the appropriate penatlies so we don't need the pop-up to ask it
* Distance penalties are always the same, we don't need to have them input on every weapon - if the weapon is ranged, the penalties are known.

# Races 
* Should be able to click the icon in the upper-right corner of the sheet to change the icon (probably needed for all sheets)
* Displays "Key" under the Name field.
* Don't need a Name and a Race field - they are essentially the same.
* Race Data - while the fields are the separate for the Expanded rules, we should auto populate the linked field if it's empty (e.g. STR is filled with 10, STA should populate with 10 if it's empty), but should be allowed to be overridden manually.
* Walking and Running should display m for the number of meters they can Walk/Run and km for the number of kilometers they can travel hourly.
* Hourly should be hidden if Rules Edition is Basic



# Racial Abilities (Expanded Rules)

## Architecture decision
Races have two distinct categories of extras beyond stat modifiers:

1. **Stat-modifying choices** (e.g. Human +5 to one ability of choice) → Active Effect on the actor,
   ADD mode on `system.abilities.*.value`. Resolved via dialog prompt at race-drop time (ask which
   ability), then create the AE directly on the character.

2. **Special racial abilities** (e.g. Dralasite Elasticity, Lie Detection; Yazirian gliding etc.) →
   `trainedAbility` items. These already have `baseChance`, `currentChance`, and `cap` fields.

## Delivery mechanism
The race item stores a list of compendium UUID references (`system.racialAbilities: []`). When the
race is dropped on a character, the drop handler resolves each UUID, copies those `trainedAbility`
items onto the actor, and runs the choice dialog for any stat-modifier choices. This means the race
item in the compendium is self-contained — no manual dragging of ability items required.

This is the same reference pattern used by weapon→ammo linking (`system.ammo.clipItem` stores a UUID
or item ID; the ammo item is not embedded, just pointed to).

## Compendium layout
```
Races/                        ← race items (carry racialAbilities UUID list)
  Human, Dralasite, Vrusk, Yazirian

Racial Abilities/             ← trainedAbility items
  Dralasite - Elasticity
  Dralasite - Lie Detection
  Yazirian - Gliding (future)
  ...
```
Humans have no compendium racial ability items — their +5 choice is resolved by dialog at drop time.


# Things to Consider
* A party sheet so the GM can drop the entire party onto the sheet and get the most necessary stats, but also provides an initiative button in case the more basic style of initiative is used, where's initiative for the side, not for the individual characters.