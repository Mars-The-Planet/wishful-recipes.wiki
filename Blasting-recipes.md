# Blast Sand into Glass

It creates a blasting recipe for all items in the `#minecraft:smelts_to_glass` tag. In versions below 1.19.4, this tag doesn't exist, so they are set by a list in the config file.

**Config options:**

**`blast_to_glass_enable`** - turns on and off this feature, by default set to `true`

In versions below 1.19.4:

**`blast_to_glass_list`** - lists out all the items that should be blastable into glass, by default set to `"minecraft:sand", "minecraft:red_sand"`

<img width="450" height="337" alt="java_Jw9MUNKoG6" src="https://github.com/user-attachments/assets/ffef7f52-c62f-4283-ae96-80914fecffcd" />


# Extra Blasting Recipes

Generates blasting recipes set by a list in the config file.

**Config options:**

**`extra_blasting_enable`** - turns on and off this feature, by default set to `true`

**`extra_blasting_list`** - lists out all the extra blasting recipes that should be generated, by default set to 
``` 
"minecraft:netherrack, minecraft:nether_brick, 0.1",
"minecraft:clay_ball, minecraft:brick, 0.3",
"minecraft:clay, minecraft:terracotta, 0.35",
"minecraft:white_terracotta, minecraft:white_glazed_terracotta, 0.1",
"minecraft:orange_terracotta, minecraft:orange_glazed_terracotta, 0.1",
"minecraft:magenta_terracotta, minecraft:magenta_glazed_terracotta, 0.1",
"minecraft:light_blue_terracotta, minecraft:light_blue_glazed_terracotta, 0.1",
"minecraft:yellow_terracotta, minecraft:yellow_glazed_terracotta, 0.1",
"minecraft:lime_terracotta, minecraft:lime_glazed_terracotta, 0.1",
"minecraft:pink_terracotta, minecraft:pink_glazed_terracotta, 0.1",
"minecraft:gray_terracotta, minecraft:gray_glazed_terracotta, 0.1",
"minecraft:light_gray_terracotta, minecraft:light_gray_glazed_terracotta, 0.1",
"minecraft:cyan_terracotta, minecraft:cyan_glazed_terracotta, 0.1",
"minecraft:purple_terracotta, minecraft:purple_glazed_terracotta, 0.1",
"minecraft:blue_terracotta, minecraft:blue_glazed_terracotta, 0.1",
"minecraft:brown_terracotta, minecraft:brown_glazed_terracotta, 0.1",
"minecraft:green_terracotta, minecraft:green_glazed_terracotta, 0.1",
"minecraft:red_terracotta, minecraft:red_glazed_terracotta, 0.1",
"minecraft:black_terracotta, minecraft:black_glazed_terracotta, 0.1"
```
Where the first part of each line sets the input item, the second part sets the output item, and the third part sets the exp yield.

<img width="447" height="333" alt="java_Qmymn7eN0f" src="https://github.com/user-attachments/assets/9e9ede28-8662-4e8a-8537-4a44a9741fde" />


# Extra Smoking Recipes

Generates smoking recipes set by a list in the config file.

**Config options:**

**`extra_smoking_enable`** - turns on and off this feature, by default set to `true`

**`extra_smoking_list`** - lists out all the extra smoking recipes that should be generated, by default set to 
```
"minecraft:sea_pickle, minecraft:lime_dye, 0.1",
"minecraft:cactus, minecraft:green_dye, 1",
"minecraft:chorus_fruit, minecraft:popped_chorus_fruit, 0.1",
"minecraft:wet_sponge, minecraft:sponge, 0.15"
```
Where the first part of each line sets the input item, the second part sets the output item, and the third part sets the exp yield.


# Extra Smelting Recipes

Works exactly like extra blasting and smoking above, but the list is empty by default.
