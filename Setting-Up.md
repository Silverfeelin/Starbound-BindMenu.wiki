## Setting up your mod.
I highly recommend storing your data in a separate mod, to avoid major conflicts when updating the Bind Menu.

* Create a folder in `/Starbound/mods/` for your own mod that uses the Bind Menu.
* Add a `_metadata` file that ensures the Bind Menu loads first. You can use the below template.

```json
{
  "name" : "MyModName",
  "friendlyName" : "My Mod",
  "version" : "1.0",
  "author" : "Silverfeelin",
  "description" : "This mod implements the Bind Menu.",
  "requires" : [ "BindMenu" ]
}
```

* Create a new script (empty `.lua` file), to add binds to later on.
 * Location doesn't matter, though I generally use `/scripts/`.
* Create a patch for `/scripts/bindMenu.config.patch` to add your own script. You can use the below template.

```json
[
  {
    "op": "add",
    "path": "/scripts/-",
    "value": "/scripts/myScript.lua"
  }
]
```

## Setting up your Script
I'm expecting you know Lua. If you don't, I honestly don't know what you're doing here.

### Things to note
* Your script is loaded on the `init` call of the tech script.
* You should never redefine `init`, `update`, `uninit` and the `bm` table or the contents of `bm`.

### Binding functions
Functions can be bound to any region part of the grid. The regions are identified by a horizontal and vertical index, ranging from 1 to 9. The same region can support multiple bound functions, simply done by calling the bind function again.

`bm.bind(hIndex, vIndex, func)`

![](https://raw.githubusercontent.com/Silverfeelin/Starbound-BindMenu/master/readme/grid.png)  
*Image showing the indices on the default interface.*

#### Examples

```lua
function myFunction()
  sb.logInfo("test")
end

bm.bind(3,2, function() --[[code]] end)
bm.bind(3,2, function() --[[other code]] end)
bm.bind(4,2, myFunction)
```

### Queueing functions.
Queueing functions will make the next left mouse button press run the queued function.

`bm.queue(func)`

Functions in the queue will:
 * Prevent other regions from activating.
 * Persist and work even when the menu is toggled.

#### Examples
```lua
function myFunction()
  sb.logInfo("test")
end

function myQueueFunction()
  bm.queue(myFunction)
end

bm.bind(5,2, myQueueFunction)
bm.bind(6,2, function()
  bm.queue(function()
    sb.logInfo("Queued function called!")
  end)
end)
```

## Setting up your Interface
As the Bind Menu mod is loaded before your own mod, you can overwrite the existing interface. It is highly recommended to simply draw on top of a copy of the existing interface, without changing the structure or size of the main interface.

This step is not mandatory, but it can be useful to help you (or other users you share your implementation with) figure out what region does what.

* Copy `/mods/Starbound-BindMenu/interface/streamingvideo/icon.png` or [this image](https://raw.githubusercontent.com/Silverfeelin/Starbound-BindMenu/master/interface/streamingvideo/icon.png) to `/mods/MyModName/interface/streamingvideo/icon.png`.
* Edit the new image to add icons or other indicators.
 * Do not touch the hourglass in the center.
