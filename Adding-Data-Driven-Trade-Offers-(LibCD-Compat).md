## Adding Data Driven Trade Offers - LibCD Compat
If you're too lazy to stamp dozens of JSONs, you can use LibCD to add *(and remove Trade Offers added via LTR's system)* Trade Offers.

1. Navigate to your data pack (`data/modid/`), then go to the `tweakers/` subfolder.
2. Create a `.js` file, name it however you want.
3. Look at [this link](https://github.com/Yoghurt4C/LilTaterReloaded/blob/fabric-1.16/src/main/resources/data/ltr/tweakers/irritated_lil_tater.js). It should be self-explanatory. Acquaint yourself with [this wiki page](https://github.com/Yoghurt4C/LilTaterReloaded/blob/fabric-1.16/src/main/resources/data/ltr/tweakers/irritated_lil_tater.js) if you're feeling lost in the magic numbers - they may be formatted differently, but both roads lead to the same destination. :)
4. Removal is done via 
```
var TradeOfferTweaker = libcd.require("mods.ltr.compat.libcd.LilTaterTradeOfferTweaker");
TradeOfferTweaker.removeTradeOffer(id);
```
, where `id` is the full Identifier of the Trade Offer you want removed. *Currently, there is no way to dump these, so you'll have to do some manual digging through Trade Offers that might've been added by someone else.*
For example, if you wanted to remove [this specific trade](https://github.com/Yoghurt4C/LilTaterReloaded/blob/fabric-1.16/src/main/resources/data/ltr/trades/tater/ltr_default_trade_offers.json#L13), you'd use
```
TradeOfferTweaker.removeTradeOffer("ltr:potatoes&sugar_for_cocoa_beans");
```