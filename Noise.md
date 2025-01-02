The **Noise** module is responsible for dimming the slideshow and adding grayscale noise atop the images.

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
|`constructor(canvas, noise, brightness)`| Initializes a new instance of `NoiseController` with the base element to display the noise atop and the brightness of the slideshow. |
| `noise` | Get/set the opacity of the noise above the image |
| `brightness` | ⚠ Get/set the brightness of the slideshow |

`receive(parameters)` accepts these additional commands:
* `setNoise noiseOpacity`
* `setBrightness brightness` ⚠

> [!IMPORTANT]
> The brightness option is deprecated. Use the [[Backdrop Filter]] module instead.

> [!NOTE]
> This module should be initialized after the slideshow module. Otherwise, the noise will be placed behind the photos.