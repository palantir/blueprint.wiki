**Overlay** in Blueprint v6.0 features some breaking changes compared to previous versions. To help you migrate to the new component, we've provided a new component called **Overlay2** in `@blueprintjs/core` v5.9.0+.

### Notable changes compared to __Overlay__

- The child of `<Overlay2>` _must be a native DOM element_ or utilize [`React.forwardRef()`](https://reactjs.org/docs/forwarding-refs.html) to forward any injected ref to the underlying DOM element.
- In addition, if you attach your own `ref` to the child, you must pass the same `React.RefObject<HTMLElement>` value to `<Overlay2>`
with the `childRef` prop (otherwise, the component won't be able to attach one itself). In this case, you may only supply a _single_ child element (all other children will be ignored).