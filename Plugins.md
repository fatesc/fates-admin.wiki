So you may be wondering how to write plugins which extend the capability of Fate's admin? Well it's fairly simple and easy to get started.

# Making 

To make a fate's admin plugin it's relatively easy. 
Make a new lua file and follow this syntax
```lua
return {
    ["Name"] = <string Name>;
    ["Author"] = <string Author>;
    ["Init"] = <function Init>
    ["Commands"] = <table Command>
}
```

Now that you've filled out the missing values throw your plugin in the plugins folder (see [usage and using](https://github.com/fatesc/fates-admin/wiki/_new#usage-and-using) if unsure) and see if it works.

For plugin developers it is recommended you edit plugin-conf.json and then change `PluginDebug` to true. (also read [Extended](https://github.com/fatesc/fates-admin/wiki/Extended), [Globals](https://github.com/fatesc/fates-admin/wiki/Globals) and [Utilities](https://github.com/fatesc/fates-admin/wiki/Utilities))

## Example

```lua
return {
    ["Name"] = "gamerjuice",
    ["Author"] = "fate",
    ["Init"] = function()
        print("test plugin loaded!"); 
    end,
    ["Commands"] = {
        {
            ["Name"] = "loopjump",
            ["Description"] = "loopjumps your character until you die or unloop",
            ["Requirements"] = {3},
            ["Func"] = function(Caller, Args, Tbl)
                Tbl[1] = false
                Tbl[1] = not Tbl[1]
                local Command = LoadCommand("loopjump");
                local Humanoid = GetHumanoid();
                coroutine.wrap(function()
                    while (Command.CmdExtra[1] and Humanoid and Humanoid.Health >= 0) do
                        Humanoid.Jump = true
                        wait(.1);
                    end
                end)();
                return "now loopjumping"
            end
        },
        {
            ["Name"] = "unloopjump",
            ["Description"] = "Disables loopjump if enabled",
            ["Aliases"] = {"noloopjump"},
            ["Func"] = function()
                LoadCommand("loopjump").CmdExtra[1] = false
                return "loopjump disabled"
            end
        }
    }
}
```


# Usage and using
It's extremely simple to load and use plugins. 
To get started, locate your Synapse X folder.
* go to your exploits workspace folder
* go to fates-admin
* throw your plugins in plugins folder (make sure it is a .lua file or it'll be ignored)

use the command `refreshplugins` or re execute the script and all the plugins in that file will automatically load.

# Disabling plugins

* go to your exploits workspace folder
* go to fates-admin/plugins/plugin-conf.json
* add a plugin name to the `DisabledPlugins` list
* re-execute