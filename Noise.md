The **Noise** module is responsible for adding grayscale noise atop the images.

## Example
```js
x = controllers.get("noise");
x.noise = 0; // hide the noise overlay
x.enable();
```

## Controller Definition
[General module features](https://github.com/maiswan/charles/wiki/Modules#general-module-features) apply.

| Feature | Description |
|---------|-------------|
| `Identifier` | `"noise"` |
|`constructor(canvas, noise)`| Initializes a new instance of `NoiseController` with the base element to display the noise atop the slideshow. |
| `noise` | Get/set the opacity of the noise above the image |

`receive(parameters)` accepts these additional commands:
* `setNoise noiseOpacity`

> [!WARNING]
> The brightness option is removed. Use the [[Backdrop Filter]] module instead.

> [!NOTE]
> This module should be initialized after the slideshow module. Otherwise, the noise will be placed behind the photos.