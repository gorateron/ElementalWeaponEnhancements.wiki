# AlterElementModifier
Modifies a player's element modifier. Functions just like vanilla damage modifiers.

Requires 4 arguments: `elementMod (Terraria.ModLoader.Mod), elementPlayer (Terraria.Player), elementName (string), elementModifier (double)`

You can decrease a modifier by passing in a negative value.
The element modifier changed is the element that comes from the passed mod with the passed name.
If no element was found it does nothing. (and returns null)
