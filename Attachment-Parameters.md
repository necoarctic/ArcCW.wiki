
These can be found in `lua/arccw/shared/attachments/default.lua`  
Many of these can be used in the weapon script itself

***

### PrintName
`string`  
Long name of the attachment used in the spawnmenu and in the Customization UI preview.
### AbbrevName
`string`  
Abbreviated short name used in the Customization UI attachment selection list.
### Icon
`IMaterial`  
Icon used in the spawnmenu and Customization UI.
### Description
`string`  
Description of attachment used in the Customization UI.
### Desc_Pros
`table`  
List of positives used in the Customization UI.  
EX: 
```
att.Desc_Pros = {
    "This describes a positive of the attachment"
}
```
### Desc_Cons
`table`  
List of negatives used in the Customization UI.  
EX: 
```
att.Desc_Cons = {
    "This describes a negative of the attachment"
}
```
### Desc_Neutrals
`table`  
List of neutral information used in the Customization UI.  
EX: 
```
att.Desc_Neutrals = {
    "This describes something neutral about the attachment or some controls"
}
```
### Slot
`table` OR `string`  
List or string used to dictate what slots this attachment can go on to.  
EX:
```
att.Slot = "optic"
att.Slot = {"optic_sniper", "optic"}
```
### Spawnable
`boolean`  
Generate an entity for this attachment.
### AdminOnly
`boolean`  
Whether only administrators should be allowed to spawn and attach this attachment.
### Ignore
`boolean`  
Whether ArcCW should invalidate this attachment's existance.
### InvAtt
`string`  
If set to another attachment, owning this will own that one as well.
### Free
`boolean`
Whether this attachment is always available to anyone regardless of them owning it.
### IgnorePickX
`boolean`  
Should Pick X ignore this attachment and not increment the counter?
### Hidden
`boolean`
Whether this attachment is invisible to the UI.
### HideIfBlocked
`boolean`  
If the attachment cannot be attached due to flag restrictions, it is invisible to the UI.
### HideIfUnavailable
`boolean`  
If the attachment isn't owned, it is invisible to the UI.
### NoRandom
`boolean`
Whether the attachment should be disallowed to be attached through a random roll.
### RandomWeight
`number`  
Random rolling weight. Defaults to 1. To avoid issues, it should be an integer.
### NotForNPCs
`boolean`  
NPCs will not randomly spawn with this weapon or attachment.
### AddPrefix
`string`  
Adds a prefix to the weapon name.
### AddSuffix
`string`  
Adds a suffix to the weapon name.
### ToggleStats
`table`  
A very powerful system to allow changing of stats by the player.  
EX: 
```
NO EXAMPLE YET!
NO EXAMPLE YET!
NO EXAMPLE YET!
NO EXAMPLE YET!
NO EXAMPLE YET!
NO EXAMPLE YET!
```
### KeepBaseIrons
`boolean`  
Whether this optic should keep the original ironsight position intact.
### BaseIronsFirst
`boolean`  
Whether the original ironsights should the first one used.
### GivesFlags
`table`  
Flags to give when this attachment is installed.
### RequireFlags
`table`  
Flags to require for this attachment to be installed.
### ExcludeFlags
`table`  
Flags that will not allow this attachment to be installed.