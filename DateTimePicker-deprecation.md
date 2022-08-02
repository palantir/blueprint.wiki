[DateTimePicker](https://blueprintjs.com/docs/#datetime/datetimepicker) has been deprecated for a very long time (since @blueprintjs/datetime v3.2.0) and will be removed in v5.0. Its replacement is simply the [DatePicker](https://blueprintjs.com/docs/#datetime/datepicker) component available in the same package.

## DateTimePicker &rarr; DatePicker

Simply replace `<DateTimePicker>` with `<DatePicker timePrecision="minute">` (replace with the time precision of your choice). [TimePicker](https://blueprintjs.com/docs/#datetime/timepicker) props may be customized via `timePickerProps`, same as before.