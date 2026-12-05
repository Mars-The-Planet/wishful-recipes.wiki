# Unpacking recipes

Adds unpacking recipes set by a list in the config files.

**Config options:**

**`unpacking_enable`** - turns on and off this feature, by default set to `true`

**`unpacking_list`** - lists out all the extra blasting recipes that should be generated, by default set to 
``` 
"packed_ice, ice, 9",
"blue_ice, packed_ice, 9",
"white_wool, string, 4",
"orange_wool, string, 4",
"magenta_wool, string, 4",
"light_blue_wool, string, 4",
"yellow_wool, string, 4",
"lime_wool, string, 4",
"pink_wool, string, 4",
"gray_wool, string, 4",
"light_gray_wool, string, 4",
"cyan_wool, string, 4",
"purple_wool, string, 4",
"blue_wool, string, 4",
"brown_wool, string, 4",
"green_wool, string, 4",
"red_wool, string, 4",
"black_wool, string, 4",
"bamboo_block, bamboo, 9",
"nether_wart_block, nether_wart, 9",
"honeycomb_block, honeycomb, 4",
"amethyst_block, amethyst_shard, 4"
```
where the first part sets the input item, the second part sets the output item, and the third part sets the yield of output items.

<img width="379" height="186" alt="java_MYSpExD77U" src="https://github.com/user-attachments/assets/f96cb1a6-8923-49f1-9291-e5c747f9d022" />


# Stone is Stone

In recipes for items from a config list, replaces cobblestone with the tag `#minecraft:stone_crafting_materials`, which by default, contains Blackstone, Cobbled Deepslate, and Cobblestone.

**Config options:**

**`use_stone_crafting_materials_enable`** - turns on and off this feature, by default set to `true`

**`use_stone_crafting_materials_list`** - lists out all the items whose recipes should be affected, by default set to 
``` 
"minecraft:dispenser",
"minecraft:dropper",
"minecraft:lever",
"minecraft:observer",
"minecraft:piston"
```

<img width="580" height="270" alt="java_Z8xJja09nG" src="https://github.com/user-attachments/assets/97c35738-935f-40bf-8bb3-699588ee87b6" />


# Unlock All Recipes

Unlocks the whole recipe book.

**Config options:**

**`unlock_all_recipes`** - turns on and off this feature, by default set to `false`