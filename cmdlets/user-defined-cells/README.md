# User-defined cells

A shape's ShapeSheet has a **User-Defined Cells** section: a list of named cells you can use as your own variables in formulas elsewhere on the shape. Each entry has a `Value` formula and an optional `Prompt` (description). They behave like custom properties but are intended for the shape's internal logic rather than the UI.

* [`Get-VisioUserDefinedCell`](get-visiouserdefinedcell.md): read the user-defined cells on one or more shapes.
* [`Set-VisioUserDefinedCell`](set-visiouserdefinedcell.md): add or update a named cell.
* [`Remove-VisioUserDefinedCell`](remove-visiouserdefinedcell.md): delete a named cell.

For UI-facing properties (Name / Value / Label / Prompt / Type / Format etc., shown in Visio's Shape Data window), see [Custom properties](../custom-properties/README.md) instead.

## On the C# side

These cmdlets wrap the [`client.UserDefinedCell`](https://saveenr.gitbook.io/visioautomation/visio-scripting/user-defined-cell) command group on the VisioAutomation gitbook. See [VisioScripting.Client](https://saveenr.gitbook.io/visioautomation/visioscripting/visio-scripting) for the full facade index.
