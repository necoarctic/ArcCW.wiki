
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
att.Desc_Neutral = {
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