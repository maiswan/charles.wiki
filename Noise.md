The **Noise** module is responsible for dimming the slideshow and adding grayscale noise atop the images.

## Example
```js
// Option 1: define your own controller
base = document.getElementById("base"); // the noise will be displayed on top of base
x = new NoiseController(base, 1, 0.5);

// Option 2: use the built-in controller
x = controllers.get("noise");

// Enable the module
x.enable();

```

## Controller Definition
[General module features](https://github.com/maiswan/charles/wiki/Modules#general-module-features) apply.

| Feature | Description |
|---------|-------------|
|`constructor(canvas, noise, brightness)`| Initializes a new instance of `NoiseController` with the base element to display the noise atop and the brightness of the slideshow. |
| `noise` | Get/set the opacity of the noise above the image |
| `brightness` | Get/set the brightness of the slideshow |

`receive(parameters)` accepts these additional commands:
* `setNoise noiseOpacity`
* `setBrightness brightness`

> [!NOTE]
> This module should be initialized after the slideshow module. Otherwise, the noise will be placed behind the photos.