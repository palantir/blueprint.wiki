[Full changelog of v4.0.0-beta.x and v4.0.0-rc.x releases here &rarr;](https://github.com/palantir/blueprint/wiki/4.0-pre-release-changelog)

## Major changes

* Modernized color palette
  * More "mature" grays, primary colors, and secondary colors
  * Improved component accessibility by meeting color contrast standards in accordance with WCAG 2.0 guidelines ([1.4.3 Minimum Contrast](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html))
* React 16.8+ required
* CSS namespace changed from `bp3-` to `bp4-`
* Icons build pipeline has been revamped, so icon font support is restored
  * See [Icons 4.0 changes](https://github.com/palantir/blueprint/wiki/Icons-4.0-changes) for more info

## Component visual design changes

Some components have visual design changes which deserve special mention and consideration during the upgrade. If you are applying custom CSS on top of these components, you should revisit those styles and ensure they are adapted for Blueprint v4.

### Text inputs

_Borders are more prominent to improve contrast_.

Before (light/dark):

<img width="229" alt="Screen Shot 2021-11-05 at 12 11 15 PM" src="https://user-images.githubusercontent.com/723999/140542489-4a7f99f1-657c-424c-a085-7df4179868bd.png">
<img width="231" alt="Screen Shot 2021-11-05 at 12 11 20 PM" src="https://user-images.githubusercontent.com/723999/140542488-1ae429ad-89c3-4538-9a8f-ac6168ea7d2e.png">

After (light/dark):

<img width="232" alt="image" src="https://user-images.githubusercontent.com/723999/157273407-582d7795-438f-4617-80ae-7c02a4edc959.png">
<img width="235" alt="image" src="https://user-images.githubusercontent.com/723999/157273461-1ece34a0-4a0d-4ae6-807b-5bf6d521e424.png">

### Control group borders

_Control groups now have a gap between their child elements_.

Before:

<img width="238" alt="image" src="https://user-images.githubusercontent.com/723999/173837384-1ccd3cd0-d584-46a9-8744-0a789ed4df22.png">

After:

<img width="251" alt="image" src="https://user-images.githubusercontent.com/723999/173837338-39c6d3d5-357c-4218-a9f4-1e6101b34737.png">

This change was necessitated by the updated border styles of text inputs, which make the old approach of placing these inputs directly next to buttons no longer visually coherent.


### Button with "warning" intent

_Text color is inverted to improve contrast_.

Before / After:

<img width="107" alt="Screen Shot 2021-11-05 at 12 05 10 PM" src="https://user-images.githubusercontent.com/723999/140541672-b697f5e4-4407-4c20-840b-2b72c66cc21b.png">
<img width="107" alt="Screen Shot 2021-11-05 at 12 05 33 PM" src="https://user-images.githubusercontent.com/723999/140541670-f697fb75-2db4-4105-8cf4-aeb890eb6cfb.png">

### MenuItem interactive styles

_Background is no longer inverted for hover / selection state_.

Before / After:

![2021-11-05 12 07 05](https://user-images.githubusercontent.com/723999/140541942-2c12c0c5-62ac-42ca-9e26-47041bae90a7.gif)
![2021-11-05 12 07 31](https://user-images.githubusercontent.com/723999/140541949-d5743e55-b181-4e28-bf14-126f42073ec9.gif)


## Removal/migration of deprecated APIs

### core

- `IKeyWhitelist` and `IKeyBlacklist` are removed (deprecated since 3.30.0)
  - Use `KeyAllowlist` / `KeyDenylist` instead.
- `Utils.safeInvoke` and `Utils.safeInvokeOrValue` are removed (deprecated since 3.32.0)
  - Use TypeScript optional call operator `?.()` instead ([available since TS 3.7](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html)).
- `Utils.createReactRef` is removed (deprecated since 3.43.0)
  - Use `React.createRef`, `React.useRef`, `React.forwardRef()` instead
- `IDrawerProps.vertical` is removed (deprecated since 3.15.0)
  - Use the `position` prop on `<Drawer>` instead.
- `<HTMLTable>` component `small` prop is removed (deprecated since 3.6.0)
  - Use the `condensed` prop instead.
- `Menu.Item` and `Menu.Divider` are removed (deprecated since 3.38.0, see [#3829](https://github.com/palantir/blueprint/issues/3829))
  - Use `MenuItem` and `MenuDivider` instead.
- `LifecycleCompatPolyfill` type is removed (deprecated since 3.43.0)
- `Icon.SIZE_*`, `Drawer.SIZE_*`, `Spinner.SIZE_*` constants removed (deprecated since 3.44.1)
  - Use `IconSize`, `DrawerSize`, and `SpinnerSize`, respectively, instead
- `Classes.FIXED_POSITIONING_CONTAINING_BLOCK` is removed (deprecated since 3.45.0; this was only required for `<ContextMenu2>` positioning for a very brief period of time)
