HLC includes a JSON api that modpack makers/players can use to add their own colored lighting.

They are added using JSON files. Once you use the mod for the first time, you will find a new folder called `coloredlights` inside your MC folder. Place your JSON files inside this folder. Once added, open up the ingame gui by pressing the keybind (INSERT by default) and hit Reload JSON lights. Also do this when making changes to your JSON files while ingame.

For blocks, your file needs to be called `blocks.json`. Below is a sample JSON file with comments:

```
{
  "enabled": true, // Enables Block lighting
  "lights": [ // List of blocks to light up with
    {
      "name": "minecraft:redstone_lamp", // The ingame name of the block. This will be modid:blockname
      "r": 255, // Red value of the light
      "g": 255, // Green value of the light
      "b": 255, // Blue value of the light
      "radius": 14, // The radius of the light
      "state": { // The state the block must be in to emit colored light
        "property": "lit", // State name (LIT, POWERED, LEVEL etc)
        "value": "true" // Value the state must be in (lit=true, powered=true, level=15 etc)
      }
    },
    {
      "name": "minecraft:redstone_wire",
      "r": 255,
      "g": 0,
      "b": 0,
      "radius": 5,
      "state": {
        "property": "power",
        "value": "15"
      }
    },
    {
      "name": "minecraft:torch",
      "r": 255,
      "g": 255,
      "b": 255,
      "radius": 14,
      "state": {
        "property": "", // Leave this blank to always emit light regardless of the block state
        "value": "" // Leave this blank to always emit light regardless of the block state
      }
    }
  ]
}
```

If you need any help with this setup, please message me on discord: [Hypherion's Mods and Packs](https://discord.gg/PdVnXf9)