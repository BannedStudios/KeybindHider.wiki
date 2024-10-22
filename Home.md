# Welcome to the KeybindHider wiki!

This mod consists of a system in which, through a configuration file, it allows you to **hide** the **keybinds** from the controls section, which allows you to limit players with certain keybinds.

The mod only **HIDES** the keybinds, if you want them to be non-functional you can unbind them before hiding them.

_The mod is only needed on the client side._

# Configuration

In order to configure the mod you will first have to find the `keybindhider.json` file in the `./minecraft/config` folder.

In it you will find this:

```
{
  "hiddenCategories": [],
  "hiddenKeybinds": [],
  "consoleLogs": false
}
```

Within the `hiddenCategories` and `hiddenKeybinds` lists you will have to put the **IDs** of the **keybinds** that you want to hide, and if you want to check when certain keybinds are hidden or know the ids of keybinds external to Minecraft you can activate the `consoleLogs` option, which will allow you to see this in the client console.

Example:
```
{
  "hiddenCategories": [
    "key.categories.creative"
  ],
  "hiddenKeybinds": [
    "key.togglePerspective"
  ],
  "consoleLogs": true
}
```

If you want to know the IDs of the Minecraft keybinds, you can go [here](https://github.com/BanGameStudios/KeybindHider/wiki/Keybinds-IDs).