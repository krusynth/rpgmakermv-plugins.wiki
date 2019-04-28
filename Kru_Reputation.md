# Configuration

## Using custom faction images

To add your own custom icons for each faction, first create an image with tiles for each faction. The icons must all be the same size, and each must be square - but they can be any size you would like. The default is 16x16.

Once you have created your faction icons file, move it to the `img/system/` directory.  Here is my test image:

![Icons example file](img/Kru_Reputation/Glyphs.png)

Next, after installing the plugin, click on the plugin name in RPG Maker MV's plugin manager to bring up the configuration page. Click on the `Icons` element and then choose the location of your faction icons file.  You should also set the icon size if you're not using the default. In this example, my icons are 64x64, so I set `64` for my Icon Size.

![General Configuration](img/Kru_Reputation/config.png)

By default, the icons will be used in the same order as the factions appear in your variables list.  E.g., the first `KruRep: Name` entry will get the top-left icon (#0), the next will be the one next to that, and so on. To customize which faction gets which icon, click on `Custom Icons` in the configuration, then click the line that's highlighted (probably with a `1` next to it).

![Custom Icons Configuration](img/Kru_Reputation/custom-icons1.png)

Then, use the interface to pick the variable associated with the faction you wish to customize, and then choose the index of the icon, again counting from left to right, top to bottom in your faction icons file.  Click OK to save, and it should add a line to the list something like:

`{"Faction": "5", "Icon": "1"}`

The final result should look like this:

![Custom Icons Configuration](img/Kru_Reputation/done.png)