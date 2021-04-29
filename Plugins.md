So you may be wondering how to write plugins which extend the capability of Fate's admin? Well it's fairly simple and easy to get started.

# Making 

To make a fate's admin plugin it's relatively easy. 
Make a new lua file and follow this syntax
```lua
return {
    ["Name"] = <string Name>;
    ["Aliases"] = <table Aliases {<string> ...}>;
    ["Description"] = <string Description>;
    ["Author"] = <string Author>;
    ["Requirements"] = <table Requirements {<function> ...}>;
    ["Func"] = <function Func>;
}
```

Now that you've filled out the missing values throw your plugin in the plugins folder (see [usage and using](https://github.com/fatesc/fates-admin/wiki/_new#usage-and-using) if unsure) and see if it works.

## Example

```lua
return {
    ["Name"] = "hatspin",
    ["Aliases"] = {"hs", "spinhats"},
    ["Description"] = "spins hats you are wearing",
    ["Author"] = "fate",
    ["Requirements"] = {
        function()
            return GetCharacter():FindFirstChildWhichIsA("Accessory");
        end
    },
    ["Func"] = function(Caller, Args)
        local Hats = table.filter(GetHumanoid():GetAccessories(), function(i, v)
            return v.Handle and v:FindFirstChildWhichIsA("Weld", true);
        end);
        if (not next(Hats)) then
            return "you need a hat with a weld for this to work"
        end
        for i, v in next, Hats do
            local Spin = Instance.new("BodyAngularVelocity", v.Handle);
            local BodyPos = Instance.new("BodyPosition", v.Handle);
            v:FindFirstChildWhichIsA("Weld", true):Destroy();
            Spin.MaxTorque = Vector3.new(0, math.huge, 0);
            Spin.AngularVelocity = Vector3.new(0, tonumber(Args[1]) or 20, 0);

            coroutine.wrap(function()
                local Connection = RunService.Heartbeat:Connect(function()
                    BodyPos.Position = GetCharacter().Head.Position
                end)
                AddConnection(Connection);
                GetHumanoid().Died:Wait();
                Connection:Disconnect();
            end)()
        end
        return "Now spinning hats"
    end
}
```


# Usage and using
It's extremely simple to load and use plugins. 
To get started, locate your Synapse X folder.
* go to workspace
* go to fates-admin
* throw your plugins in plugins folder

all the plugins in that file will automatically load upon execution.