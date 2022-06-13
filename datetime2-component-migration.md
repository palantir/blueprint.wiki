To prepare for the [Popover changes coming in Blueprint v5.0](https://github.com/palantir/blueprint/wiki/Popover2-migration), we're providing "v2" variants of @blueprintjs/datetime and @blueprintjs/timezone components which use Popover2 instead of Popover. Migrate to these now in order to ensure a smooth migration path.

These components are available in the new [__@blueprintjs/datetime2__ package](https://blueprintjs.com/docs/#datetime2):

### [DateInput2](https://blueprintjs.com/docs/#datetime2/date-input2)

Replacement for [DateInput](https://blueprintjs.com/docs/#datetime/dateinput).

> TODO(adahiya)

### [TimezoneSelect](https://blueprintjs.com/docs/#datetime2/timezone-select)

Replacement for [TimezonePicker](https://blueprintjs.com/docs/#timezone/timezone-picker), with notable changes:
- Component name has changed to better match semantic naming patterns of other Blueprint components:
  - It is a specialized _select_ component, not a _picker_ component.
  - Note that we use the term "picker" to refer to DatePicker / DateRangePicker, which do not rely on popovers.
- Component uses Select2 instead of Select, so there are some DOM changes &mdash; see [Select2 migration](https://github.com/palantir/blueprint/wiki/select-component-migration#select2) for more info.
- New prop `fill` matches behavior of `<Select fill>`.
- New prop `valueDisplayFormat` controls how the selected timezone label will be rendered in the default button target (if `children` is left undefined).
- The type of `popoverProps` has changed to `Popover2Props`, which means a few properties have changed. See [Popover2 migration](https://github.com/palantir/blueprint/wiki/Popover2-migration#notable-changes-compared-to-popover) for more info.
  - popover positioning may be specified with "placement" or "position"
  - `boundary` has been replaced with `rootBoundary`, which better matches popper.js' definition of what a "boundary" is
  - `modifiers` type has changed
  - `targetClassName` and `targetTagName` properties have been removed
