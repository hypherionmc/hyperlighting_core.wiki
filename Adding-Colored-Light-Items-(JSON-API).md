HLC includes a JSON api that modpack makers/players can use to add their own colored lighting.

They are added using JSON files. Once you use the mod for the first time, you will find a new folder called `coloredlights` inside your MC folder. Place your JSON files inside this folder. Once added, open up the ingame gui by pressing the keybind (INSERT by default) and hit Reload JSON lights. Also do this when making changes to your JSON files while ingame.

For items, your file needs to be called `items.json`. Below is a sample JSON file with comments:

```
{
  "enabled": true, // Enables Item lighting
  "lights": [ // List of Items to light up with
    {
      "name": "minecraft:torch", // The ingame name of the item. This will be modid:blockname
      "r": 255, // Red value of the light
      "g": 255, // Green value of the light
      "b": 255, // Blue value of the light
      "radius": 14 // The radius of the light
    },
    {
      "name": "minecraft:redstone_torch",
      "r": 144,
      "g": 0,
      "b": 0,
      "radius": 8
    }
  ]
}
```

If you need any help with this setup, please message me on discord: [Hypherion's Mods and Packs](https://discord.gg/PdVnXf9)