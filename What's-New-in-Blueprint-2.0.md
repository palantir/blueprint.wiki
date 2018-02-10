# Blueprint 2.0

Blueprint 2.0 features JavaScript API refactors, smaller & more modular packages, and very few changes to the CSS API.

Keep reading below for the highlights, a full changelog, and a recommended migration path.

## 🔆 Highlights

- The minimum version of React is now 16.2.
- The minimum version of TypeScript for the declaration files is now 2.3.
- `Portal` now uses React 16's built-in Portal functionality instead of `ReactDOM.unstable_renderSubtreeIntoContainer`.
- `Icon` now renders SVG elements and is used in all Blueprint components.
  - This also means that you can _provide your own SVG icons for all components_.
  - Support for the icon font remains, but will be removed in the next major version.
- `Popover2` is now the default `Popover`. It uses [Popper.js](https://popper.js.org/) instead of [Tether](http://tether.io/), which provides much better auto-positioning capabilities and solves a number of outstanding bugs out-of-the-box.
- All Labs components (in `@blueprintjs/labs`) have been moved into separate packages so that you no longer have to deal with the `0.x` version range for many components that are used widely in production.

## 📝 Full changelog

Breaking changes are highlighted with icons:

- 🔥 indicates new breaks that will likely require your attention during the upgrade.
  - Many of these are renames which are handled automatically by the 2.0 upgrade script.
- ⚠️ indicates deprecations which produced warnings in Blueprint 1.x.
- 🎨 indicates CSS layout breaks which may affect you if you have customized the styling & layout of Blueprint components directly.

### All packages

- 🔥 A small set of ES6 features are used by all Blueprint libraries: `Map`, `Set`, `Array.from`, `Array.fill` (similar to [React 16 itself](https://reactjs.org/blog/2017/09/26/react-v16.0.html#javascript-environment-requirements))
  - If you need to support older browsers that don't have these features built-in, you will need to polyfill them. See an example of this here: [test-commmons/polyfill.js](https://github.com/palantir/blueprint/blob/develop/packages/test-commons/polyfill.js)
- 🔥 `.css`, `.js`, `.sass`, and `.less` files are now output in the `/lib/` folder in the distributed packages instead of `/dist/` (#2002)
  - Note: the web-ready bundles (e.g. `core.bundle.js`) for unpkg CDN consumption are still output in `/dist/`
- 🔥  React component factories (`DialogFactory`) have been removed for all components (#1938)
- 🔥  Support for long icon names (those prefixed with `pt-icon-`) has been removed in all component APIs (#2072)
  - 🛠 This refactor is handled by the upgrade script
  - SVG files in the root `resources/icons/` directory have also been stripped of the `pt-icon-` prefix in their filenames
- 🔥  Prop rename: `iconName` &rarr; `icon` (#2070)
  - 🛠 This refactor is handled by the upgrade script
  - `icon` prop now accepts `JSX.Element` in addition to an `IconName` string so you can provide your own SVG icon set
- All component displayNames use `Blueprint2` prefix for easier debugging (#2052)
- Add `sideEffects: "false"` to `package.json` manifests for Webpack 4 tree-shaking support (#2051)
- Ensure `className` prop is supported for all components (#1950)
- Most enums now use string values to ease debugging (#1921)
  - in TypeScript, the enum types are still required (`intent="primary"` will produce a compiler error)

### `@blueprintjs/core`

- :package: Dependency changes
    - 🎨 Upgrade to normalize.css v7 (#1886)
    - Upgrade to dom4 v2 (#2043)
    - Remove Sass dependency on Bourbon (#1883)
- `Button` & `ButtonGroup`
    - New `alignText` prop and `Alignment` enum (#2089, #2096)
    - `text` now accepts `React.ReactNode` (any single React renderable) instead of only `string` (#2088)
    - 🎨 CSS refactor to use flex box (#2078)
    - 🎨 Remove dividers from minimal button groups (#2098)
- `Icon` renders SVG paths
    - 🔥 Component now renders `svg.pt-icon` instead of `span.pt-icon-standard` (#2028)
    - 🔥 support for "long" icon names `pt-icon-<name>` has been removed; only the short `<name>` syntax is supported (#2072)
    - :star: `iconName` &rArr; `icon` and now accepts `JSX.Element | IconName` for custom icons (#2070)
    - `standard`/`large` size switching is now automatic based on `iconSize` prop value
    - All Blueprint components now render `Icon` components instead of CSS classes (#20365)
    - See `@blueprintjs/icons` section below for more information
- `MenuItem`
    - 🔥 Removed `submenuViewportMargins` and `useSmartPositioning` prop (#2053)
        - their functionality is enabled by default
    - 🔥 Removed rarely-used `submenu` prop (#2087)
        - now the only way to create a submenu is to nest `<MenuItem>` children
    - :star: smart submenu positioning is now handled by `Popover` and it is much better (#2053)
    - support for all HTML `<a>` props (#2087)
    - add `multiline` prop to disable ellipsis truncation (#2077)
    - `text` prop now accepts `React.ReactNode` (any single React renderable) instead of `string` (#2088)
    - 🎨 CSS refactor to use flex box (#2077)
        - this fixes many layout problems; most notably the text will never cover the label!
- `TagInput`
    - 🔥 Moved component into core from labs package (#1881)
    - Added `inputRef` prop for consistency with `InputGroup` (#2034)
    - 🎨 `TagInput` CSS refactor to use flex box (#2086)
        - Custom CSS will likely be required for anything other than a button or spinner in `rightElement`
- `Toaster`
    - 🔥 single `toaster.show(props, key?)` method replaces `toaster.update(key, props)` (#1962)
    - `children` are rendered after state toasts for controlled usage (#2048)
- `Toast`
    - `message` now accepts JSX
    - `children` can be used instead of `message` (and accepts JSX)
    - 🎨 CSS refactor to use better flex box (#2069)
- 🔥  Prop rename: `inline=X` &rarr; `usePortal=!X` (#2045)
    - affects `Dialog`, `Overlay`, `Popover`, `Tooltip`, `Toaster`
    - note that the semantics of this prop have been reversed: `inline={true}` is now `usePortal={false}`, and vice-versa
    - the purpose of this rename is to make its meaning obvious, and to de-conflict with CSS's `inline` term meaning "on the same line"
- 🔥 `NavbarGroup` `align` prop uses new `Alignment` enum (#2096)
- 🔥 `.pt-table` is now `.pt-html-table` (see note in table package below) (#1906)
    - 🛠 This refactor is handled by the upgrade script.
    - its modifiers are also scoped: `.pt-html-table-striped` and `.pt-html-table-bordered`
    - `Classes` constants have also changed: `Classes.HTML_TABLE`, etc.
- ⚠️ `Tabs2` components have become the default `Tabs` (#1900)
- `Alert` added `canEscapeKeyCancel`, `canOutsideClickCancel`, `onClose`, `transitionDuration` props (#2102)
- `Label` renders a `<label>` instead of a `<div>` (#1972)
- `Overlay` improved support for nested Overlays (#2033)
- `HotkeysTarget` and `ContextMenuTarget` decorators no longer mutate existing classes but rather act as higher-order components (#1914)
- 🎨 `Breadcrumbs` CSS refactor to remove `float` and use flex box (#2065)

### `@blueprintjs/datetime`

- 🎨 Upgrade `react-day-picker` dependency to `7.x` (#2055)
- ⚠️ `DateInput` removed support for deprecated `openOnFocus` and `popoverPosition` props (#1917, #2073)
- `DateRangePicker` shows new shortcuts "Yesterday" and "Today" when `allowSingleDayRange` is enabled (#2025)

### `@blueprintjs/icons`

- :package: __New__ package for icon resources and CSS.
- 🔥 Make sure to import `@blueprintjs/icons/lib/css/blueprint-icons.css` to retain icons support during the upgrade.
- 🔥 `IconClasses` has been replaced with `IconNames` (and now lives in this new package) (#2097)
    ```diff
    - className={IconClasses.AIRPLANE}
    + className={Classes.iconClass(IconNames.AIRPLANE)}
    ```
- 🔥 support for "long" icon names `pt-icon-<name>` has been removed from `IconName` union type; only the short `<name>` syntax is supported (#2072)
    ```diff
    - iconName={IconClasses.GLOBE}
    + icon={IconNames.GLOBE}
    ```
- This package exports the following symbols:
    - `IconContents` map of `NAME` to unicode character
    - `IconName` string literal union type of all known icon names
    - `IconNames` map of `NAME` to `IconName` string literal
    - `IconSvgPaths16` and `IconSvgPaths20` for SVG icons (used by core's `Icon` component)
- Renamed some keys in `resources/icons.json` (#2084)
    - see PR for details if you use this file

### `@blueprintjs/labs`

- :package: This package no longer contains any components of its own as they've all moved to core, select, or timezone.
- ⚠️ This package still re-exports former labs components until its next minor version release (to ease migration).

### `@blueprintjs/table`

- 🔥 This package no longer imports `es6-shim` automatically, so you may polyfill the necessary ES features however you wish (see the Usage section on the documentation home page for more details).
- 🔥 `.bp-` prefix changed to `.pt-` for consistency with other packages (#1906)
- 🔥 Various prop renames for consistency and clarity (#1890)
- ⚠️ Removed deprecated props (#2073)
  - `ColumnHeaderCell` `enableColumnInteractionBar`
  - `HeaderCell` `menu`
  - `ColumnHeaderCell` `enableColumnInteractionBar`: deprecated since blueprintjs/table v1.27.0; pass this prop to `Table` instead.
  - `HeaderCell` `menu`: deprecated since v1.17.0; use `menuRenderer` instead.
- ⚠️ Removed deprecated top-level utility functions. These should be imported from `@blueprintjs/core` instead (#2073)
  - `arraysEqual`
  - `deepCompareKeys`
  - `getDeepUnequalKeyValues`
  - `getShallowUnequalKeyValues`
  - `shallowCompareKeys`
- ⚠️ Removed obsolete (unused but exported) `RoundSize` component #1997

### `@blueprintjs/select`

- __New__ package for `Select`, `MultiSelect`, `QueryList`, and `Omnibar` (formerly `Omnibox`) components from labs
- 🔥 `Omnibox` renamed to `Omnibar` (#1882)
- 🔥 Major refactor to `itemRenderer` syntax: `(item: T, itemProps: IItemRendererProps) => JSX.Element | null` (#1877)
  - prop definition moved to `QueryList` so all select components support it in the same way
  - two arguments instead of one allowed for removal of generic argument on `itemProps`
  - `itemRenderer` receives `modifiers` object which contains `active`, `disabled`, `matchesPredicate` flags (with more to come in the future)
- Added type aliases for `ItemRenderer<T>`, `ItemPredicate<T>` and `ItemListPredicate<T>` (#2090)

### `@blueprintjs/timezone`

- __New__ package for timezone-related datetime components.
- Currently contains only `TimezonePicker` (which used to live in labs)

### `@blueprintjs/docs-theme`

- Renamed from `@blueprintjs/docs` to more accurately reflect the package contents.
- Known code entities in prop documentation automatically become links to view that interface in a new API browser dialog (#2041)

## Migration Path

- Use the provided migration script to refactor Sass, JS, and TS code automatically to address some of the API breaks.
- If you are using labs components:
  - First upgrade to `@blueprintjs/labs@~0.15.3`, which re-exports all the components which have been moved to other packages.
  - Then refactor your `@blueprintjs/labs` imports statements to import from `@blueprintjs/core` or `@blueprintjs/select` accordingly.
- If you publish a library that depends on Blueprint:
  - You are recommended to upgrade your minimum dependencies to React 16 and Blueprint 2 and release a major version of your library.
