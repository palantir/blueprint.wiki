# Blueprint 2.0

Blueprint 2.0 features JavaScript API refactors, smaller & more modular packages, and very few changes to the CSS API.

Keep reading below for the highlights, a full changelog, and a recommended migration path.

## 🔆 Highlights

- The minimum version of React is now 16.2.0.
- The minimum version of TypeScript is now 2.3 for the declaration files.
- `Portal` now uses React 16's built-in Portal functionality instead of `ReactDOM.unstable_renderSubtreeIntoContainer`.
- Icons are now rendered as SVGs by default (support for the icon font remains, but will be removed in the next major version).
  - This also means that you can _provide your own SVG icons for all components_.
- `Popover2` is now the default `Popover`. It uses [Popper.js](https://popper.js.org/) instead of [Tether](http://tether.io/), which provides much better auto-positioning capabilities and solves a number of outstanding bugs out-of-the-box.
- All Labs components (in `@blueprintjs/labs`) have been moved into separate packages so that you no longer have to deal with the `0.x` version range for many components that are used widely in production.

## 📝 Full changelog

Breaking changes are highlighted with icons:

- ⚠️ indicates deprecations which produced warnings in Blueprint 1.x.
- 🔥 indicates new breaks that will likely require your attention during the upgrade.
  - Many of these are renames which are handled automatically by the 2.0 upgrade script.
- 🎨 indicates CSS layout breaks which may affect you if you have customized the styling & layout of Blueprint components directly.

### All packages

- A small set of ES6 shims are required by all Blueprint libraries: `Map`, `Set`, `Array.from`, `Array.fill`
- All component displayNames use `Blueprint2` prefix for easier debugging (#2052)
- Add `sideEffects: "false"` to `package.json` manifests for Webpack 4 tree-shaking support (#2051)
- Ensure `className` prop is supported for all components (#1950)
- :fire: `.css`, `.js`, `.sass`, and `.less` files are now output in the `/lib/` folder in the distributed packages instead of `/dist/` (#2002)
  - Note: the web-ready bundles (e.g. `core.bundle.js`) for unpkg CDN consumption are still output in `/dist/`
- :fire: React component factories have been removed for all components (#1938)
- 🔥 Support for long icon names (those prefixed with `pt-icon-`) has been removed in all component APIs (#2072).
- :fire: Prop rename: `iconName` &rarr; `icon` (#2070)
  - `icon` prop now accepts `JSX.Element` in addition to an `IconName` so you can provide your own SVG icon set

### `@blueprintjs/core`

- :art: Upgrade to normalize.css v7 (#1886)
- Upgrade to dom4 v2 (#2043)
- Remove Sass dependency on Bourbon (#1883)
- Switch default recommended shims from `es6-shim` to `core-js` (#2043)
- `Toaster` supports `children` prop for controlled usage (#2048)
- 🔥 `Toaster` `.update(key, props)` method has been replaced by single `.show(props, key?)` method (#1962)
- `Overlay` improved support for nested Overlays (#2033)
- `Label` renders a `<label>` instead of a `<div>` (#1972)
- `Menu` support for smart submenu positioning using `Popover` (#2053)
  - :fire: `MenuItem` `submenuViewportMargins` and `useSmartPositioning` have been removed; their functionality is enabled by default
- `Tabs2` components have become the default `Tabs` (#1900)
- :art: `Breadcrumbs` CSS refactor to remove `float` and use flex box (#2065)
- :art: `MenuItem` CSS refactor to use flex box (#2077)
- :art: `Button` & `ButtonGroup` CSS refactor to use flex box (#2077)
- :art: `TagInput` CSS refactor to use flex box (#2086)
- :fire: Prop rename: `inline=X` &rarr; `usePortal=!X` (#2045)
  - note that the semantics of this prop have been reversed: `inline={true}` is now `usePortal={false}`, and vice-versa
  - the purpose of this rename is to make its meaning obvious, and to de-conflict with CSS's `inline` term meaning "on the same line"
- Fixed `HotkeysTarget` and `ContextMenuTarget` decorators to no longer mutate existing classes but rather act as higher-order components (#1914)
- Added `TagInput` component from labs (#1881)

### `@blueprintjs/icons`

- __New__ package for icon resources and CSS.
- :fire: Make sure to import `@blueprintjs/icons/lib/css/blueprint-icons.css` to retain icons support during the upgrade.

### `@blueprintjs/datetime`

- :art: Upgrade `react-day-picker` dependency to `7.x` (#2055)
- :warning: `DateInput` removed support for deprecated `popoverPosition` prop (#2073)
- `DateRangePicker` shows new shortcuts "Yesterday" and "Today" when `allowSingleDayRange` is enabled (#2025)

### `@blueprintjs/table`

- :fire: This package no longer imports `es6-shim` automatically, so you may polyfill the necessary ES features however you wish (see the Usage section on the documentation home page for more details).
- :fire: Various prop renames for consistency and clarity (#1890)
- :warning: Removed deprecated props (#2073)
  - `ColumnHeaderCell` `enableColumnInteractionBar`
  - `HeaderCell` `menu`
  - `ColumnHeaderCell` `enableColumnInteractionBar`: deprecated since blueprintjs/table v1.27.0; pass this prop to `Table` instead.
  - `HeaderCell` `menu`: deprecated since v1.17.0; use `menuRenderer` instead.
- :warning: Removed deprecated top-level utility functions. These should be imported from `@blueprintjs/core` instead (#2073)
  - `arraysEqual`
  - `deepCompareKeys`
  - `getDeepUnequalKeyValues`
  - `getShallowUnequalKeyValues`
  - `shallowCompareKeys`

### `@blueprintjs/select`

- __New__ package for `Select`, `MultiSelect`, `QueryList`, and `Omnibar` (formerly `Omnibox`) components from labs
- 🔥 `Omnibox` renamed to `Omnibar`
- 🔥 major refactor to `itemRenderer` syntax: `(item: T, itemProps: IItemRendererProps) => JSX.Element | null` (#1877)
  - prop definition moved to `QueryList` so all select components support it in the same way
  - two arguments instead of one allowed for removal of generic argument on props bag
  - `itemRenderer` receives `modifiers` object which contains `active`, `disabled`, `matchesPredicate` flags (with more to come in the future)

### `@blueprintjs/timezone`

- __New__ package for timezone-related datetime components.
- Currently contains only `TimezonePicker` (which used to live in labs)

### `@blueprintjs/docs-theme`

- Renamed from `@blueprintjs/docs` to more accurately reflect the package contents.

## Migration Path

- Use the provided migration script to refactor Sass, JS, and TS code automatically to address some of the API breaks.
- If you are using labs components:
  - First upgrade to `@blueprintjs/labs@~0.15.3`, which re-exports all the components which have been moved to other packages.
  - Then refactor your `@blueprintjs/labs` imports statements to import from `@blueprintjs/core` or `@blueprintjs/select` accordingly.
