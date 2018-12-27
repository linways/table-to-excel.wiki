V0.2.1 was using [protobi/js-xlsx](https://github.com/linways/table-to-excel/tree/V0.2.1) which is a fork of [SheetJS/js-xlsx](https://github.com/SheetJS/js-xlsx) with support for styles.  SheetJS/js-xlsx does not support styles in the opensource version and protobi/js-xlsx is not actively maintained.  So From V1.0.0 [linways/table-to-excel](https://github.com/linways/table-to-excel) uses [guyonroche/exceljs](https://github.com/guyonroche/exceljs) for creating valid Excel files.

## Breaking Changes

Since we no longer use js-xlsx, the main method for converting a HTML table to excel is changed to `TableToExcel.convert`. All the parameters are same.


