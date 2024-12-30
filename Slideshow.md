The **Slideshow** module is the fundamental building stone. It displays and changes photos regularly and/or on demand.

## Example
```js
x = controllers.get("slideshow");
x.add("image2");
x.intervalPeriod = 30000;  // images will change once every 30 seconds
x.enable();                // begin the slideshow

```

## Controller Definition
[General module features](https://github.com/maiswan/charles/wiki/Modules#general-module-features) apply.

| Feature | Description |
|---------|-------------|
| `Identifier` | `"slideshow"` |
| `constructor(canvas: HTMLElement, images: any[])` | Initializes a new instance of `SlideshowController` with the base element to display images atop and the list of images to cycle through. |
| `intervalPeriod` | Get/set how frequency the slideshow changes photo in milliseconds |
| `nextImage()` | Forcefully transit to the next image |
| `add(image)` | Add `image` to the slideshow pool |
| `remove(image)` | Remove `image` from the slideshow pool |
| `contains(image)` | Return whether `image` is in the slideshow pool |
| `showActiveImageFilename()` | Show the filename of the photo being shown in the browser alert dialog |

`receive(parameters)` accepts these additional commands:
* `setIntervalPeriod periodMilliseconds`
* `add image`
* `remove image`
* `showActiveImageFilename`