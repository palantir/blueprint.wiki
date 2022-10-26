To prepare for the [Popover changes coming in Blueprint v5.0](https://github.com/palantir/blueprint/wiki/Popover2-migration), we're providing "v2" variants of @blueprintjs/table components which use Popover2 instead of Popover. Migrate to these now in order to ensure a smooth migration path.

These components are available in the existing [__@blueprintjs/table__ package](https://blueprintjs.com/docs/#table):

### JSONFormat2

Replacement for [JSONFormat](https://blueprintjs.com/docs/#table/features.formatting), with notable changes (these also apply to TruncatedFormat2):
- There is no more `.bp4-popover-wrapper` element. If you use custom styling on top of the default Blueprint Cell and/or JSONFormat component styles, you may need to visually test your DOM layout inside the cell to make sure the removal of this element does not break styling (but this is very unlikely).

That's it. The props interface is the same as JSONFormat.

### TruncatedFormat2

Replacement for [TruncatedFormat](https://blueprintjs.com/docs/#table/features.formatting), with the [same notable changes changes as JSONFormat2](#jsonformat2).