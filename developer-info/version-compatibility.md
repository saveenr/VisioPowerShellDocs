# Version compatibility

Per-release reference table for the [`Visio`](https://www.powershellgallery.com/packages/Visio) PowerShell module, mapping each version to the PowerShell editions it supports, the .NET runtime its bundled DLLs target, and the contemporaneous [`VisioAutomation2010`](https://www.nuget.org/packages/VisioAutomation2010/) NuGet release that ships inside the module. Use it to pick the right module version for a given environment, or to confirm whether an older module will load into a constrained PowerShell host.

For the matching .NET-side per-version matrix see the [VisioAutomation NuGet version compatibility](https://saveenr.gitbook.io/visioautomation/reference/version-compatibility) page.

## Modern era (changelog-tracked)

These versions are documented in [`VisioPowerShell/CHANGELOG.md`](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md). Every row's data is sourced from the corresponding git tag's `Visio.psd1` and `csproj`.

| Module version | Released | PowerShell host | Bundled DLL TFM | Visio PIA baseline | Bundled VisioAutomation2010 | Release notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `5.2.0` | 2026-12-22 | Windows PowerShell 5.1; PowerShell 7+ via the [Windows PowerShell compatibility shim](https://learn.microsoft.com/powershell/scripting/whats-new/module-compatibility) | `net472` | Visio 2010 PIA (v14) | `5.1.0` (matching commit) | [5.2.0 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#520---2026-12-22) |
| `5.1.0` | 2026-11-20 | Windows PowerShell 5.1; PowerShell 7+ via the [Windows PowerShell compatibility shim](https://learn.microsoft.com/powershell/scripting/whats-new/module-compatibility) | `net472` | Visio 2010 PIA (v14) | `5.0.0` (matching commit) | [5.1.0 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#510---2026-11-20) |
| `5.0.0` | 2026-11-01 | Windows PowerShell 5.1; PowerShell 7+ via the [Windows PowerShell compatibility shim](https://learn.microsoft.com/powershell/scripting/whats-new/module-compatibility) | `net472` | Visio 2010 PIA (v14) | `4.0.0` (matching commit) | [5.0.0 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#500---2026-11-01) |
| `4.8.0` | 2026-10-01 | Windows PowerShell 5.1; PowerShell 7+ via the [Windows PowerShell compatibility shim](https://learn.microsoft.com/powershell/scripting/whats-new/module-compatibility) | `net452` | Visio 2010 PIA (v14) | `3.2.0` (matching commit) | [4.8.0 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#480---2026-10-01) |
| `4.7.3` | 2026-09-30 | Windows PowerShell 5.1; PowerShell 7+ via the [Windows PowerShell compatibility shim](https://learn.microsoft.com/powershell/scripting/whats-new/module-compatibility) | `net452` | Visio 2010 PIA (v14) | `3.1.0` (matching commit) | [4.7.3 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#473---2026-09-30) |
| `4.7.2` | 2026-05-06 | Windows PowerShell 5.1; PowerShell 7+ via the [Windows PowerShell compatibility shim](https://learn.microsoft.com/powershell/scripting/whats-new/module-compatibility) | `net452` | Visio 2010 PIA (v14) | `3.0.0` (matching commit) | [4.7.2 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#472---2026-05-06) |
| `4.7.0` | 2026-05-06 | Windows PowerShell 5.1; PowerShell 7+ via the compatibility shim | `net452` | Visio 2010 PIA (v14) | `3.0.0` (matching commit) | [4.7.0 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#470---2026-05-06) |
| `4.6.1` | 2026-05-03 | Windows PowerShell 5.1; PowerShell 7+ via the compatibility shim | `net452` | Visio 2010 PIA (v14) | `2.6.0` (matching commit; tag only, not on nuget.org) | [4.6.1 changelog](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#461---2026-05-03) |

`5.2.0` is the current published release on [PSGallery](https://www.powershellgallery.com/packages/Visio). Like every version from `5.0.0`, it requires .NET Framework 4.7.2 on the host. That is built in to Windows 10 version 1809 and Windows Server 2019 and later; on older images, install .NET Framework 4.7.2 first, or stay on `4.8.0`.

### About the `Visio.psd1` `PowerShellVersion = '2.0'` claim

Release manifests before 4.7.3 declare `PowerShellVersion = '2.0'` and `CLRVersion = '4.0'`. These declarations predate the move to `net452` binaries. From 4.7.3 the manifest declares `PowerShellVersion = '5.1'` and no longer declares a CLR version; this change is recorded in the [4.7.3 changelog entry](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md#473---2026-09-30). Use Windows PowerShell 5.1 for the verified automation workflow. The shipping assemblies target .NET Framework 4.5.2 up to module 4.8.0, and .NET Framework 4.7.2 from 5.0.0.

## Pre-changelog era

Versions prior to `4.6.1` predate [`VisioPowerShell/CHANGELOG.md`](https://github.com/saveenr/VisioAutomation/blob/master/VisioAutomation_2010/VisioPowerShell/CHANGELOG.md). The data below is reconstructed from the [release-history page](release-history.md) and from inspecting historical commits; runtime details for these versions are best-effort.

| Module version | Released | Notes |
| :--- | :--- | :--- |
| `4.4.0` | 2021-11-22 | Added cmdlets for geometric primitives. |
| `4.0.0` | 2019-08-14 | Major cmdlet refactor; back-compat-breaking with the 3.x line. |
| `3.0.1` | 2019-03-09 | Package metadata update. |
| `3.0.0` | 2019-03-09 | Major cmdlet refactor. |
| `1.x` series (`1.1.11` through `1.2.211`) | various, pre-2019 | Bug fixes and small enhancements. Built against the older `net40` library. |

For the exact set of tags and their dates see the repo's [release tags](https://github.com/saveenr/VisioAutomation/releases) and [git history](https://github.com/saveenr/VisioAutomation/commits/master/).

## Constants across all versions

* **Visio version baseline** is **Visio 2010** (PIA major version 14). The bundled library's typed surface targets the 2010 PIA so it loads cleanly on any Visio install from 2010 onward; APIs added in later Visio versions are reachable through the underlying `IVisio` COM objects but are not surfaced as typed cmdlet parameters.
* **Bitness:** the bundled DLLs are AnyCPU. The PowerShell process that imports the module must match Visio's bitness, since COM activation goes through an in-process bridge. See [Visio version compatibility](../technical-notes/visio/README.md) for details.
* **License:** MIT. Records the `SevenPens` publishing identity from `4.7.0` onward (was `Saveen Reddy` on earlier releases); the license terms themselves are unchanged.

## Future TFM moves

The bundled libraries moved from `net452` to `net472` in module `5.0.0`, after Windows 10 LTSB 2016 left Extended Support on 2026-10-13. Modern Windows installs already include .NET Framework 4.7.2, so the practical impact is on locked-down enterprise images that are older than Windows 10 version 1809.

## See also

* [VisioAutomation NuGet version compatibility](https://saveenr.gitbook.io/visioautomation/reference/version-compatibility) (the matching matrix for the .NET library)
* [Release history](release-history.md) (per-version release notes for the PowerShell module)
* [Visio version compatibility](../technical-notes/visio/version-compatibility.md) (which Visio versions the module supports, independent of module version)
* [PowerShell version compatibility](../technical-notes/powershell/powershell-version-compatibility.md) (PowerShell host considerations)
* [`Visio` on PowerShell Gallery](https://www.powershellgallery.com/packages/Visio) (current published versions)
