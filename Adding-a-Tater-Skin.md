## Adding a Tater Skin - Simple
So, you want to add your own tater, but you're not sure how it's done? Don't worry, it's really simple.

1. First of all, you'll need a [resource pack](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack).
2. Once you have one, you'll want to locate to `assets/modid/powertaters/liltaterreloaded/`. If you're not adding LTR compat to your own mod, just use `ltr` as the modid. **However, do know that the modid you use _must_ be the same for the json path and the texture path!**
3. Then, you'll want to create a `.json` file. Just think of some cool filename, it doesn't matter... As long as you don't end up conflicting with someone else. Being distinct is for the best.
4. Fill your `.json` file in like this:
```json
{
  "my_cool_tater" : "my_cool_tater_texture.png",
  "this_one_is_even_cooler" : "nowIHaveASubFolder/another_texture.png"
}
```
The amount of lines doesn't really matter. Using underscores is best practice for whitespaces (i.e. regular spaces).

5. Now that you've defined a `.json` with your taters, you can provide textures for them! Locate to `assets/modid/textures/tater/` and add your textures there. Since you're using this method, you can't just scribble something in a file and expect it to perfectly wrap around the tater, so you'll probably want to use the default `assets/ltr/textures/tater/lil_tater.png` as a template. _You can do steps 4 and 5 the opposite order, but this way you won't forget about filling in the `.json` file._
6. After you've put your texture in the aforementioned folder, just load the game. Since you've named your tater `"my_cool_tater"`, try putting a tater in an anvil and naming it `my cool tater`!

## Adding a Tater Skin - Animated
A single texture isn't enough? No worries, you can add animated ones using the same exact json!
1. Retread the steps from **Adding a tater skin - Simple** up to step 4.
2. Fill in an entry like this:
```json
"my_animated_tater": {
    "animation": {
      "frametime": "20",
      "frames": [
        0,1,2,3,2,3,2,1,0
      ]
    },
    "0" : "optionalSubFolder/my_animated_tater_0.png",
    "1" : "optionalSubFolder/my_animated_tater_1.png",
    "2" : "optionalSubFolder/my_animated_tater_2.png",
    "3" : "optionalSubFolder/my_animated_tater_3.png"
  }
```
If you're familiar with `.mcmeta` files, this should seem familiar. Keep in mind that these names are just examples, and you're also **not** limited to having one animated tater per `.json` file!

3. After that, it's exactly the same as steps 5 and 6 from **Adding a tater skin - Simple**, except this time you'll need a bunch of textures. If you expected interpolation, I'm sorry, but you'll have to use blockmodels.