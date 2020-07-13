## Adding Data-Driven Trade Offers
Lil Tater Reloaded also offers a system to add custom Trade Offers to all kinds of Villagers (except Wandering Traders as of *the latest version*). Why? Because I wanted to add my own trade offers and decided to take it up a notch.

If you're interested in using these, you should first acquaint yourself with how Mojang handles things. [A rough outline of the mechanics and vanilla economy can be found on this wiki](https://minecraft.gamepedia.com/Trading#Mechanics).
**⚠️Currently, Trade Offers can't be reloaded! You have to restart the server (or the entire client, if you're testing in SSP) to refresh the pool!⚠️** 

 Actually adding Trade Offers can be done by:
1. Navigating to your data pack (`data/modid/)` and going to the `trades/tater/` subfolder:

<p align=center><img src="https://i.imgur.com/3VmiEtO.png"></p>

2. Adding a new JSON file. Name it whatever you want. The `test.json` file I'll use for this would be located at `data/ltr/trades/tater/test.json`. 
3. Now, you can start filling it out. Here's a list of all the things you can specify *(all of them are optional, but the Offer won't be added if you don't specify anything)*:
* **`"profession"`**: An Identifier, specifies the profession of the villager. *Optional, defaults to `"minecraft:farmer"`.* 
* **`"profession_level"`**: An Integer, specifies the level of the profession at which the trade can show up. *Optional, defaults to `0`.* 
* **`"buy"`**: A JSON Object, specifies the "first" ItemStack the villager would buy. *Optional, defaults to `"minecraft:emerald"` with a `count` of `1`* 
* **`"second_buy"`**: A JSON Object, specifies the *second* ItemStack the villager would buy. *Optional, no default value.* 
* **`"sell"`**: A JSON Object, specifies the ItemStack sold by the villager. *Optional, defaults to `"minecraft:emerald"` with a `count` of `1`.*

    **⚠️The offer will fail to load if the items for both `"buy"` and `"sell"` are `minecraft:emerald`!⚠️** 

* **`"maxUses"`**: An Integer, specifies the amount of times this Offer can be used before the villager needs to reset his Trade Offers. *Optional, defaults to `16`.* 
* **`"experience"`**: An Integer, specifies the amount of XP both the player and the villager receive after a successful Trade. *Optional, defaults to `2`.*
* **`"multiplier"`**: A Float number, determines the severity of dynamic changes to this Offer in the villager economy. *Optional, defaults to `0.05`.*

     Let's also look at the JSON Objects for ItemStacks:
* **`"item"`**: An Identifier, specifies the "Item" part of the ItemStack. *Optional, defaults to `"minecraft:emerald"`.*
* **`"count"`**: An Integer, specifies the "stack" part of the ItemStack. *Optional, defaults to `1`.*  
* **`"nbt"`**: A CompoundTag, specifies the NBT of the ItemStack. *Optional, no default value.* 

4. That's it. Now you can go in-game and test it! You can summon your desired villager by running this command:
```
/summon villager ~ ~1 ~ {VillagerData:{profession:farmer,level:2,type:plains}}
```
Also, here's an example of a filled out Trade Offer JSON, and how it shows up in-game:

<p align=center><img src="https://i.imgur.com/tEUXG5q.png"></p>
<p align=center><img src="https://i.imgur.com/hYZxyxS.png"></p>

## Adding Data-Driven Trade Offers en-masse
If you scorn at Mojang's "1 file = 1 thing" philosophy, you can fill out several Trade Offers within a single JSON file. To do that, simply use
```json
{
  "trade_id" : {},
  "trade_id_2": {}
}
```
in place of the regular syntax. Each of these objects will count as its own, separate Trade Offer, so their keys/identifiers should be unique, and you just fill them out [like this](https://github.com/Yoghurt4C/LilTaterReloaded/wiki/_new#adding-data-driven-trade-offers). If you can't wrap this haphazardly thrown together explanation around your head, just look at [the default LTR Trade Offer JSON](https://github.com/Yoghurt4C/LilTaterReloaded/blob/fabric-1.16/src/main/resources/data/ltr/trades/tater/ltr_default_trade_offers.json).