### Requirements

- `useHotkeys` is a custom React hook, so you must use React 16.8+, otherwise it will fail at runtime. `@blueprintjs/core` >=v3.39.0 <4.0.0 is lenient about its React peer dependency and will not enforce this constraint for you.

### Notable changes compared to `HotkeysTarget`

The hotkeys API has been overhauled to separate its interaction and presentation concerns. It now works with function components and no longer requires your build system to support decorators.

```ts
import { useHotkeys } from "@blueprintjs/core";

export default function HotkeysExample() {
    const { handleKeyDown, handleKeyUp } = useHotkeys([
        // TODO(adahiya)
    ]);

    return (
        <div className="my-hotkeys-example" onKeyDown={handleKeyDown} onKeyUp={handleKeyUp}>
            try me
        </div>
    );
}
```