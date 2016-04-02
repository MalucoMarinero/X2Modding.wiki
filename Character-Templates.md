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
