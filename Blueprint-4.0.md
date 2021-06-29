Blueprint 4.0 is planned for release in mid-2021. It will include fixes and improvements to the JS APIs and only minor changes to styles / CSS APIs. We are aiming to make the upgrade as smooth as possible, avoiding the kinds of conflicts which made the v1 → v3 transition difficult. Larger systemic changes to the design system may be targeted for Blueprint 5.x.

To prepare for the 4.0 release, you should check out the Migration guides linked in the wiki sidebar &rarr;

[Latest 4.0 pre-release documentation here &rarr;](https://blueprintjs.com/docs/versions/4/)

# Feature overview

* Full compatibility with React strict mode
    * Removed usage of deprecated React context API ([#4149](https://github.com/palantir/blueprint/issues/4149))
    * Removed usage of `React.findDOMNode` ([#3979](https://github.com/palantir/blueprint/issues/3979))
* Use Popper.js 2.0 ([#4023](https://github.com/palantir/blueprint/issues/4023))
* No more decorator APIs, just components/hooks instead ([#3604](https://github.com/palantir/blueprint/issues/3604))
    * `@HotkeysTarget` -> `<HotkeysTarget>` / `useHotkeys`
    * `@ContextMenuTarget` -> `<ContextMenuTarget>`
* Icons split into separate modules to allow tree-shaking and/or lazy-loading only the icons you use ([#2193](https://github.com/palantir/blueprint/issues/2193))


# Breaking changes overview

## Major changes

* React 16.8+ required
* CSS namespace changed from `bp3-` to `bp4-`
* TypeScript interfaces renamed to drop their `I` prefix ([reasons listed here](https://github.com/palantir/blueprint/pull/4580))
  * Blueprint versions [released on 2021-04-19 (core v3.44.0, datetime 3.23.0, popover2 0.6.0, select 3.16.0, timezone 3.9.0)](https://github.com/palantir/blueprint/wiki/3.x-Changelog#april-19-2021) and newer contain type aliases for most interface names in the public API _without_ the `I` prefix, so you may migrate to these symbols in v3.x before going to v4.0 directly.
  * There are some minor exceptions / special cases to this, see [Toaster 4.0 changes](https://github.com/palantir/blueprint/wiki/Toaster-4.0-changes).

## Other changes

* Improved `<PanelStack>` component API (parameterized by its panel data type) ([#4272](https://github.com/palantir/blueprint/issues/4272))
* Simpler, more straightforward React ref APIs. `elementRef` prop has been replaced by the simpler, more straightforward `ref` prop using `React.forwardRef()` ([see docs](https://reactjs.org/docs/forwarding-refs.html#note-for-component-library-maintainers)). This applies to:
  * Typography HTML components (`H1`, `H2`, ... `Code`, `Label`, etc.)
  * `HTMLSelect`, `HTMLTable`, and `Tag` (these components are also now function components instead of class components, which is a slight break)
* TypeScript consumers will need to enable `allowSyntheticDefaultImports` to compile Blueprint library typings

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
- `Utils.createReactRef` and `IElementRefProps` are removed (deprecated since 3.43.0)
  - Use `ref` prop name and `React.createRef`, `React.useRef`, `React.forwardRef()` instead
- `IDrawerProps.vertical` is removed (deprecated since 3.15.0)
  - Use the `position` prop on `<Drawer>` instead.
- `<HTMLTable>` component `small` prop is removed (deprecated since 3.6.0)
  - Use the `condensed` prop instead.
- `AbstractComponent` and `AbstractPureComponent` are replaced by their “v2” counterparts (deprecated since 3.19.0)
  - The new implementations no longer use deprecated React lifecycle methods.
- `IControlledProps2` is now `ControlledProps` (deprecated since 3.37.0)
  - compared to `IControlledProps`:
    - `onChange` is removed. We recommend unioning the type with (for example) `Pick<React.InputHTMLAttributes<HTMLInputElement>, "onChange">` to achieve the same outcome.
- `Menu.Item` and `Menu.Divider` are removed (deprecated since 3.38.0, see [#3829](https://github.com/palantir/blueprint/issues/3829))
  - Use `MenuItem` and `MenuDivider` instead.
- `IConstructor` is removed (deprecated since 3.43.0)
- `createReactRef` is removed in favor of React APIs (deprecated since 3.43.0)
- `getDisplayName` is removed (deprecated since 3.43.0)
- `LifecycleCompatPolyfill` type is removed (deprecated since 3.43.0)
- `Icon.SIZE_*`, `Drawer.SIZE_*`, `Spinner.SIZE_*` constants removed (deprecated since 3.44.1)
  - Use `IconSize`, `DrawerSize`, and `SpinnerSize`, respectively, instead
- `IconProps.iconSize` is removed (deprecated since 3.47.0)
  - Use the `size` prop on `<Icon>` instead.

# Miscellaneous improvements & enhancements

* `<ResizeSensor>` now supports React strict mode, but this means it must be stricter about its children, see [ResizeSensor 4.0 changes](https://github.com/palantir/blueprint/wiki/ResizeSensor-4.0-changes)
* `<Portal>` has switched to use the stable React context API instead of the legacy API. [See Portal 4.0 changes](https://github.com/palantir/blueprint/wiki/Portal-4.0-changes)
* `<Popover popoverRef>` prop now supports ref objects, not just ref callbacks
* `ButtonProps` / `AnchorButtonProps` now include HTML attributes for buttons, so you may create reusable components which render `<Button>` / `<AnchorButton>` and expose this props type (you no longer have to type union with `React.HTMLAttributes`, etc.)

# Not intended for this major version

* CSS Modules ([#248](https://github.com/palantir/blueprint/issues/248))
    * Will aim for 5.x release to support custom theming
* Removal of icon fonts
    * This was initially planned for 4.x and we started deprecating the icon fonts in Fall 2020. But it looks like we can continue supporting them with minimal visual breaks and maintenance cost by using the right tooling, such as [this icon font generation library](https://github.com/tancredi/fantasticon).


