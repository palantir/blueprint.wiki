ResizeSensor

- The child of `<ResizeSensor>` can only be a single DOM element or React component.
- The child (target) of `<ResizeSensor>` _must be a native DOM element_ or utilize [`React.forwardRef()`](https://reactjs.org/docs/forwarding-refs.html) to forward any injected ref to the underlying DOM element.
  - In addition, if you attach a `ref` to the child yourself, you must pass the same value to `<ResizeSensor>`
with the `targetRef` prop (otherwise, the component won't be able to attach one itself).