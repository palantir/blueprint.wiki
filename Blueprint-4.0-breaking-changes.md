## Major changes


## Minor changes


## Removal/migration of deprecated APIs

### core

- `<CollapsibleList>` is removed (deprecated since 3.0.0)
  - Use `<OverflowList>` instead.
- `Classes.SELECT` is removed (deprecated since 3.0.0)
  - Use `<HTMLSelect>` or `Classes.HTML_SELECT` instead.
- `IKeyWhitelist` and `IKeyBlacklist` are removed (deprecated since 3.30.0)
  - Use `KeyAllowlist` / `KeyDenylist` instead.
- `Utils.safeInvoke` and `Utils.safeInvokeOrValue` are removed (deprecated since 3.32.0)
  - Use TypeScript optional call operator `?.()` instead ([available since TS 3.7](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html)).
- `IDrawerProps.vertical` is removed (deprecated since 3.15.0)
  - Use the `position` prop on `<Drawer>` instead.
- `<HTMLTable>` component `small` prop is removed (deprecated since 3.6.0)
  - Use the `condensed` prop instead.
- `AbstractComponent` and `AbstractPureComponent` are replaced by their “v2” counterparts (deprecated since 3.19.0)
  - The new implementations no longer use deprecated React lifecycle methods.
- `IControlledProps2` is now `ControlledProps` (deprecated since 3.37.0)
  - compared to `IControlledProps`:
    - `onChange` is removed. We recommend unioning the type with (for example) `Pick<React.InputHTMLAttributes<HTMLInputElement>, "onChange">` to achieve the same outcome.

