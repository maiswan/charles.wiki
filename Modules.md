charles is designed to be a modular software where it's easy to add or remove additional features quickly. The entire program consists of modules.

To access the modules, use the `controllers` global variable.
```js
x = controllers.get("slideshow");
x.enable();
```

## General Module Features
All modules, built-in or not, share these characteristics:

| Feature | Description |
|----|----|
| `Identifier` | A unique string identifier |
| `get isEnabled()` | Returns whether the module is enabled or not |
| `enable()` | Enables the module |
| `disable()` | Disables the module |
| `toggle()` | En/disable the module |
| `receieve()` | Accepts a string array and convert the contents into actions |

## Built-in Modules
* [[Slideshow]]
* [[Noise]]
* [[Ripple]]
* [[Lively]] (technically not a module)

## Do-it-Yourself

The page [[DIY Module]] is a simple guide to get started.
