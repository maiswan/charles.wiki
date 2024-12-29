While technically not a module, this functionality allows [Lively Wallpaper](https://github.com/Lively-wallpaper/lively) to interact with charles.

> [!IMPORTANT]
> Interaction is omni-directional. It is possible to command charles through Lively Wallpaper, but impossible to have charles return any values. 

## Lively Wallpaper App
Right-clicking the wallpaper reveals the _customize_ option. Enter commands into the textbox labelled "Parameter".

The accepted syntax inside the textbox is:

    moduleName command optionalParameter

Exemplar commands include
* `noise disable`
* `slideshow nextImage`
* `slideshow setIntervalPeriod 10000`

## Accepted Commands
All modules understand these commands
* `enable`
* `disable`
* `toggle`

Each module may accept a wider set of instructions. Refer to their documentation for more info.

## Internal Workings

> [!TIP]
> You probably don't need to know this.

The global function `livelyPropertyListener(name, val)` is the entry point for all commands sent from Lively. The `name` value must be set to `parameter`, with the `val` value containing the actual command.

```js
// Syntax
livelyPropertyListener("parameter", "command");

// Examples
livelyPropertyListener("parameter", "noise disable");
livelyPropertyListener("parameter", "slideshow nextImage");
livelyPropertyListener("parameter", "slideshow setIntervalPeriod 10000"); // change image every 10s
```