# Globals
## GetPlayer
`GetPlayer(arg: string): table`

Gets and returns player or a set of players from `arg`. (also gets players from DisplayNames)

### Usage
```lua
print(GetPlayer("doge")[1]);
```
outputs

![output](https://i.imgur.com/m6IJCAO.png)
***
## GetCharacter
`GetCharacter(Plr?: Player): Model`

Gets and returns the Character of `Plr` or your the Character of your LocalPlayer if no arg is passed 
***
## GetHumanoid
`GetHumanoid(Plr?: Player): Humanoid`
***
Gets and returns the Humanoid of `Plr` or your the Humanoid of your LocalPlayer if no arg is passed
## GetMagnitude
`GetMagnitude(Plr: Player): number`

Gets and returns the magnitude between your LocalPlayer and `Plr`
***
## HasTool
`HasTool(Plr: Player): boolean`

returns `true` if `Plr` has a tool
***
## isR6
`isR6(Plr: Player): boolean`

returns `true` if the RigType of `Plr` is R6
***
## isSat
`isSat(Plr: Player): boolean`

returns `true` if `Plr` is sitting
***
## ReplaceHumanoid
`ReplaceHumanoid(): Humanoid`

destroys your humanoid and replaces it with a new clone
***
## ReplaceCharacter
`ReplaceCharacter(): Model`
***
## CFrameTool
`CFrameTool(Tool: Tool, pos: CFrame.New): void`

changes the Grip `tool` to the position of `pos`
***
## Sanitize
`Sanitize(Value: Type): string`

returns string value of the type `Value`
***
## LoadCommand
`LoadCommand(Command: string): table`

returns the command table of `Command`
***
## AddConnection
`AddConnection(Connection: userdata, Tbl?: table): void`

Adds `Connection` to the Connections table (so we can kill the script with ease)
***
## AddPlayerConnection
`AddPlayerConnection(Player: Player, Connection: userdata, Tbl?: table): void`

Adds `Connection` to the Connection table of the `Player`
***
## Utils
***
## Notify
`Notify(Caller?: Player, Title: string, Message: string, Duration: number): void`
***
## Locate
`Locate(Player: Player): BillBoardGui`

[To Top](#Globals)