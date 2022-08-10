Hotkeys
- The table component has been updated to use the new [hotkeys API](https://github.com/palantir/blueprint/wiki/HotkeysTarget-&-useHotkeys-migration), so you must configure a `<HotkeysProvider>` in the React tree where you use a table.

Context menu
- The table component has been updated to use the [new ContextMenu API in 5.0](https://github.com/palantir/blueprint/wiki/ContextMenu2-migration).
- `bodyContextMenuRenderer` can no longer disable the context menu if it returns `undefined`. Instead, use the new `enableBodyContextMenu` prop.