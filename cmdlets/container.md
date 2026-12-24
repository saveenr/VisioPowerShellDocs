# New-VisioContainer

The **New-VisioContainer** cmdlet drops a container master from a stencil onto the active page. Whatever shapes are **selected** when the cmdlet runs become members of the new container. It returns the new container shape.

A **container** in Visio is a special shape that visually groups other shapes: the contained shapes move with it, paste with it, and report it as their parent. Unlike a group, members can still be selected and edited individually.

## Syntax

```powershell
New-VisioContainer -Master <Master>
```

## Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `-Master` | `Master` | Yes | The container master to drop. Get it from a container stencil with [`Get-VisioMaster`](master/get-visiomaster.md). |

## Examples

### Wrap two shapes in a container

```powershell
Import-Module Visio

New-VisioApplication
New-VisioDocument

# Open a regular stencil and drop two rectangles
$basic_u = Open-VisioDocument "basic_u.vss"
$rect_m  = Get-VisioMaster "Rectangle" -Document $basic_u

$shape_a = New-VisioShape -Master $rect_m -Position (New-VisioPoint 2 2)
$shape_b = New-VisioShape -Master $rect_m -Position (New-VisioPoint 5 2)

# Open the container stencil and grab a container master
$cont_u    = Open-VisioDocument "SDCONT_U.VSSX"
$cont_m    = Get-VisioMaster "Plain" -Document $cont_u

# Select the shapes you want inside the container, then drop it
Select-VisioShape -Shapes $shape_a,$shape_b
$container = New-VisioContainer -Master $cont_m
```

## Notes

* The drop uses Visio's native container API, so the result is a real Visio container (`msvStructureType = "Container"`), not just a backdrop shape.
* At least one shape must be selected. With an empty selection the cmdlet fails with "Invalid parameter".
* Container stencil filenames vary by Visio version. `SDCONT_U.VSSX` is the typical Visio 2013+ Universal-units container stencil, and its masters have names such as `Plain`, `Notch` and `Classic`. In Visio 2010 the stencil is `SDCONT_U.VSS` and the masters are named `Container 1` and so on.

## On the C# side

These cmdlets wrap the [`client.Container`](https://saveenr.gitbook.io/visioautomation/visio-scripting/container) command group on the VisioAutomation gitbook. See [VisioScripting.Client](https://saveenr.gitbook.io/visioautomation/visioscripting/visio-scripting) for the full facade index.
