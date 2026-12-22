# Set-VisioShapeCells

The **Set-VisioShapeCells** cmdlet writes a `ShapeCells` object (or an array of them) to the ShapeSheet of one or more shapes. Create the object with [New-VisioShapeCells](new-visioshapecells.md) and set the properties you care about; cells you leave unset are not changed.

All updates run inside a single undo scope.

## Syntax

```powershell
Set-VisioShapeCells [-Cells] <ShapeCells[]> [-Shape <Shape[]>]
                    [-BlastGuards] [-TestCircular]
```

## Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `-Cells` | `ShapeCells[]` | Yes (positional 0) | One or more populated `ShapeCells` objects to write. A single object is applied to every target shape. An array is matched to the shapes by position, and starts again from the first entry if it is shorter than the list of shapes. |
| `-Shape` | `Shape[]` | No | Shapes to update. If omitted, the active selection is used. |
| `-BlastGuards` | `SwitchParameter` | No | Overwrite cells protected by a `GUARD()` formula. |
| `-TestCircular` | `SwitchParameter` | No | Enable the circular-reference check during the write. |

## Examples

### Update the current selection

```powershell
$cells = New-VisioShapeCells
$cells.FillForeground = "rgb(255,0,0)"

Set-VisioShapeCells -Cells $cells
```

### Give shapes alternating colors

```powershell
$red = New-VisioShapeCells
$red.FillForeground = "rgb(255,0,0)"

$blue = New-VisioShapeCells
$blue.FillForeground = "rgb(0,0,255)"

$shapes = Get-VisioShape
Set-VisioShapeCells -Cells $red,$blue -Shape $shapes
```

## See also

* [New-VisioShapeCells](new-visioshapecells.md)
* [Get-VisioShapeCells](get-visioshapecells.md)
* [Shape cells](working-with-shape-cells.md): end-to-end query/update example.
* [Set-VisioShapeCells for text](format-text.md)
