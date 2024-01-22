**Overlay** in Blueprint v6.0 features some breaking changes compared to previous versions. To help you migrate to the new component, we've provided a new component called **Overlay2** in `@blueprintjs/core` v5.9.0+.

### Notable changes compared to __Overlay__

- The children of `<Overlay2>` _must be native DOM elements_ or utilize [`React.forwardRef()`](https://reactjs.org/docs/forwarding-refs.html) to forward any injected ref to their underlying DOM element(s).
- For single-child overlays:
  - if you attach your own `ref` to the child, you must pass the same `React.RefObject<HTMLElement>` value to `<Overlay2>`
via the `childRef` prop (we need this to forward along to `<CSSTransition>`).
- For overlays with multiple child elements:
  - regardless of whether you need your own `ref` on the child elements, you must enumerate a collection of refs for each of these elements and pass the collection along as a record (keyed by the elements' corresponding React `key` values) to `<Overlay2 childRefs={...}>`.