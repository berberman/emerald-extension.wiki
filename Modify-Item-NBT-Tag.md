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
`modifyNBT` function provides DSL to create NBT Tag.  
Here are some NBT Tag types you can choose, `type` can be assigned these values:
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