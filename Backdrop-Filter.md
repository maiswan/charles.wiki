The **Backdrop Filter** module applies filters to the slideshow.

## Example
```js
x = controllers.get("backdropFilter");
x.enable();
x.set("brightness", "0.1"); 
await delay(200);
x.set("brightness", "1");  // flashbang the user
await delay(1000);
x.clear() // tamper with the evidence
```

## Controller Definition
[General module features](https://github.com/maiswan/charles/wiki/Modules#general-module-features) apply.

| Feature | Description |
|---------|-------------|
| `Identifier` | `"backdropFilter"` |
| `constructor(canvas)` | Initializes a new instance of `BackdropFilterController` with the base element to apply the filters to. |
| `canvasElement` | Get/set the base element |
| `set(key, value)` | Add a filter |
| `remove(key)` | Remove a filter by key |
| `clear()` | Remove all filters |

`receive(parameters)` accepts these additional commands:
* `set key value`
* `clear`
* `remove key`

> [!NOTE]
> This module should be initialized after the slideshow module. Otherwise, the filters will be applied behind the photos, effectively having no effect.