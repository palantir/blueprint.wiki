Context menu
- The table component has been updated to use the [new ContextMenu API in 4.0](https://github.com/palantir/blueprint/wiki/ContextMenu2-migration).
- `bodyContextMenuRenderer` can no longer disable the context menu if it returns `undefined`. Instead, use the new `enableBodyContextMenu` prop.