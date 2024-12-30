## Initial setup
1. Include images by populating `src/env.json` as follows:
```json
{
    "Paths": [
        "image_1",
        "image_2"
    ]
}
```
2. Build the project with `vite build`

3. Locate the built files in `/dist`

> [!TIP]
> Vite is only one of the many ways to build this project. Use anything you prefer.

## Customizing at runtime

You can access and control modules using your browser's development console:
```js
x = controllers.get("slideshow");
x.enable();
```

For a list of available built-in modules, consult [[Modules]].

## Changing the source
> [!WARNING]
> Due to CORS policies, modifying even `src/env.json` will require you to rebuild the entire project.

For any source changes to take effect, rebuild the project.


