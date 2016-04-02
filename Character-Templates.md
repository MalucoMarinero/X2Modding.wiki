Character Templates define the behaviour for every mobile unit in the Tactical Layer of XCOM 2. By modifying or creating new Character Templates, you glue together all the various elements that make up a Unit, into something that can be spawned on the Battlefield.

# X2Character_DefaultCharacters.uc

This file defines all the default characters that come as part of XCOM2. The CreateTemplates function is meant to return an array, which will contain all the created CharacterTemplates (which are instances of X2CharacterTemplate).

# Starting a Character Template

```
static function X2CharacterTemplate CreateTemplate_YourFlashCharacter()
{
    local X2CharacterTemplate CharTemplate;
    local LootReference Loot;

    // Get the base of your Character Template created, the name needs to be unique.
    `CREATE_X2CHARACTER_TEMPLATE(CharTemplate, 'YourFlashCharacter');

    // Configure your character template here.

    return CharTemplate;
}
```

# Customizing the Template

The Character Template has lots of options, which determine everything about the Character, what Meshes and Animations it uses, the size, movement options, and so on. To change the options, just set the variables to what they need to be once you've created your X2CharacterTemplate.

## Mobility Options

```
// Unit size determines how large a square the unit covers. Gatekeepers, for example, have
// a unit size of 2.
CharTemplate.UnitSize = 1;

// Traversal Rules determine what pathing options the character has
CharTemplate.bCanUse_eTraversal_Normal = true;
CharTemplate.bCanUse_eTraversal_ClimbOver = true;
CharTemplate.bCanUse_eTraversal_ClimbOnto = true;
CharTemplate.bCanUse_eTraversal_ClimbLadder = true;
CharTemplate.bCanUse_eTraversal_DropDown = true;
CharTemplate.bCanUse_eTraversal_Grapple = false;
CharTemplate.bCanUse_eTraversal_Landing = true;
CharTemplate.bCanUse_eTraversal_BreakWindow = true;
CharTemplate.bCanUse_eTraversal_KickDoor = true;
CharTemplate.bCanUse_eTraversal_JumpUp = false;
CharTemplate.bCanUse_eTraversal_WallClimb = false;
CharTemplate.bCanUse_eTraversal_BreakWall = false;

// Determines whether the unit uses cover or not. 
CharTemplate.bCanTakeCover = true;
```

# Classification Options

These options determine what classifications the character falls under. They can be used by abilities to
determine target suitability among other things.
```
CharTemplate.bIsAlien = true;
CharTemplate.bIsAdvent = false;
CharTemplate.bIsCivilian = false;
CharTemplate.bIsPsionic = false;
CharTemplate.bIsRobotic = false;
CharTemplate.bIsSoldier = false;
```

# Immunities

An array of strings, which correspond to damage types.
```
CharTemplate.ImmuneTypes.AddItem('Fire');
CharTemplate.ImmuneTypes.AddItem('Poison');
CharTemplate.ImmuneTypes.AddItem('Mental');
CharTemplate.ImmuneTypes.AddItem(class'X2Item_DefaultDamageTypes'.default.ParthenogenicPoisonType);
```

# Abilities

An array of strings, which correspond to registered X2Ability's.
```
CharTemplate.Abilities.AddItem('MarkTarget');
```