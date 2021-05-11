This page goes over what admin.util provides.

# GUI

## Click
```lua
Utils.Click(Object: GUIObject, Goal: Dictionary) : Void
```
Adds styling to `Object` upon Mouse entering, Leaving, and Clicking

## Blink
```lua
Utils.Blink(Object: GuiObject, Goal: Dictionary, Color1: Color3, Color2: Color3) : Void
```
Makes the `Object` blink between `Color1` and `Color2`

## Hover
```lua
Utils.Hover(Object: GUIObject, Goal: Dictionary) : Void
```
Adds styling to `Object` upon Mouse hover

## Draggable
```lua
Utils.Draggable(Ui: GUIObject, DragUi?: GuiObject) : Void
```
Makes the `Ui` Draggable, presumably dependant on DragUi.
### Notes
`DragUi` seems to be completely useless.
If `DragUi` is not passed in, it will be defined to `Ui`

## SmoothScroll
```lua
Utils.SmoothScroll(Content: GUIObject, SmoothFactor: Double) : Void
```
Makes `Content`'s Scrolling smoother

## TweenAllTransToObject
```lua
Utils.TweenAllTransToObject(Object: GUIObject, Time: Double, BeforeObject: Instance) : Tween
```
Set's the transparency of `Object` to be of `BeforeObject`'s transparancy

## SetAllTrans
```lua
Utils.SetAllTrans(Object: GUIObject) : Void
```
Makes `Object` and it's decendants transparent, including extra features, such as text, or scrollbar.

## TweenAllTrans
```lua
Utils.TweenAllTrans(Object: GUIObject, Time: Double): Tween
```
Same as `SetAllTrans` but tweened.

## Notify

```lua
Utils.Notify(Caller: Player, Title?: String = "Notification", Message: String, Time?: Double = 5) : <GUIObject | Void>
```
Notifies the `Caller`.

## MatchSearch
```lua
Utils.MatchSearch(String1: String, String2: String) : Boolean
```
If `String2` Begins with `String1` Then true is returned, else false.

## StringFind

```lua
Utils.StringFind(Table: Table, String: String) : <String | Void>
```
Looks for `String` in `Table`.
### Notes
It uses MatchSearch To check for the string.

## GetPlayerArgs
```lua
Utils.GetPlayerArgs(Arg: String) : <String | Void>
```
Converts `Arg` to player name if shortend etc.
### Notes
`StringFind` Is used, so can cause discrepancies.

If `Arg` begins with the followings then the match will be returned `"all"`, `"others"`, `"random"`, `"me"`, `"nearest"`, `"farthest"`

## ToolTip
```lua
Utils.ToolTip(Object: GUIObject, Message: String) : Void
```
When `Object` is hovered, it will show `Message` as a tooltip.

## ClearAllObjects
```lua
Utils.ClearAllObjects(Object: Instance) : Void
```
Destroys all children of `Object`.

## Rainbow
```lua
Utils.Rainbow(TextObject: GUIObject): Void
```
Makes the text of `TextObject` rainbow.
### Notes
The rainbow is not gradient based.

## Locate
```lua
Utils.Locate(Player: Player, Color: Color3): BillboardGui
```
Makes a `BillboardGui` above `Player`'s head which displays the distance, Player's Health & MaxHealth
### Notes
Distance is calculated from your camera to players HumanoidRootPart
# Tags
## CheckTag
```lua
Utils.CheckTag(Plr: Player) : <Tag | Nil>
```
Checks if player has a tag, if so then the tag gets returned.
## AddTag
```lua
Utils.AddTag(Tag) : Void
```
Adds the player tag based on Tag's player value.

## TextFont

# Generation

```lua
Utils.TextFont(Text: String, RGB : Table<Integer>) : String
```
Generates a xml Font tag with the `RGB` colour values.

# Others
## Tween 
```lua
Utils.Tween(Object: Instance, Style : Enum.EasingStyle, Direction : Enum.EasingDirection, Time : Double, Goal: Dictionary) : Tween
```
This tweens the `Object` to specified `Goal`. self explanatory, basically wrapper for [TweenService:Create](https://developer.roblox.com/en-us/api-reference/function/TweenService/Create)

## MultColor3
```lua
Utils.MultColor3(Color: Color3, Delta: Double) : Colour3
```
Multiplies R,G,B values of `Color` by `Delta`
