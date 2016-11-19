## General Information
You can change the lore of the item, using special selectors such as enchantments, material, tiers and the lore of the item. The lore appears on the item at the bottom by default, but the location can be changed in the [config.yml](). MythicDrops features many variables that the lore can be put on.

## How to Add Lores
You can add lores by putting the lore that you want to add by writing the lore with color codes, and using `\n` for a new line in the same lore. Each new line means a new lore.

## Enchantment-Specific Lores
The first of these ways is by the enchantment. In the enchantments folder, you can create a file with the [technical enchantment name](https://docs.oc.tc/reference/enchantments) ending in .txt so for example: `damage_all.txt` would give items enchanted with sharpness whatever lore you put in the `damage_all.txt` file.

## Item Type Lores
The next way that you can add lores to items is via the item type. You use the general name for the item, such as `sword.txt` for all swords and `pickaxe.txt` for all pickaxes.

## Material / Item Specific Lore
You can also add lore for specific items, such as diamond sword under `diamond_sword.txt` and also anything that you have defined in the [itemGroups.yml]() file, such as `diamond.txt` for all diamond items, `helmet.txt` for all helmets etc.

## Tier-Specific Lores
You can add lore to specific tiers, such as setting items in the Legendary tier to have a specific lore such as: `&6So rare...` etc. These can be configured by making a file with the same name as the tier (i.e. `legendary.txt` for Legendary items`).

## General Lore
Lastly, there is a `general.txt` file for all items in general. This will give lore to all items which request a lore.