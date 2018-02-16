# Modify Item NBT Tag
```kotlin
ItemStack(Material.WOOD_SWORD).modifyNBT {
        type = NBTModifier.NBTTagModifier.NBTType.AttackDamage
	amount = 233
	slot = NBTModifier.NBTTagModifier.Slot.MainHand
}
    .operateMeta {
  		isUnbreakable = true
  	    lore = lore.apply { add("super sword") }
  	    }
```
## modify NBT
`modifyNBT` function provides DSL to create NBT Tag.  
`type` can be assigned these values:
* AttackDamage
* AttackSpeed
* MaxHealth
* MovementSpeed
* Armor
* Luck  

`slot` can be assigned these values:
* MainHand
* OffHand
* Feet
* Legs
* Chest
* Head

This DSL also has `operation` , `uuidLesat` , `uuidMost`
option properties.  
`operation` assigns `false` represents `amount` is a `%` value.
## operate Meta
This function provides a scope to access class `ItemMeta`.
