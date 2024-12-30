This 4-step guide shows how you can create your own module.

### 1. Define controller

The core of a module is the controller. It handles all interactions with the outside world and charles.

Create a `src/modules/Foo/FooController.ts`. It should resemble the following snippet.

```ts
public class FooController extends ControllerBase
{ 
    public readonly Identifier = "foo"; // choose a unique name
}
```

### 2.1 Implement functionalities

Suppose this module only has a command `alert()` that shows a dialog in the browser window. Implement it as follows:

```ts
public class FooController extends ControllerBase
{ 
    public readonly Identifier = "foo";

    public alert(): void
    {
        if (!this.isEnabled) { return; }
        alert("boo!");
    }
}
```

> [!TIP]
> ControllerBase gives you `this.isEnabled`, allowing you to alter behavior based on the state of the module.

### 2.2 Optionally implement receive()

`recieve()` converts a `string[]` into actions. It is crucial for Lively Wallpaper integration. If you don't need such integration, feel free to skip ahead. Otherwise, implement it as follows:

```ts
public class FooController extends ControllerBase
{ 
    /* ... */

    public receive(parameters: string[]): void
    {
        super.receive(parameters);
        
        if (parameters[0] == "alert")
        {
            alert();
        }
    }
}
```

The call to the superclass helps you handle the cases where `parameter[0]` are "enable", "disable" or "toggle" automatically.

### 3. Add reference to entry point

We need to include the module in the entry point so it is added to the `controllers` global variable.

Visit `index.ts` and locate the `document.addEventListener()` statement.
Include the module as such:

```ts
document.addEventListener("DOMContentLoaded", function() {
    /* ... */

    const foo = new FooController();
    addController(controllers, foo);
});
```

Provide import statements at the top of the file if needed.

### 4. Build

Build charles again and enjoy. 