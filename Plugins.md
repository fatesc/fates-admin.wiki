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

# Usage and using
It's extremely simple to load and use plugins. 
To get started, locate your Synapse X folder.
* go to workspace
* go to fates-admin
* throw your plugins in plugins folder

all the plugins in that file will automatically load upon execution.