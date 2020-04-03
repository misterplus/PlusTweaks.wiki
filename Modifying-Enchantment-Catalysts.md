### Calling
You can call the Enchantment package by `mods.plustweaks.Enchantment`.

### Removing
`mods.plustweaks.Enchantment.removeCatalyst(IIngredient items);`

Technically you only need to remove items that shares the ore dictionary "gemLapis", since minecraft forge only uses them as enchantment catalysts.

Note that **items** can either be a IOredictEntry or a IItemStack, but not a ILiquidStack, since obviously that doesn't work.

To remove lapis as a catalyst, you need to do something like this:
```
//This one DOES NOT work
mods.plustweaks.Enchantment.removeCatalyst(<minecraft:dye:4>);

//This one works
mods.plustweaks.Enchantment.removeCatalyst(<ore:gemLapis>);
```

This has to do with some implementation on my end, which might get updated in the future.

### Adding

`mods.plustweaks.Enchantment.addCatalyst(IIngredient items);`

This will make enchantment table accept **items** as catalysts. 

Just like the method above, **items** can either be a IOredictEntry or a IItemStack, but not a ILiquidStack.