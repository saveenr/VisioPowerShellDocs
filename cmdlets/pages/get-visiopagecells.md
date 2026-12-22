# Get-VisioPageCells

The **Get-VisioPageCells** cmdlet reads ShapeSheet cells from the PageSheet of one or more pages and returns the result as a `System.Data.DataTable`. The table has one row per page and an extra `PageID` column to tell them apart. The IDs work with [`Get-VisioPage -ID`](get-visiopage.md).

> **Unreleased:** added after module 5.1.0. `-Cell` accepts the wildcards `*` and `?`. A pattern that matches no cell is an error. In module 5.1.0 and earlier, use full names: every wildcard fails with "Invalid cell names".

## Syntax

```powershell
Get-VisioPageCells [[-Page] <Page[]>] [-Cell <String[]>] [-Results]
                   [-ResultType <ResultType>]
```

## Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `-Page` | `Page[]` | No (positional 0) | Pages to read from. If omitted, the active page is used. |
| `-Cell` | `String[]` | No | One or more cell names to read, for example `PageWidth`. The names are the properties of the object that [`New-VisioPageCells`](new-visiopagecells.md) creates. Accepts wildcards (`*`, `?`) after module 5.1.0. If omitted, every known cell is returned. |
| `-Results` | `SwitchParameter` | No | Return resolved cell values instead of formulas. |
| `-ResultType` | `ResultType` | No | When `-Results` is set, the .NET type of returned values: `String` (default), `Double`, `Int`, or `Bool`. |

## Examples

### Read all known cells of the active page

```powershell
Get-VisioPageCells
```

### Read the size of every page

```powershell
$pages = Get-VisioPage
Get-VisioPageCells -Page $pages -Cell PageWidth,PageHeight -Results -ResultType Double
```

### Read cells by wildcard (unreleased)

```powershell
# every cell whose name starts with Page
Get-VisioPageCells -Cell "Page*"
```

## See also

* [Set-VisioPageCells](set-visiopagecells.md)
* [New-VisioPageCells](new-visiopagecells.md)
* [PageCells](../pagecells.md)
