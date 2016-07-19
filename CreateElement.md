# Custom calls
CreateElement, LogElements, UnloadElement, AlterElementModifier, GetElementName, GetElementMod, CountElements, GetElementType, GetModElements

_**[Check out the Elemental Test Mod for live examples](https://github.com/gorateron/ElementalWeaponEnhancements/tree/master/ElementalTestMod)**_

## CreateElement
Creates a new element. This call has 3 required arguments:
 
1. the mod that adds the element
1. the name of the element
1. the tooltip color for the element

> Parameters: `elementMod, elementName, elementColor, onHitNPC = null, onHitPVP = null, modifyHitNPC = null, modifyHitPVP = null, projectileOnHitNPC = null, projectileOnHitPVP = null, projectileModifyHitNPC = null, projectileModifyHitPVP = null`

**elementMod**: the mod that adds the element, usually you pass 'this' or 'mod' (as a reference to your Terraria.ModLoader.Mod (Mod) class)

**elementName**: the element name in a string, i.e: "Frost", "Poison" or whatever

**elementColor**: the color of the tooltip (Microsoft.XNA.Framework.Color)

### onHitNPC
    Action<Item, Player, NPC, int, float, bool>
### onHitPVP
    Action<Item, Player, Player, int, bool>
### modifyHitNPC
    Func<Item, Player, NPC, int, float, bool, object[]>
Your custom Modify Hit NPC hook must return an object array with the following data:

`new object[Item, Player, NPC, int, float, bool, bool]`

The last bool represents if the element's damage is added to the vanilla damage value.
### modifyHitPVP
    Func<Item, Player, Player, int, bool, object[]>
Your custom Modify Hit PVP hook must return an object array with the following data:

`new object[Item, Player, Player, int, bool, bool]`

The last bool represents if the element's damage is added to the vanilla damage value.
### projectileOnHitNPC
    Action<Projectile, NPC, int, float, bool>
### projectileOnHitPVP
    Action<Projectile, Player, int, bool>
### projectileModifyHitNPC
    Func<Projectile, NPC, int, float, bool, object[]>
Your custom Projectile Modify Hit NPC hook must return an object array with the following data:

`new object[Projectile, NPC, int, float, bool, bool]`

The last bool represents if the element's damage is added to the vanilla damage value.
### projectileModifyHitPVP
    Func<Projectile, Player, int, bool, object[]>
Your custom Projectile Modify Hit PVP hook must return an object array with the following data:

`new object[Projectile, Player, int, bool, bool]`

The last bool represents if the element's damage is added to the vanilla damage value.