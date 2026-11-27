# PowerShell Style Guide

**Target:** PowerShell 7 (`pwsh`), with Windows 11 as the primary platform.  
**Also covered:** PowerShell 7 on Linux and macOS, Windows/Linux/macOS Arm64, and Windows PowerShell 5.1 compatibility.  
**Audience:** Engineers and implementation agents writing, reviewing, testing, and maintaining production PowerShell scripts and modules.  
**Status:** Repository guidance; not an official Microsoft style standard.  
**Read first:** This repository's [code quality and maintenance standard](README.md). Its requirements for correctness, boundaries, tests, and honest verification apply here too.

## Table of contents

1. [Background and governing principles](#1-background-and-governing-principles)
2. [Supported platforms and runtime contract](#2-supported-platforms-and-runtime-contract)
3. [Script entry points and execution](#3-script-entry-points-and-execution)
4. [Layout, whitespace, and naming](#4-layout-whitespace-and-naming)
5. [Quoting, expansion, and parsing](#5-quoting-expansion-and-parsing)
6. [Types, comparisons, and null](#6-types-comparisons-and-null)
7. [Arrays, dictionaries, and object output](#7-arrays-dictionaries-and-object-output)
8. [Pipelines and output streams](#8-pipelines-and-output-streams)
9. [Functions, parameters, and command design](#9-functions-parameters-and-command-design)
10. [Errors, exit codes, and cleanup](#10-errors-exit-codes-and-cleanup)
11. [Calling native programs](#11-calling-native-programs)
12. [Paths, files, and filesystem safety](#12-paths-files-and-filesystem-safety)
13. [Text, encodings, JSON, and CSV](#13-text-encodings-json-and-csv)
14. [HTTP, APIs, and network operations](#14-http-apis-and-network-operations)
15. [Processes, services, and Windows automation](#15-processes-services-and-windows-automation)
16. [Security, trust boundaries, and secrets](#16-security-trust-boundaries-and-secrets)
17. [Cross-platform PowerShell: Linux and macOS](#17-cross-platform-powershell-linux-and-macos)
18. [Arm64 and native dependencies](#18-arm64-and-native-dependencies)
19. [Windows PowerShell 5.1 compatibility](#19-windows-powershell-51-compatibility)
20. [Structure, responsibility, and modules](#20-structure-responsibility-and-modules)
21. [Performance and resource use](#21-performance-and-resource-use)
22. [Concurrency, jobs, and remoting](#22-concurrency-jobs-and-remoting)
23. [Help, comments, and documentation](#23-help-comments-and-documentation)
24. [Static analysis, tests, and debugging](#24-static-analysis-tests-and-debugging)
25. [Packaging, deployment, and repeatability](#25-packaging-deployment-and-repeatability)
26. [Complete script pattern](#26-complete-script-pattern)
27. [Agent implementation and review checklist](#27-agent-implementation-and-review-checklist)
28. [Reference library](#28-reference-library)

## 1. Background and governing principles

PowerShell is a shell, a scripting language, and a .NET-based object pipeline. A cmdlet typically emits objects; an external executable ordinarily emits bytes/text and an exit code. These are **different execution models**. Do not copy Bash's textual-pipeline assumptions or Python's `return` semantics into PowerShell.

**Priority order:** correctness and safe side effects; explicit failure handling; readable control/data flow; stable interfaces; verified cross-platform behavior; then formatting. Prefer the smallest design that keeps ownership and contracts clear. A long but coherent operation is not automatically a god function. Splitting it across unrelated helpers does not repair coupling.

**Required:**

- Define the minimum PowerShell version, supported operating systems and architectures, privilege requirements, external dependencies, and expected outputs **before** implementation.
- Use `pwsh` for new scripts. Specify `powershell.exe` only when the 5.1 runtime is intentionally required.
- Separate **data output**, **diagnostics**, and **process status**. Callers must never mistake diagnostic text for returned data or a failed step for success.
- Make destructive actions intentional, bounded, and testable. Handle reruns, partial writes, interruption, and cleanup.
- Prefer native PowerShell/.NET behavior when it is clear and portable; prefer a genuine external tool when it is the better tool. Do not reject dependencies dogmatically.
- Test on the actual runtime and OS. A clean parse, linter pass, or Windows-only test does not establish Linux/macOS or Arm64 correctness.

**Avoid:** giant scripts with shared mutable globals; implicit environment assumptions; unbounded retries; blanket `catch {}`; `Invoke-Expression` used as argument passing; broad refactors to satisfy style alone.

Sources: [Microsoft — PowerShell overview](https://learn.microsoft.com/en-us/powershell/scripting/overview), [Microsoft — running commands](https://learn.microsoft.com/en-us/powershell/scripting/learn/shell/running-commands), [repository-wide review standard](README.md).

## 2. Supported platforms and runtime contract

### 2.1 Know which PowerShell is running

PowerShell 7 is launched as `pwsh` and runs on modern .NET. Windows PowerShell 5.1 is launched as `powershell.exe` and runs on .NET Framework. They install side by side; the executable name is part of the compatibility contract. Do not assume that a Windows terminal tab or CI runner uses the intended one.

```powershell
$PSVersionTable.PSVersion
$PSVersionTable.PSEdition       # Core in PowerShell 7; Desktop in 5.1
$PSHOME
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
[System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture
```

For scripts that require 7.4 or newer:

```powershell
#Requires -Version 7.4
#Requires -PSEdition Core
```

`#Requires` is evaluated before the script runs. Use an explicit minimum only for features actually required; prefer a supported, maintained PowerShell 7 release for deployments. **Do not** hard-code a specific patch release unless compatibility or security requirements demand it.

### 2.2 Establish a compatibility matrix

| Runtime | Intended role | Critical checks |
| --- | --- | --- |
| `pwsh` 7 on Windows 11 x64 | Primary | Native executable quoting, PowerShell modules, long/Unicode paths, non-admin behavior |
| `pwsh` 7 on Windows 11 Arm64 | Supported when declared | Process vs OS architecture, native module/DLL/executable architecture |
| `pwsh` 7 on Linux x64/Arm64 | Supported when declared | Filename and environment case, Unix permissions, filesystem layout, dependencies |
| `pwsh` 7 on macOS Intel/Apple Silicon | Supported when declared | Filesystem/permission behavior, shell startup, notarization/quarantine for delivery |
| `powershell.exe` 5.1 | Explicit legacy target only | .NET Framework, UTF-8 BOM, module/API differences, native quoting, removed 7.x features |

Support varies with the PowerShell release and OS distribution/version. An available download is **not** proof of official support. Check the current support matrix before promising deployment compatibility.

Sources: [Microsoft — lifecycle](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle), [Windows installation](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows), [Arm systems](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-on-arm), [5.1 versus 7.x](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell).

## 3. Script entry points and execution

### 3.1 Files, invocation, and command-line interface

Use `.ps1` for scripts, `.psm1` for script modules, `.psd1` for module manifests/configuration data where appropriate, and `.Tests.ps1` for Pester tests. Do not conflate `.bat`/`.cmd` launchers with the implementation.

Windows:

```powershell
pwsh -NoProfile -NonInteractive -File .\scripts\Build.ps1 -Configuration Release
```

Linux/macOS:

```sh
pwsh -NoProfile -NonInteractive -File ./scripts/Build.ps1 -Configuration Release
```

For a directly executable Unix script, use `#!/usr/bin/env pwsh` as the first line, give it execute permission, and verify shebang behavior on each supported platform. Windows does not use Unix shebang dispatch for `.ps1`.

**Required for automation:** support noninteractive execution, avoid profile dependencies, define success/failure exit behavior, and document the expected working directory. `pwsh -File` does not automatically change the current directory to the script directory. `$PSScriptRoot` points to the script's directory; prefer it for bundled resources.

### 3.2 Put parameters at the boundary

```powershell
#Requires -Version 7.4
[CmdletBinding()]
param(
    [Parameter(Mandatory)]
    [ValidateNotNullOrEmpty()]
    [string]$SourcePath,

    [ValidateSet('Debug', 'Release')]
    [string]$Configuration = 'Release',

    [switch]$Force
)

Set-StrictMode -Version 3.0
$ErrorActionPreference = 'Stop'
```

Use explicit, named parameters for scripts that others invoke. Do not parse `$args` manually for a normal CLI. Reserve positional parameters for a short, unambiguous public interface. Avoid mandatory prompting in CI; `-NonInteractive` should fail rather than hang awaiting user input.

`Set-StrictMode` catches some undefined-variable/property/function mistakes; it is **not** static typing or a substitute for tests. Use a deliberately chosen strictness level instead of assuming that `-Version Latest` will remain unchanged in a future runtime.

### 3.3 Script scope versus dot-sourcing

Running `& './Helpers.ps1'` uses script scope. Dot-sourcing (`. './Helpers.ps1'`) runs content in the caller's scope and can alter its variables/functions. Use dot-sourcing only for trusted, documented helper declarations or tests; use modules for reusable public APIs. Never use it merely because two files need access to each other's globals.

Sources: [Microsoft — `pwsh` invocation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh), [scripts](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scripts), [scopes](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scopes), [profiles](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles), [StrictMode](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/set-strictmode).

## 4. Layout, whitespace, and naming

There is no single mandatory official formatter for all PowerShell projects. Adopt these consistent repository rules unless an existing project has a documented, sensible convention.

### 4.1 Formatting

- **Indent:** four spaces; no tabs for indentation.
- **Braces:** opening brace on the declaration/statement line; closing brace on its own line.
- **Width:** prefer 100 characters; allow up to ~120 when breaking harms clarity. Never break a literal URI/path simply to obey width.
- **Blank lines:** between functions and logical steps; no decorative blank-line padding.
- **Pipelines:** break after `|`, indent the continuation; never rely on a trailing backtick for a pipeline.
- **Parameters:** one parameter per line in long declarations; name parameters on calls that would otherwise be ambiguous.
- **Splatting:** use `@{...}` and `@Parameters` for many named options. Do not use splatting to hide dynamic, unsafe, or unexplained command construction.
- **Comments:** describe contracts, intent, non-obvious constraints, and hazards. Do not paraphrase the next line.
- **Aliases:** no `?`, `%`, `gci`, `ls`, `cat`, `rm`, `iex`, etc. in committed scripts; spell out command names. Interactive aliases are fine in personal profiles.
- **Semicolons:** avoid multiple statements on one line. Use them only where syntactically necessary.
- **Backtick continuation:** avoid; invisible trailing spaces break it. Break at pipes, commas, operators, parentheses, arrays, or scriptblocks instead.

```powershell
$Parameters = @{
    LiteralPath = $SourcePath
    File        = $true
    ErrorAction = 'Stop'
}

$Files = @(
    Get-ChildItem @Parameters |
        Where-Object { $_.Length -gt 0 } |
        Sort-Object -Property Name
)
```

### 4.2 Names

| Entity | Rule | Example |
| --- | --- | --- |
| Public function | Approved `Verb-SingularNoun`, PascalCase | `Get-ProjectState`, `Set-AppConfiguration` |
| Internal function | Prefer same convention; descriptive | `Resolve-InputPath`, `Test-Configuration` |
| Public parameter | PascalCase | `-LiteralPath`, `$OutputDirectory` |
| Local variable | PascalCase for consistency with cmdlet-oriented PowerShell | `$SourceFiles`, `$RetryCount` |
| Constant | Descriptive name; scope appropriately | `$MaximumAttempts` |
| Switch | Positive, unambiguous | `-Force`, `-PassThru` |
| Boolean | Reads as a predicate | `$IsInitialized`, `$HasChanges` |
| Module/file | Matches owned capability | `BuildTools.psm1`, `Build.ps1` |

Prefer the names of **domain concepts**, not vague `Process-Thing`, `Invoke-Manager`, `Do-Stuff`. Do not export aliases as a substitute for well-named functions. Use `Get-Verb` to inspect approved verbs. A command named `Test-*` should communicate a truth value; `Get-*` should retrieve data without surprising mutation.

Sources: [Microsoft — approved verbs](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands), [PSScriptAnalyzer overview](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/overview), [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html).

## 5. Quoting, expansion, and parsing

PowerShell has **expression mode** and **argument mode**. It does not use Bash quoting, Bash variable syntax, or Bash backslash escaping. Most native-command bugs are argument-boundary bugs, not filesystem bugs.

### 5.1 Strings

```powershell
$Name = 'test'
$Literal = 'Name: $Name'                     # No interpolation
$Expanded = "Name: $Name"                    # Interpolates
$WithProperty = "Name: $($Item.Name)"         # Expression interpolation
$WithColon = "${Name}: completed"             # Delimit variable before ':'
$SingleQuote = 'It''s valid'                 # Doubled single quote
$FilePath = 'C:\Program Files\App\config.json' # Backslash is ordinary text
```

Prefer single quotes when interpolation is not needed. Use double quotes intentionally for expansion. Prefer `$()` for complex expressions and `${Name}` to remove lexical ambiguity. Use single-quoted here-strings for literal multiline templates, double-quoted here-strings when interpolation is deliberate; start/end markers must follow PowerShell grammar exactly.

### 5.2 Execute a command, not a command-shaped string

```powershell
$Tool = 'git'
$Arguments = @('status', '--short', '--', $RepositoryPath)
& $Tool @Arguments
```

**Never** build `"git status -- $RepositoryPath"` and pass it to `Invoke-Expression`. **Never** assume that `& $FullCommandString` tokenizes it; `&` expects a command/path, with arguments supplied separately. For a `.exe` path with spaces, quote the **path value**, not the command plus its arguments.

### 5.3 Expansion, switches, and special characters

- `$Env:NAME` reads environment variables; `'$Env:NAME'` does not expand them.
- PowerShell splatting (`@Arguments` for an argument array, `@Parameters` for a hashtable) is not Bash `"$@"` but serves a similar argument-boundary purpose.
- `--` is an end-of-parameters token in relevant PowerShell command contexts; **do not** assume every native program interprets it the same way.
- `--%` is a limited Windows stop-parsing escape hatch, **not** a portable quoting strategy; avoid it in cross-platform scripts.
- `@()` makes an array expression. `@{}` makes a hashtable. `@' ... '@` and `@" ... "@` make here-strings. These forms are not interchangeable.
- Redirection (`>`, `2>`, `2>&1`) concerns streams. It is not a mechanism for command argument quoting.

Sources: [Microsoft — quoting rules](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_quoting_rules), [parsing and native arguments](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing), [special characters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_special_characters).

## 6. Types, comparisons, and null

### 6.1 Use types where they enforce a contract

PowerShell variables are dynamically typed, but parameters and intermediate values can be typed. Prefer `[string]`, `[int]`, `[long]`, `[bool]`, `[switch]`, `[datetime]`, `[uri]`, `[string[]]`, and meaningful domain types at **boundaries**. Do not add pervasive casts to internal code merely for appearance; casts can change values unexpectedly.

```powershell
param(
    [ValidateRange(1, 60)]
    [int]$TimeoutSeconds = 10,

    [ValidatePattern('^[A-Za-z0-9_-]+$')]
    [string]$ProfileName
)
```

Be explicit about units (`Milliseconds`, `Bytes`) and whether a parameter accepts a literal path, wildcard path, URI, or arbitrary string. Validation attributes protect the API boundary but do not guarantee permission, existence, security, or runtime availability.

### 6.2 Comparisons are not C/Python/Bash syntax

```powershell
if ($Count -gt 0 -and $Mode -eq 'release') { Write-Verbose 'Release selected.' }
if ($Items -contains 'done') { Write-Verbose 'Done item found.' }
if ($Path -like '*.json') { Write-Verbose 'JSON path detected.' }
if ($Name -cmatch '^[A-Z]') { Write-Verbose 'Uppercase initial.' }       # Case-sensitive regex
if ($Actual -ceq $Expected) { Write-Verbose 'Exact match.' }      # Case-sensitive equality
```

Default string comparisons are usually case-insensitive, even on Linux. Use `-c*` variants when exact case is part of the contract. Use `-eq` for equality, `-like` for wildcard patterns, `-match` for regex, and `-contains` for membership in a collection. Do not confuse regex/wildcard/file-glob syntax.

### 6.3 Put `$null` on the left

```powershell
if ($null -eq $Result) { Write-Verbose 'Result is null.' }
if ([string]::IsNullOrWhiteSpace($Name)) { Write-Verbose 'Name is blank.' }
if ($null -ne $Value) { Write-Verbose 'Value is set.' }
```

A collection on the left of `-eq` filters matching members rather than necessarily returning a Boolean. `$null -eq $Collection` avoids that trap. Empty string, `$null`, empty array, `0`, and `$false` are distinct values even if they evaluate as false in some conditions. Do not collapse these states when the API distinguishes them.

### 6.4 Be careful with coercion and casting

The left operand can influence comparison conversion; test mixed numeric/string input explicitly. Prefer parsing an input value once at the boundary instead of depending on implicit coercion in many places. Use exact, ordinal comparisons in .NET when culture or case rules are contractually significant.

Sources: [Microsoft — comparison operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators), [operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators), [advanced parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters).

## 7. Arrays, dictionaries, and object output

PowerShell automatically enumerates much pipeline output. This is a major difference from Python: a function's `return` statement **does not** mean "this is the only value returned." Any uncaptured success-stream output also becomes its result.

### 7.1 Represent collections deliberately

```powershell
$Names = @('alpha', 'beta')
$Empty = @()
$Results = @(Get-ChildItem -LiteralPath $Directory -File)
$One = @('alpha')

$Names.Count
```

Use `@(...)` when downstream behavior requires a collection even if a command emits zero or one object. Do not rely on PowerShell's scalar/array unwrapping rules. Avoid `$Array += $Item` in hot loops: arrays are fixed-size and repeated concatenation copies data. For large incremental collections, use a generic list:

```powershell
$Records = [System.Collections.Generic.List[object]]::new()
foreach ($File in $Files) {
    $Records.Add([pscustomobject]@{
        Name = $File.Name
        Size = $File.Length
    })
}
```

A `[System.Collections.Generic.List[object]]` is still mutable; the ownership of that list should be clear. For small static collections, ordinary arrays are simpler.

### 7.2 Use hashtables for lookup and objects for records

```powershell
$Index = @{}
$Index['core'] = 5

$Options = [ordered]@{
    Name      = 'build'
    RetryCount = 3
    Enabled   = $true
}

$Record = [pscustomobject]@{
    Name    = 'build'
    Success = $true
    Elapsed = [timespan]::FromSeconds(2)
}
```

Use dictionaries/hashtables for key-value lookup or options and `[pscustomobject]` for named result records. Do not rely on display formatting as your data model. Ordinary PowerShell hashtables are case-insensitive by default; JSON can contain distinct keys differing only in case. Use `ConvertFrom-Json -AsHashtable` when you need the behavior documented for JSON keys; test key-case collisions explicitly.

### 7.3 A function emits everything on stream 1

```powershell
function Get-FileCount {
    param([string]$Directory)

    $Files = @(Get-ChildItem -LiteralPath $Directory -File -ErrorAction Stop)
    Write-Verbose "Found $($Files.Count) files"
    return $Files.Count
}
```

**Bad:**

```powershell
function Get-FileCount {
    param([string]$Directory)
    New-Item -ItemType Directory -Path $Directory  # Emits an object
    return 0                                    # Caller receives two results
}
```

Capture or intentionally discard incidental outputs:

```powershell
$null = New-Item -ItemType Directory -Path $Directory -Force
```

`return $Array` emits the array's members into the pipeline. When the **array itself must be one item**, use `Write-Output -NoEnumerate $Array` or an intentional unary comma `return ,$Array`, and test the resulting nesting. Do not use array wrapping blindly; many consumers expect enumeration.

### 7.4 Distinguish property enumeration from whole-object operations

`$Items.Name` can perform member-access enumeration. That convenience hides whether `$Items` is null, scalar, or an array. For library interfaces, be explicit about output cardinality, property types, order, and whether empty results produce no output or one empty collection. Prefer well-defined record shapes over mixing strings, booleans, and error messages in a single pipeline.

Sources: [Microsoft — arrays](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays), [hashtables](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-hashtable), [return](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_return), [PSCustomObject](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pscustomobject), [functions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions).

## 8. Pipelines and output streams

### 8.1 Use the right execution pattern

```powershell
# Object pipeline: compact and clear for a short transformation.
Get-Process |
    Where-Object { $_.WorkingSet64 -gt 500MB } |
    Sort-Object -Property WorkingSet64 -Descending |
    Select-Object -Property Name, Id, WorkingSet64

# Ordinary loop: preferable for multiple decisions or side effects.
foreach ($File in $Files) {
    if ($File.Length -eq 0) {
        continue
    }
    Copy-Item -LiteralPath $File.FullName -Destination $Destination -ErrorAction Stop
}
```

Use `Where-Object`/`Select-Object` for readable transformations. Use `foreach` for clear multi-step operations, stateful calculations, mutation, and hot paths. Avoid dense chains that repeatedly enumerate a large collection or hide failures. Avoid `ForEach-Object` when a loop is more readable and the collection is already materialized.

### 8.2 PowerShell has multiple logical streams

| Stream | Number | Typical source | Use |
| --- | --- | --- | --- |
| Success | 1 | expression output, `Write-Output` | Data returned to the caller |
| Error | 2 | `Write-Error`, non-terminating errors | Failures |
| Warning | 3 | `Write-Warning` | Actionable warnings |
| Verbose | 4 | `Write-Verbose` | Optional diagnostics |
| Debug | 5 | `Write-Debug` | Developer diagnostics |
| Information | 6 | `Write-Information` and host-directed output | Human-facing information |

**Required:** reusable functions produce clean success output, with diagnostics on non-success streams. Use `Write-Verbose` for optional detail and `Write-Warning` for recoverable concerns. Use `Write-Error` only when its non-terminating semantics are intentional; prefer `throw` for a failure that must abort the operation.

`Write-Host` is for deliberately human-facing output, not returned data; in modern PowerShell it is associated with the information stream, but host behavior still differs from the normal object pipeline. Do not use it inside data-producing functions to report a value that another script needs.

### 8.3 Formatting belongs at the display boundary

**Good:**

```powershell
$Report = Get-ChildItem -LiteralPath $Directory -File |
    Select-Object Name, Length, LastWriteTimeUtc

$Report | Export-Csv -LiteralPath $CsvPath -NoTypeInformation
$Report | Format-Table -AutoSize      # Only for an interactive view
```

**Bad:** `Get-ChildItem | Format-Table | Export-Csv`. Formatting cmdlets emit formatting records, not the original objects. Similarly, `Out-String` turns structured data into display text; do not round-trip it as your data model.

### 8.4 Do not assume a pipeline is a byte pipe

PowerShell cmdlet pipelines carry objects. Native process pipelines primarily concern text/bytes. PowerShell 7.4+ preserves bytes in **specific native redirection and native-to-native pipeline scenarios**, but inserting a PowerShell cmdlet may change the representation or encoding. For arbitrary binary transformations, use byte-oriented .NET APIs or a tested native-to-native path.

Sources: [Microsoft — pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines), [output streams](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_output_streams), [redirection](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection), [PSScriptAnalyzer — avoid `Write-Host`](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/rules/avoidusingwritehost).

## 9. Functions, parameters, and command design

Functions are APIs. Design them around a clear verb, singular responsibility, explicit parameters, stable success output, documented errors, and controlled side effects.

### 9.1 Prefer advanced functions for reusable commands

```powershell
function Get-ProjectManifest {
    [CmdletBinding()]
    [OutputType([pscustomobject])]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$LiteralPath
    )

    $Text = Get-Content -LiteralPath $LiteralPath -Raw -Encoding utf8 -ErrorAction Stop
    $Data = $Text | ConvertFrom-Json -ErrorAction Stop

    if ($null -eq $Data.Name) {
        throw "Manifest '$LiteralPath' has no Name property."
    }

    [pscustomobject]@{
        Name    = [string]$Data.Name
        Version = [string]$Data.Version
    }
}
```

`[OutputType()]` documents and supports tooling; **it does not enforce the actual output type**. `CmdletBinding()` gives advanced parameter binding and common parameters. Keep functions focused; do not create an advanced-function wrapper for every trivial expression.

### 9.2 Parameters and validation

- Use `[Parameter(Mandatory)]` for real required inputs. Supply defaults only when they are safe and documented.
- Use `[ValidateSet()]` for bounded choices, `[ValidateRange()]` for numeric limits, and `[ValidateNotNullOrEmpty()]` when empty is invalid.
- Prefer `[switch]$Force` over a stringly typed "yes/no" flag.
- Use `-LiteralPath` when wildcard expansion is not intended. Expose `-Path` only when wildcard behavior is part of the public contract.
- Prefer named parameters over implicit positional binding for scripts run by agents/CI.
- When accepting pipeline input, explicitly decide `ValueFromPipeline` versus `ValueFromPipelineByPropertyName` and document which property names bind.
- Do not rely solely on parameter validators for security. Authorization, path containment, and resource existence still require checks at the operational boundary.

### 9.3 Pipeline-enabled functions

```powershell
function Get-FileSummary {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [System.IO.FileInfo]$InputObject
    )

    process {
        [pscustomobject]@{
            Name   = $InputObject.Name
            Bytes  = $InputObject.Length
            Path   = $InputObject.FullName
        }
    }
}
```

Use `begin` for one-time initialization, `process` for each pipeline record, and `end` for final aggregation/output. PowerShell 7.3 introduced `clean` for final cleanup in advanced functions; use `try/finally` when cleanup needs to be scoped to an ordinary operation and when supporting older runtimes. In advanced functions with a pipeline-bound parameter, process the bound parameter—not an assumed `$_`—to keep the binding contract visible.

### 9.4 Side-effecting commands should support WhatIf/Confirm

```powershell
function Remove-GeneratedFile {
    [CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'High')]
    param(
        [Parameter(Mandatory)]
        [string]$LiteralPath
    )

    if ($PSCmdlet.ShouldProcess($LiteralPath, 'Remove generated file')) {
        Remove-Item -LiteralPath $LiteralPath -Force -ErrorAction Stop
    }
}
```

Only call `ShouldProcess` for an **actual side effect**. Guard every mutating suboperation or guard a single well-defined transaction; do not simulate `-WhatIf` with handwritten switches. Avoid `ConfirmImpact = 'High'` as a reflex for every harmless write; choose it to reflect real risk. Never ask for confirmation from a library function that is supposed to be usable noninteractively unless the caller opted into it.

### 9.5 Return contracts

Define whether the function returns: zero-or-one object, zero-or-many objects, one collection, a Boolean, or no success output. Document ordering if callers depend on it. Do not mix success status strings with result objects. A function that mutates state may expose `-PassThru` to return the changed object, if useful and consistent with PowerShell command conventions.

Sources: [Microsoft — advanced functions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced), [advanced parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters), [advanced methods](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced_methods), [`CmdletBinding`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute), [PSScriptAnalyzer — `SupportsShouldProcess`](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/rules/usesupportsshouldprocess), [OutputType](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_outputtypeattribute).

## 10. Errors, exit codes, and cleanup

PowerShell has **terminating** and **non-terminating** errors. The distinction matters more than the presence of a red error message.

### 10.1 Handle failures where they occur

```powershell
try {
    $File = Get-Item -LiteralPath $InputPath -ErrorAction Stop
    $Content = Get-Content -LiteralPath $File.FullName -Raw -ErrorAction Stop
} catch [System.Management.Automation.ItemNotFoundException] {
    throw "Input does not exist: '$InputPath'."
} catch {
    throw "Could not read '$InputPath': $($_.Exception.Message)"
}
```

Prefer `-ErrorAction Stop` for operations whose failure makes further processing invalid. A script entry point may set `$ErrorActionPreference = 'Stop'`, but a reusable module should not silently change the caller's session-wide preferences. Prefer local, per-command controls inside libraries.

`Write-Error` normally emits a non-terminating error; `throw` terminates the current operation and is catchable. `-ErrorAction SilentlyContinue` hides diagnostics, not underlying broken state. Do not use it as the default repair for a failed operation.

### 10.2 `$?` is not `$LASTEXITCODE`

- `$?` indicates the last PowerShell command's success status; subsequent commands can change it.
- `$LASTEXITCODE` holds the last native program/process exit status (and some script exit situations); it can be **stale** when the last operation was not a native command.
- `try/catch` does not automatically catch every nonzero native exit code by default.
- `exit N` sets a script's process status when used at the entry point; `return` returns from a function/script scope and does not establish a process-level failure convention by itself.

```powershell
& git -C $RepositoryPath status --porcelain
$ExitCode = $LASTEXITCODE     # Capture immediately
if ($ExitCode -ne 0) {
    throw "git status failed with exit code $ExitCode."
}
```

**Important:** PowerShell 7.4+ provides `$PSNativeCommandUseErrorActionPreference`. When enabled, a nonzero native exit can enter PowerShell's error system and interact with `$ErrorActionPreference`. If you manually classify external exit codes, be explicit about whether this preference is enabled to avoid double handling or a throw before your classification runs. It is useful for commands where any nonzero status is failure, **not** universally correct for tools whose nonzero codes carry other meanings.

### 10.3 Boundary policy and exit codes

- **Inner function:** return structured success output; throw meaningful errors or intentionally emit documented non-terminating errors. Do not call `exit`.
- **CLI entry point:** catch at an appropriate top-level boundary, print a concise error, perform cleanup, and `exit` with a documented code (often `0` success, nonzero failure).
- **Automation:** distinguish validation failure, external-tool failure, and partial completion when callers need to act differently. Do not invent arbitrary code values without documenting them.
- **Warnings:** do not use warnings as a substitute for signaling a failed required step.

### 10.4 Cleanup and partial work

```powershell
$Stream = $null
try {
    $Stream = [System.IO.File]::OpenRead($SourcePath)
    # Consume the stream.
} finally {
    if ($null -ne $Stream) {
        $Stream.Dispose()
    }
}
```

Use `try/finally` or `.Dispose()` on objects with owned resources; prefer simpler cmdlets when they manage resource lifetime correctly. For multi-step mutation, define what should happen if step 2 fails after step 1 succeeds. Restore temporary environment/current-directory changes in `finally`; never leave a modified working directory or shell preference behind in a reusable function.

### 10.5 Timeouts and retries

Only retry transient operations. State retry count, delay/backoff, timeout, and idempotency requirement. Never retry destructive writes blindly after an ambiguous failure (the server may have applied the write). Preserve the last error. Respect cancellation rather than sleeping forever.

Sources: [Microsoft — error handling](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_error_handling), [preference variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables), [automatic variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables), [output streams](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_output_streams).

## 11. Calling native programs

Calling `git`, `ffmpeg`, `cargo`, `python`, an installer, or another executable is where most Bash assumptions stop applying. A native program has its **own** argument parser, error codes, and binary/text streams.

### 11.1 Prefer array-based argument boundaries

```powershell
$Executable = (Get-Command -Name 'git' -CommandType Application -ErrorAction Stop).Source
$Arguments = @('-C', $RepositoryPath, 'diff', '--no-ext-diff', '--')
& $Executable @Arguments
$ExitCode = $LASTEXITCODE
if ($ExitCode -ne 0) {
    throw "Git failed with exit code $ExitCode."
}
```

Avoid assembling one long string with embedded quotes and passing it to a shell. Quoted paths inside PowerShell strings are **not** a substitute for maintaining argument boundaries. Use `Get-Command ... -CommandType Application` when you require a native executable rather than an alias/function of the same name.

### 11.2 Native argument passing changed in 7.3

PowerShell 7.3 introduced more reliable native argument handling, including preservation of embedded quotes and empty arguments in typical cases. `$PSNativeCommandArgumentPassing` controls modes including `Standard`, `Windows`, and `Legacy`; on Windows, `Windows` mode has compatibility exceptions for programs such as `cmd.exe` and `.cmd`/`.bat` files. On non-Windows systems, the normal default is `Standard`.

**Required:** test a real invocation when arguments include spaces, empty strings, embedded quotes, trailing backslashes, percent signs, equals signs, or Unicode. `cmd.exe /c` adds another parser and often changes behavior; use it only for a genuine Windows command-interpreter requirement. Avoid `--%` in portable scripts.

### 11.3 Separate `Start-Process` from synchronous invocation

Use `&` for a command whose output/exit code you need in the same process flow. Use `Start-Process` when you intentionally need a separate process, GUI launch, redirection, window style, or explicit `-Wait -PassThru`. Its `-ArgumentList` values are joined into a command line on Windows; an array does **not** guarantee the same reliable boundary behavior as `& $Exe @Args`. Quote/test tricky inputs carefully.

```powershell
$Process = Start-Process -FilePath $Executable -ArgumentList '--version' -Wait -PassThru
if ($Process.ExitCode -ne 0) {
    throw "Process failed with exit code $($Process.ExitCode)."
}
```

Do not assume `Start-Process` behaves identically on Linux/macOS, especially for detached GUI applications or shell execution.

### 11.4 Understand tool-specific exit conventions

Some tools use nonzero status for nonfatal conditions. For example, `robocopy` uses bitmapped status values; treating every nonzero result as fatal is wrong. Define an explicit result predicate for each tool and test it. Do not globally reinterpret *all* native exit codes for one unusual utility.

```powershell
& robocopy.exe $Source $Destination '*.txt' /E
$Code = $LASTEXITCODE
if ($Code -ge 8) {
    throw "robocopy failed with status $Code."
}
```

### 11.5 Streaming and binary data

A successful native call can emit progress on stderr. A line on stderr is not necessarily fatal. Avoid blindly combining stderr/stdout and parsing the result; prefer a machine-readable native format (`--json`, `-z`, stable CSV) when available. Binary data must not pass through a string-converting cmdlet. PowerShell 7.4's byte-preserving redirection is helpful but limited to documented cases.

Sources: [Microsoft — parsing](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing), [native exit handling](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_error_handling), [preference variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables), [`Start-Process`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process), [redirection](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection).

## 12. Paths, files, and filesystem safety

### 12.1 Use path APIs, not string concatenation

```powershell
$ConfigPath = Join-Path -Path $PSScriptRoot -ChildPath 'config/settings.json'
$CacheDirectory = Join-Path -Path $HOME -ChildPath '.cache/example'
$FullPath = [System.IO.Path]::GetFullPath($ConfigPath)
```

Use `Join-Path` or .NET `Path` APIs for path construction; do not hard-code separators into code that claims Linux/macOS support. The process working directory is mutable and not necessarily the script directory. Use `$PSScriptRoot` for resources shipped with a script and an explicit workspace argument for caller-selected data.

### 12.2 `-Path` and `-LiteralPath` are different contracts

`-Path` can expand wildcards (`*`, `?`, `[ ]`) with provider semantics. `-LiteralPath` uses the supplied path literally. Prefer `-LiteralPath` when an input is a filename supplied by a user, API, or enumeration (especially for folders containing square brackets).

```powershell
Get-Content -LiteralPath $InputFile -Raw -Encoding utf8 -ErrorAction Stop
Copy-Item -LiteralPath $InputFile -Destination $OutputFile -ErrorAction Stop
Remove-Item -LiteralPath $TemporaryFile -ErrorAction Stop
```

Do not assume `Test-Path` makes a later write safe; the filesystem can change between checking and using a path. For reads and writes, handle failure at the actual operation. Distinguish a missing resource, permission failure, locked file, invalid path, and unexpected directory.

### 12.3 Destructive operations need a bounded target

Before recursive deletion or overwrite:

1. Establish the intended root using explicit configuration, not an accidentally empty variable.
2. Resolve/normalize paths **as appropriate** and verify the operation remains within the intended boundary; account for symlinks/junctions and case-sensitive filesystems.
3. Refuse dangerous roots (`/`, drive root, user profile, repository root) unless the operation is explicitly designed for them.
4. Support `-WhatIf`/`-Confirm` for public mutating commands.
5. Test paths containing spaces, brackets, Unicode, symlinks, nonexisting parents, and permission errors.

`Resolve-Path` generally requires existing paths, so use .NET full-path normalization when constructing a destination that does not yet exist. **Normalization alone does not prevent directory traversal or symlink escape.** A lexical prefix test without separator/case handling is not a secure containment check.

### 12.4 Atomicity and temporary files

When replacing important data, write a temporary file **in the destination filesystem/directory**, flush/close it, validate it, then replace or move it. Decide whether overwrite and backups are allowed. Same-volume moves can provide stronger atomicity than copy-and-delete, but do not claim a universal crash-safe transaction across filesystems or network shares.

```powershell
$Parent = Split-Path -Parent $Destination
$Temporary = Join-Path $Parent ('.tmp-' + [guid]::NewGuid().ToString('N'))

try {
    [System.IO.File]::WriteAllText(
        $Temporary,
        $Text,
        [System.Text.UTF8Encoding]::new($false)
    )
    [System.IO.File]::Move($Temporary, $Destination, $true) # .NET in pwsh 7
} finally {
    if ([System.IO.File]::Exists($Temporary)) {
        [System.IO.File]::Delete($Temporary)
    }
}
```

The overwrite-capable `.Move()` overload is **not** a Windows PowerShell 5.1/.NET Framework compatibility guarantee. If crash durability matters, ordinary WriteAllText plus Move is not sufficient; add OS/filesystem-specific durability controls and tests.

### 12.5 Permissions and links

Do not treat `-Force` as administrator elevation or a universal permission override. Windows ACLs, Unix mode bits, ownership, locked files, read-only attributes, reparse points, and symlinks differ. Deleting a link and deleting its target are distinct operations. Never recursively follow a link outside the designated workspace unintentionally.

Sources: [Microsoft — filesystem provider](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_filesystem_provider), [`Join-Path`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/join-path), [scripts and `$PSScriptRoot`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scripts), [Microsoft .NET — `Path.GetFullPath`](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.getfullpath), [Microsoft .NET — `File.Move`](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.move).

## 13. Text, encodings, JSON, and CSV

### 13.1 Set an encoding policy

**Default for new PowerShell 7 projects:** UTF-8 **without** BOM, with LF or consistent repository line endings. Specify encoding at important I/O boundaries, especially when talking to older Windows programs. PowerShell 7 normally defaults to `utf8NoBOM` for file output; Windows PowerShell 5.1 has different defaults for several cmdlets and redirection paths.

```powershell
$Text = Get-Content -LiteralPath $Path -Raw -Encoding utf8
Set-Content -LiteralPath $Path -Value $Text -Encoding utf8NoBOM

# Exact line endings and no implicit appended newline:
[System.IO.File]::WriteAllText(
    $Path,
    $Text,
    [System.Text.UTF8Encoding]::new($false)
)
```

Use `Get-Content -Raw` when a whole file is one document (JSON, XML, a text template); otherwise the default is an array/stream of lines. For large files, prefer streaming line processing over loading the whole file. For byte-exact files, use `ReadAllBytes`/`WriteAllBytes` or stream APIs, not strings.

**Legacy trap:** Windows PowerShell 5.1 can read a UTF-8-without-BOM script using a legacy ANSI code page, corrupting non-ASCII characters. When a **single source file must run in 5.1 and 7.x**, consider UTF-8 **with BOM**, test in both engines, and document the choice. This differs from the PowerShell 7-only default. Re-encoding a signed script invalidates its signature.

`$OutputEncoding` affects communication with external programs, **not** the default encoding of every file-writing cmdlet. Do not set it globally to mask a single external-tool mismatch. When writing for a legacy program, explicitly select the encoding expected by that program.

### 13.2 JSON is structured data, not display output

```powershell
$Raw = Get-Content -LiteralPath $ConfigFile -Raw -Encoding utf8
$Settings = ConvertFrom-Json -InputObject $Raw -AsHashtable

if (-not $Settings.ContainsKey('build')) {
    throw "Missing required 'build' section in '$ConfigFile'."
}

$Json = $Settings | ConvertTo-Json -Depth 20
Set-Content -LiteralPath $OutputFile -Value $Json -Encoding utf8NoBOM
```

- `ConvertTo-Json` has a low default nesting depth; choose `-Depth` deliberately and test round-trips for nested data. Do not set an arbitrarily huge depth to cover a flawed data model.
- `ConvertFrom-Json` ordinarily returns a `PSCustomObject`; `-AsHashtable` is often better for arbitrary keys and keys that are invalid property names. PowerShell 7.3+ uses an ordered hashtable for this mode.
- Distinguish JSON `null`, missing keys, empty strings, arrays, and numbers. Test one-element and empty arrays.
- Serialize explicit schemas, not incidental .NET objects or formatting output. Piping `Get-Process` directly into `ConvertTo-Json` is rarely a durable API contract.
- JSON is data. Do not load it as code; do not use `Invoke-Expression` to interpret JSON-like strings.

### 13.3 CSV, XML, and configuration formats

Use `Import-Csv`/`Export-Csv` for CSV and specify expected headers and encodings. CSV fields are normally strings; parse numbers and dates deliberately, with explicit culture if values move across locales. `Export-Csv` emits one row per object; do not feed it `Format-Table` output. Use XML parsers for XML; do not attempt structural XML/JSON parsing with regular expressions.

A PowerShell data file (`.psd1`) is not automatically a safe alternative to JSON. Use `Import-PowerShellDataFile` for trusted, appropriately constrained configuration data and understand its accepted syntax; do not execute arbitrary `.ps1` files as configuration.

### 13.4 Line endings, Unicode, and formatting

Never rely on console code pages to represent data correctly. Test filenames and content containing accented characters, CJK, emoji, combining characters, newlines, and a BOM. Explicitly decide whether newline normalization is allowed. Do not run a text parser over potentially binary output.

Sources: [Microsoft — character encoding](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_character_encoding), [PowerShell and VS Code encoding](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/vscode/understanding-file-encoding), [`ConvertFrom-Json`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/convertfrom-json), [`ConvertTo-Json`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/convertto-json), [Microsoft — PowerShell data files](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/import-powershelldatafile).

## 14. HTTP, APIs, and network operations

Prefer `Invoke-RestMethod` for JSON APIs and `Invoke-WebRequest` for raw responses/downloads, headers, or content. Know whether you are handling a parsed object, an HTTP response, or file bytes. Treat remote data as untrusted at a validation boundary.

### 14.1 Make HTTP requests explicit

```powershell
$Request = @{
    Method      = 'Get'
    Uri         = $Uri
    Headers     = @{ Accept = 'application/json' }
    TimeoutSec  = 30
    ErrorAction = 'Stop'
}
$Response = Invoke-RestMethod @Request
```

For POST/PUT/PATCH, explicitly select content type, encoding, and request body:

```powershell
$Body = @{ name = 'example'; enabled = $true } | ConvertTo-Json -Depth 5
$Request = @{
    Method      = 'Post'
    Uri         = $Endpoint
    ContentType = 'application/json; charset=utf-8'
    Body        = $Body
    TimeoutSec  = 30
    ErrorAction = 'Stop'
}
$Result = Invoke-RestMethod @Request
```

**Required:** check expected status/response shape, authentication failure, rate limits, timeouts, DNS/TLS errors, and server errors. Use retry/backoff **only** when safe for the HTTP method and API's idempotency contract. A timeout after a POST does not prove the server failed to process it.

### 14.2 Do not weaken transport security to make a download work

Never turn off certificate validation as a standard workaround (`-SkipCertificateCheck` is not a repair). Do not send credentials in URL query parameters, log Authorization headers, or commit tokens. Prefer short-lived credentials or supported secret stores. Avoid passing sensitive values in command-line arguments where process inspection or logs can expose them.

For downloaded installers/releases, verify authenticity using vendor signatures, expected hashes, or trusted package metadata **before** execution. `Invoke-WebRequest ... | Invoke-Expression` is not an acceptable general installation pattern.

### 14.3 `curl` is not necessarily `Invoke-WebRequest`

In PowerShell environments, command name resolution may differ by version and profile; never rely on `curl` alias behavior. If you require actual curl, invoke `curl.exe` on Windows when present or resolve the native executable explicitly. Do not assume the same curl feature set or installation path exists on every supported OS.

Sources: [Microsoft — `Invoke-RestMethod`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod), [`Invoke-WebRequest`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest), [native argument parsing](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing), [preventing script injection](https://learn.microsoft.com/en-us/powershell/scripting/security/preventing-script-injection).

## 15. Processes, services, and Windows automation

Windows 11 is the primary platform for this guide. Use supported Windows management APIs when they match the task, but isolate them from portable computation and file processing. Do not assume every Windows PowerShell-era cmdlet is available in PowerShell 7.

### 15.1 Privileges and administrative operations

- Check whether elevation is actually required for the chosen action. Writing to a user's profile typically needs no administrative token.
- Do not silently invoke UAC, change execution policy, add firewall rules, or modify system directories as a side effect of an unrelated operation.
- If elevation is mandatory, fail early with a clear message or provide an explicitly documented elevation path. Do not recursively relaunch the script as administrator without careful argument, working-directory, and security handling.
- Never mistake `[Security.Principal.WindowsIdentity]` or Windows-specific role tests for cross-platform features; protect them behind `$IsWindows`.

### 15.2 Processes and services

Use `Get-Process`, `Stop-Process`, and `Get-Service` for their intended scope, but verify platform/module availability. A process name is not a unique identity. For an operation that must act on a specific process, verify PID and (when relevant) launch time or executable identity; handle races when the process exits between discovery and action.

Use `Start-Process -Wait -PassThru` when a separate process and exit code are required. Use `&` for straightforward native CLI execution. Do not parse `tasklist.exe` text if `Get-Process` already provides the relevant structured property.

### 15.3 Registry, CIM, tasks, and event logs

- `HKCU:`/`HKLM:` and the Registry provider are Windows-specific. Prefer `-LiteralPath` for literal key names; specify the intended registry view/bitness when it affects correctness.
- `Get-CimInstance` and Windows management modules depend on platform and installed components. Validate availability and permissions; do not use removed `Get-WmiObject` as a new PowerShell 7 dependency.
- Task Scheduler cmdlets are Windows-specific. State task principal, privilege, trigger, command, working directory, environment, and log/exit-code policy. A scheduled task often runs **without an interactive user profile**.
- Event log channels, service names, and installed management modules vary between Windows client editions and policies. Check rather than assuming.
- A `cmd.exe`/batch interop call can be justified for a Windows-only legacy interface, but it adds a second quoting/exit-code boundary. Keep it localized.

### 15.4 System configuration and idempotency

For configuration scripts, implement a **read/compare/change/verify** flow. Determine the observed state; compute the desired change; apply only the needed mutation; verify the resulting state. Support `-WhatIf` and useful error messages. Do not blindly repeat installation, registry edits, service restarts, or network mutations on each run.

### 15.5 Platform conditions are not feature detection

Use `$IsWindows` to gate Windows-only code, **and** check that the required command/module is actually available. Windows 11 does not guarantee a particular optional management module is installed. Prefer `Get-Command -ErrorAction SilentlyContinue` for optional command availability, but treat absence as an explicit unsupported state rather than continuing with guessed defaults.

Sources: [Microsoft — PowerShell 7 module compatibility](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell), [filesystem providers](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_filesystem_provider), [Windows PowerShell compatibility](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_windows_powershell_compatibility), [Microsoft — CIM](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance), [Windows Task Scheduler PowerShell module](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/).

## 16. Security, trust boundaries, and secrets

The core rule is to **preserve data as data**. Untrusted text, JSON, file paths, command arguments, template values, environment variables, and network responses must not become executable script code.

### 16.1 Never evaluate untrusted strings

```powershell
# Correct: command and arguments are separate values.
& $Executable @Arguments

# Incorrect: treat external content as PowerShell source.
# Invoke-Expression $UserInput
```

Avoid `Invoke-Expression`, `Add-Type` from untrusted source, unverified dot-sourcing, `ScriptBlock::Create()` with external text, and dynamic module loading from untrusted locations. If the task genuinely requires code generation, define a strong trust model, narrow the accepted language, review the generated code, and isolate execution appropriately.

**Do not** treat quoting alone as a sandbox. A correctly quoted path can still point to an untrusted executable or destructive destination; a correctly separated argument can still mean `--delete-all` to the target program.

### 16.2 Credentials and secret handling

- Prefer OS-managed credentials, supported identity providers, or an audited secret-management system; use `SecretManagement`/approved vaults when appropriate.
- Never embed passwords or tokens in source files, tests, example commands, URLs, or saved transcripts.
- Avoid putting secrets in native process arguments, environment variables that survive longer than needed, exception text, or verbose logs.
- `SecureString` is **not** a universal cross-platform encrypted secret vault. Windows DPAPI-specific behavior and key availability do not transfer transparently to Linux/macOS or another user/machine.
- Clear temporary secret state when feasible, but do not promise complete erasure from managed-memory strings or process environments.
- Apply the minimum permissions needed to files, tokens, and remote actions.

### 16.3 Execution policy is not a security boundary

PowerShell execution policies are defense in depth, not an authorization or sandbox boundary. Do not recommend disabling system-wide policies or using `Bypass` as a default installation step. A script can be signed, yet still be unsafe because of bugs, excessive privileges, or untrusted dependencies. Respect Group Policy/enterprise enforcement and do not build workarounds that defeat it.

### 16.4 Signing, script logs, and downloaded files

Where organizational policy requires it, sign scripts with an appropriate trusted code-signing certificate and validate signatures in the release process. Encoding changes after signing invalidate signatures. Treat transcripts and script block logs as potentially sensitive: commands, parameters, and accidental secret exposure can be logged. Do not assume logging is disabled because your own script did not call a logging function.

### 16.5 Destructive scope and injection testing

For scripts that modify or delete files, registry keys, services, scheduled tasks, or cloud resources, test malicious and accidental inputs: paths with wildcards, `..`, separators, quotes, newlines, shell metacharacters, Unicode lookalikes, and symlinks. A sanitization regex is not a substitute for operation-specific authorization and boundary enforcement.

Sources: [Microsoft — preventing script injection](https://learn.microsoft.com/en-us/powershell/scripting/security/preventing-script-injection), [avoid `Invoke-Expression`](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/avoid-using-invoke-expression), [execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies), [PowerShell security features](https://learn.microsoft.com/en-us/powershell/scripting/security/security-features), [PSScriptAnalyzer security rules](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/rules/readme), [Microsoft — `ConvertFrom-SecureString`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/convertfrom-securestring).

## 17. Cross-platform PowerShell: Linux and macOS

PowerShell 7's language and core engine work cross-platform. **The host OS, modules, providers, filesystem, native tools, executable conventions, and permissions do not become Windows-like.** Test portability by following actual operations, not by searching for `C:\` strings.

### 17.1 Paths and case

- On Linux and many macOS volumes, filenames are case-sensitive. Windows filenames are usually case-insensitive, but Windows can also have case-sensitive directories.
- PowerShell command names/operators are often case-insensitive **even when filesystem lookups are not**. Do not use those facts interchangeably.
- Environment-variable names are case-sensitive on Unix (`PATH` and `Path` differ); on Windows, behavior differs.
- Use `Join-Path`, `$HOME`, `$PSScriptRoot`, and `[System.IO.Path]` for portable path logic. Do not hard-code `%APPDATA%`, `C:\`, or `$HOME/.config` without an intentional platform-specific policy.
- The environment `PATH` separator differs: `[System.IO.Path]::PathSeparator` is `;` on Windows and `:` on Unix.
- Do not assume Windows drive/provider paths (`HKLM:`, `Cert:` variants, `C:`) exist everywhere.

### 17.2 Native executables and shells

- Unix executable lookup, execute permissions, shebang parsing, and filename extensions differ from Windows.
- A Windows-only `.exe`, `.bat`, `.cmd`, COM object, WMI tool, or registry-dependent module is not portable.
- `bash`, `sh`, `zsh`, `git`, `sed`, `find`, and `python` are **external dependencies** from PowerShell's point of view; declare and check each one you invoke.
- If a script needs the system's Unix shell, invoke it explicitly rather than assuming PowerShell interprets shell redirection/globbing syntax identically.
- `Get-Command` may resolve aliases/functions before a native executable. Use `-CommandType Application` when resolution matters.

### 17.3 Permissions and storage locations

- Windows ACLs and Unix permissions differ; never assume `-Force` can change permissions.
- Use platform-appropriate configuration/cache/data paths with documented fallbacks. On Unix, consider XDG locations when appropriate; on macOS, consider the standard user Library locations when they are the product's actual convention. Do not silently scatter persistent files in the current directory.
- Use native ownership/permission facilities when required, with their outputs and failure modes validated. No universal cross-platform PowerShell cmdlet erases these differences.
- Treat symbolic links, junctions, and network shares as distinct behaviors. Test a link target, a link itself, and missing/broken links where destructive operations are involved.

### 17.4 Shell initialization and automation

For reproducible scripts run `pwsh -NoProfile -NonInteractive -File ...`. Unix login-shell startup and PowerShell profiles are separate concepts; user dotfiles may differ between terminals and CI. Do not require a developer's `$PROFILE`, PATH modifications, or private modules.

### 17.5 Gate Windows behavior without duplicating the whole program

```powershell
if ($IsWindows) {
    $PlatformState = Get-WindowsPlatformState
} elseif ($IsLinux) {
    $PlatformState = Get-LinuxPlatformState
} elseif ($IsMacOS) {
    $PlatformState = Get-MacPlatformState
} else {
    throw 'Unsupported operating system.'
}

# Common code consumes one documented record shape.
Assert-ValidPlatformState -State $PlatformState
```

The adapter should translate platform-specific details into a **shared contract**. Do not write three copy-pasted implementations of business rules and later try to reconcile them. Conversely, do not hide OS differences behind an oversized abstraction that cannot express required details.

### 17.6 Supported is not the same as works on my machine

Record the tested distro release, CPU architecture, PowerShell version, .NET runtime, required native tools, and permission model. Microsoft has specific support lists for Linux distributions and macOS versions. Community-supported builds may work without an official servicing guarantee.

Sources: [Microsoft — non-Windows differences](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/unix-support), [case sensitivity](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_case-sensitivity), [environment variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables), [Linux support](https://learn.microsoft.com/en-us/powershell/scripting/install/linux-overview), [macOS installation](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-macos), [portable modules](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/writing-portable-modules).

## 18. Arm64 and native dependencies

Arm64 is **an architecture**, not one common operating environment. Windows on Arm, Linux Arm64, and Apple Silicon macOS need separate validation. A script written entirely in portable PowerShell may run unchanged; dependencies on native binaries, libraries, drivers, or platform services often do not.

### 18.1 Identify the actual process architecture

```powershell
$OsArchitecture = [System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
$ProcessArchitecture = [System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture

[pscustomobject]@{
    OperatingSystem = $OsArchitecture.ToString()
    Process         = $ProcessArchitecture.ToString()
}
```

An Arm64 **OS** can run an emulated x64 process. The architecture of PowerShell itself determines which in-process native libraries and managed/native dependencies are compatible. Do not infer native compatibility from the CPU brand, OS label, `$env:PROCESSOR_ARCHITECTURE` alone, or directory name alone.

### 18.2 Match native assets to the runtime

- Use appropriate platform/architecture release assets: examples include `win-arm64`, `linux-arm64`, and `osx-arm64`; verify the publisher's naming rather than guessing URLs.
- DLLs, `.so`/`.dylib` libraries, binary PowerShell modules, and native `.NET` dependencies must match process ABI/architecture. An x64 DLL cannot be loaded into a native Arm64 process just because the OS can emulate an x64 executable separately.
- When using .NET packages with Runtime Identifiers (RIDs), declare and test the supported RID assets. Avoid private handwritten naming rules when package/runtime conventions exist.
- On Windows Arm64, explicitly test native `pwsh` and any deliberately supported emulated x64 `pwsh` configuration separately.
- On Apple Silicon, distinguish native Arm64 PowerShell from any Rosetta-based x64 execution; test Homebrew/native tooling paths instead of assuming `/usr/local` or `/opt/homebrew` always wins.
- On Linux Arm64, distribution support, glibc/musl compatibility, executable permissions, and native package availability may differ from x64.

### 18.3 Prefer feature checks; report unsupported combinations

```powershell
$Architecture = [System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture
if ($Architecture -ne [System.Runtime.InteropServices.Architecture]::Arm64) {
    Write-Verbose 'Running a non-Arm64 PowerShell process.'
}
```

Use architecture checks only when they affect an actual selected binary or API. A portable JSON transform need not branch by architecture. When a required library is unavailable, fail with a useful message rather than silently falling back to the wrong architecture or assuming the test ran.

### 18.4 Required Arm64 regression matrix

Run at least: startup/import, module load, external-tool discovery, binary interaction, Unicode paths, API calls, file writes, and failure/cleanup handling on each supported Arm64 OS. Add a test for `OSArchitecture != ProcessArchitecture` when emulation is supported. Measure cold start and memory if the script launches many external programs.

Sources: [Microsoft — PowerShell on Arm](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-on-arm), [Windows install and Arm64 assets](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows), [portable modules and native binaries](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/writing-portable-modules), [Microsoft .NET — runtime identifiers](https://learn.microsoft.com/en-us/dotnet/core/rid-catalog), [Microsoft .NET — RuntimeInformation](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.runtimeinformation).

## 19. Windows PowerShell 5.1 compatibility

Windows PowerShell 5.0 and 5.1 are **legacy Windows-only** versions based on .NET Framework. This guide targets 7.x; add 5.x support only as an explicit, tested requirement. Prefer maintaining the smallest version-specific adapter or a distinct entry point rather than reducing the entire modern codebase to the oldest possible feature set without a requirement.

### 19.1 What changes?

| Area | PowerShell 7 | Windows PowerShell 5.1 | Action |
| --- | --- | --- | --- |
| Executable | `pwsh.exe` | `powershell.exe` | Select explicitly |
| Runtime | Modern .NET | .NET Framework | Audit assemblies and .NET APIs |
| Platforms | Windows, Linux, macOS | Windows | Guard/reject Unix use for 5.1 |
| Output encoding | Usually UTF-8 no BOM | Varies significantly; often legacy/UTF-16 defaults | Specify per operation; test UTF-8 BOM scripts |
| Native argument passing | Improved in 7.3 | Legacy rules | Run real quoting tests in both |
| `ForEach-Object -Parallel` | Available in 7.x | Not built in | Use another design for 5.1 |
| `clean` function block | Available 7.3+ | Unavailable | Use `try/finally` |
| Ternary `? :` / null-coalescing `??` | Available 7.x | Unavailable | Use explicit `if` branches |
| Byte-preserving native redirection | Improved in 7.4 | Different behavior | Do binary I/O explicitly |
| Some old Windows modules | May need compatibility layer | Often native | Test object shape/serialization |
| Module editions | `Core` | `Desktop` | Declare and test edition compatibility |

### 19.2 Do not mistake an imported module for native 7.x support

PowerShell 7 on Windows has Windows PowerShell compatibility mechanisms that can import supported 5.1 modules through a background Windows PowerShell session. Objects crossing that boundary may be **serialized/deserialized**, losing live instance methods and original runtime behavior. `Import-Module -UseWindowsPowerShell` is a compatibility option, not a transparent guarantee.

Avoid mixing long chains of compatibility-proxy objects with modules expecting live objects. Verify parameter sets, object types, property names, error behavior, and architecture/bitness. For critical production integrations, test the actual Windows version, module version, domain/environment, and process architecture.

### 19.3 Explicit compatibility strategies

1. **7-only:** use `#Requires -Version 7.x` and modern APIs; this is preferred for new scripts.
2. **7 primary + 5.1 fallback:** isolate specific platform calls in a tested legacy adapter, preserving one data contract.
3. **Dual-runtime source:** use only verified shared syntax/APIs, explicit encoding, and a two-engine test matrix. Do not merely parse in one engine and assume the other works.
4. **5.1-only integration:** use a deliberately named launcher/process boundary when the module requires .NET Framework; document what crosses it and what is serialized.

When checking OS/platform in shared 5.1 source, do not use `$IsWindows`/`$IsLinux`/`$IsMacOS` unguarded as though they exist in 5.1. When calling .NET APIs, verify the target .NET Framework API exists. Avoid placing unsupported syntax in code that 5.1 must parse, **even inside an unreachable conditional branch**; parse-time failure occurs before runtime feature checks.

### 19.4 Legacy encoding and native-argument tests are mandatory

Include test cases with filenames such as `C:\Temp\Résumé [old]\input.json`, embedded quotes, empty arguments, CRLF, UTF-8-with/without BOM, native stderr, and nonzero exit codes. Validate process exit codes in both `-File` and selected host/invocation modes. Windows PowerShell 5.1's redirection and encoding defaults are not inherited by PowerShell 7.

### 19.5 Migration, not cargo cult

Do not copy legacy advice to suppress warnings, disable TLS validation, hard-code Windows PowerShell module locations, force TLS protocols via global .NET settings, or use aliases designed around old CMD behavior. Re-evaluate each practice against current PowerShell 7 and supported OS constraints.

Sources: [Microsoft — 5.1 versus 7.x](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell), [migration from 5.1](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/migrating-from-windows-powershell-51-to-powershell-7), [Windows PowerShell compatibility](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_windows_powershell_compatibility), [character encoding](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_character_encoding), [PowerShell cross-platform module guidance](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/writing-portable-modules).

## 20. Structure, responsibility, and modules

A PowerShell project can become as hard to maintain as a large application. Treat module boundaries, state ownership, side effects, and test seams as architectural concerns—not as reasons to create a framework.

### 20.1 Recommended project layout

For a small single-purpose tool, one coherent `.ps1` and one test file may be sufficient. For a growing tool with reusable capabilities:

```text
Project/
├── README.md
├── scripts/
│   └── Invoke-ProjectBuild.ps1      # Thin CLI entry point
├── src/
│   └── ProjectBuild/
│       ├── ProjectBuild.psd1        # Manifest (when distributing a module)
│       ├── ProjectBuild.psm1        # Import/exports and composition
│       ├── Public/
│       │   ├── Get-ProjectState.ps1
│       │   └── Invoke-ProjectBuild.ps1
│       └── Private/
│           ├── Read-BuildConfig.ps1
│           └── Resolve-BuildTool.ps1
├── tests/
│   ├── Get-ProjectState.Tests.ps1
│   └── Invoke-ProjectBuild.Tests.ps1
└── .github/workflows/             # Optional CI
```

This layout is **illustrative**, not mandatory. A module may import dot-sourced function definitions internally, but should deliberately export only its public API via `Export-ModuleMember`/manifest fields. File names and public/private folders are organizational conventions; PowerShell does not automatically discover their contents. Do not create one file per one-line helper or a mandatory dependency-injection framework.

### 20.2 Separate the layers that evolve independently

For nontrivial scripts, distinguish:

1. **CLI/host boundary:** parse arguments, choose exit code, display failures.
2. **Application operation:** orchestrate work and define success/partial failure.
3. **Data/domain logic:** validate and transform data without touching global machine state.
4. **Adapters:** filesystem, registry, network, native executable, OS-specific API.

A function should not both parse CLI switches, fetch HTTP data, edit registry settings, print colored output, and save an unrelated JSON cache. Split by **responsibility and ownership**, not by an arbitrary maximum line count. Data functions should accept inputs and return stable records, so tests can exercise them without administrator privileges or network access.

### 20.3 Module import and exports

Do not perform expensive, destructive, interactive, or network work at module import time. Module import should define behavior, load required dependencies, and fail clearly if prerequisites are missing. Avoid `Export-ModuleMember -Function *` for a public library; expose deliberate commands. Do not publish private helper functions or live global mutable state for convenience.

Use a manifest when publishing a reusable module: declare version, root module, author/license, compatible PowerShell editions/versions, dependencies and exported commands. Keep the manifest accurate; test both `Import-Module` and documented commands in a clean session.

### 20.4 Dependency directions and error boundaries

A data transformer should not need to know whether input came from `Invoke-RestMethod`, a JSON file, or the registry. Pass it normalized data. Likewise, a Windows adapter should not decide CLI colors or exit codes. Translate external errors into meaningful domain errors at the relevant boundary while preserving the original cause for diagnostics. Do not repeatedly catch/log/rethrow the same error at every layer.

### 20.5 State and side effects

Use parameters and return values for routine data flow. Keep mutable state local and owned. Avoid using `$global:`, `$script:` or module-wide hashtables as an accidental coordination bus. If a cache is justified, define its lifetime, invalidation policy, concurrency protection, and test reset. Explicitly distinguish configuration state from observed machine state.

Sources: [Microsoft — modules](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_modules), [module manifests](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_module_manifests), [scopes](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scopes), [portable modules](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/writing-portable-modules), [repository-wide architecture standard](README.md).

## 21. Performance and resource use

PowerShell is not the most economical choice for heavy per-element numeric computation or high-frequency loops. It is effective for orchestration, structured administrative work, APIs, file operations, and process management. Optimize only for a demonstrated workload; do not trade correctness and clarity for microscopic changes.

### 21.1 Common avoidable costs

- Repeatedly launching external processes in a loop instead of batching work.
- Repeated `Import-Module` or profile initialization in short-lived child `pwsh` processes.
- Materializing enormous collections (`@(...)`) when streaming is sufficient.
- Repeated `+=` on arrays, repeated string concatenation for large outputs, excessive object conversions and JSON serialization.
- Sorting/formatting output before the caller needs it, particularly when only a filtered subset is required.
- Calling `Where-Object` inside a hot loop when a simple `if` over in-memory objects is clearer and cheaper.
- Reading entire multi-GB files into memory rather than processing lines or streams.
- Calling `Get-ChildItem -Recurse` over unnecessary directory trees when the target subtree is known.
- Unbounded retries, parallel jobs, caches, transcript logs, and temporary files.

### 21.2 Choose appropriate collection and I/O strategies

```powershell
# Good for accumulating many objects:
$Values = [System.Collections.Generic.List[int]]::new()
for ($Index = 0; $Index -lt 10000; $Index++) {
    $Values.Add($Index)
}

# Good for streaming lines without a large in-memory document:
Get-Content -LiteralPath $LogFile -ReadCount 1000 |
    ForEach-Object {
        foreach ($Line in $_) {
            if ($Line.Contains('ERROR')) {
                $Line
            }
        }
    }
```

For very large or binary files, use .NET streams and make disposal explicit. Use `StringBuilder` for substantial repeated string appends where it measurably helps, not for two or three short concatenations. Prefer data representations appropriate to the API contract, not a blanket rule that `.NET is faster`.

### 21.3 Benchmark the real work

Use `Measure-Command` for quick comparisons; repeat measurements after warm-up, measure realistic file counts and input sizes, and record the runtime/OS/architecture. For process launch costs, test cold start separately from steady-state execution. For parallelization, include startup/serialization/synchronization overhead. Do not declare a performance problem solved by comparing two different workloads.

### 21.4 PowerShell-specific correctness under load

A script that is fast on ten files may fail on 100,000 because of array growth, output buffering, leaked streams, path depth, handle exhaustion, or memory pressure. Include both small edge-case fixtures and a bounded large fixture. Performance claims should include peak memory and failure/recovery behavior where material.

Sources: [Microsoft — arrays and performance consequences](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays), [parallel execution performance](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/performance/parallel-execution), [Microsoft — `Measure-Command`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/measure-command), [repository-wide performance standard](README.md).

## 22. Concurrency, jobs, and remoting

Concurrency is a tool for independently useful work, not a default coding style. It changes output ordering, object sharing, failure/cancellation behavior, and resource costs. A data race can corrupt results even if every individual command is valid.

### 22.1 `ForEach-Object -Parallel`

```powershell
$Results = @(
    $InputPaths |
        ForEach-Object -Parallel {
            $Path = $_
            [pscustomobject]@{
                Path   = $Path
                Exists = [System.IO.File]::Exists($Path)
            }
        } -ThrottleLimit 4
)
```

PowerShell 7's `ForEach-Object -Parallel` runs work in runspaces. Use a bounded `-ThrottleLimit`, account for work that completes out of order, and do not mutate ordinary shared collections from parallel blocks. `$using:Variable` makes caller values accessible, but does **not** magically turn mutable objects into thread-safe objects. Keep each unit of work independent and combine results after completion.

### 22.2 Jobs and process isolation

- `Start-Job` executes background work in a separate process; crossing the boundary can involve serialization and different available state.
- `Start-ThreadJob` uses threads/runspaces; shared in-process state can increase race risk.
- `ForEach-Object -Parallel` is convenient for many independent pipeline items, but small workloads can become slower because of scheduling overhead.
- Background jobs do not provide persistent delivery across crashes or reboots by themselves. If the product needs durable scheduling, use an appropriate OS scheduler/service and define recovery semantics.
- Check `Receive-Job`, completion/error states, stop/cancel behavior, and cleanup (`Remove-Job` where applicable). Do not assume that `Start-Job` means the work succeeded.

### 22.3 Cancellation, ordering, and shared resources

For every parallel operation, specify whether ordering matters, whether two items can write the same path, what happens on first failure, how cancellation stops work, and who owns cleanup. Bound worker count and queue depth. Do not add an unbounded `-Parallel` fan-out simply because the host has many CPU cores.

### 22.4 Remoting is a security and serialization boundary

Use the supported transport for the environment: PowerShell remoting on Windows may use WinRM; cross-platform PowerShell remoting can use SSH with an appropriately configured server-side PowerShell subsystem. Authentication, authorization, endpoint configuration, firewall rules, and version compatibility are explicit prerequisites.

Remote output can be deserialized. Do not rely on live .NET object methods surviving remoting. Validate command availability, remote edition/version, timeouts, and credentials on **the remote host**, not only locally. Avoid enabling unrestricted remoting or weakening host-key verification as a convenience.

Sources: [Microsoft — parallel execution](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/performance/parallel-execution), [`ForEach-Object`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/foreach-object), [PowerShell SSH remoting](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/ssh-remoting-in-powershell), [remoting requirements](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_remote_requirements), [PowerShell jobs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_jobs).

## 23. Help, comments, and documentation

The right documentation makes the script operable by someone who did not write it. Describe **how to invoke it**, **what it changes**, **what it returns**, **how it fails**, and **what it requires**. Do not use comments to narrate each obvious assignment.

### 23.1 Comment-based help for public commands

```powershell
function Get-ProjectState {
    <#
    .SYNOPSIS
        Returns the current state of one project directory.
    .DESCRIPTION
        Reads the project's configuration without modifying files.
        Throws if the directory cannot be read or the config is invalid.
    .PARAMETER LiteralPath
        Literal path to an existing project directory.
    .OUTPUTS
        System.Management.Automation.PSCustomObject
    .EXAMPLE
        Get-ProjectState -LiteralPath './example'
    .NOTES
        Requires PowerShell 7.4 or newer.
    #>
    [CmdletBinding()]
    param([Parameter(Mandatory)][string]$LiteralPath)
    # Implementation.
}
```

Use `.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER`, `.EXAMPLE`, `.INPUTS`/`.OUTPUTS`, and `.NOTES` where useful. Prefer valid executable examples over placeholder flags. `Get-Help <Command> -Full` should show usable guidance. Documentation that promises unsupported behavior is a bug.

### 23.2 Function comments and TODOs

Document non-obvious assumptions, expected side effects, exception/exit behavior, privilege needs, platform constraints, file formats, and why an apparently simpler implementation is unsafe. TODOs should name a concrete deficiency, reason, and ideally an issue reference; remove outdated comments after changes.

Avoid redundant line-by-line prose and banner art. A useful comment often says **why not**: why a tool's nonzero status counts as success, why a particular encoding is required, or why a Windows compatibility layer must remain isolated.

### 23.3 README and operator instructions

Every deployed script/module should document, proportionately: supported PowerShell versions, OS/architecture matrix, installation/dependencies, required permissions, CLI parameters, sample invocations, expected outputs, exit codes, `-WhatIf` behavior, effects on disk/system state, how to undo, logging/secrets behavior, and how to run tests.

Sources: [Microsoft — comment-based help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comment_based_help), [help examples](https://learn.microsoft.com/en-us/powershell/scripting/developer/help/examples-of-comment-based-help), [PowerShell approved verbs](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands), [repository-wide documentation requirements](README.md).

## 24. Static analysis, tests, and debugging

### 24.1 Required verification levels

For any nontrivial production script, perform **all applicable** checks:

1. **Parse:** no PowerShell syntax errors on the minimum supported engine.
2. **Static analysis:** run PSScriptAnalyzer; review warnings rather than blindly suppressing them.
3. **Unit tests:** verify parsing/transforms/validation with edge cases and negative tests.
4. **Integration tests:** exercise the actual filesystem, external programs, API shape, process exit codes, and `-WhatIf` behavior.
5. **Platform tests:** run on declared OS/architecture/runtime targets. A test only on Windows x64 does not verify Arm64 or Linux.
6. **Regression tests:** prove the previously broken case fails before a fix and passes after, when practical.
7. **Manual checks:** for privileged, interactive, GUI, or platform-specific behavior that automation cannot faithfully cover; record exactly what was checked.

### 24.2 PSScriptAnalyzer

PSScriptAnalyzer is the standard PowerShell static analyzer. It checks code for possible bugs, unsafe patterns, and style inconsistencies. It cannot prove correctness or secure behavior.

```powershell
Import-Module PSScriptAnalyzer -ErrorAction Stop
$Findings = @(Invoke-ScriptAnalyzer -Path './scripts' -Recurse -Severity Error,Warning)
$Findings | Format-Table RuleName, Severity, ScriptName, Line, Message -AutoSize
if ($Findings.Count -gt 0) {
    throw "PSScriptAnalyzer found $($Findings.Count) error/warning issue(s)."
}
```

Use a checked-in `PSScriptAnalyzerSettings.psd1` for deliberate rule configuration where helpful. Do not disable a rule just to quiet CI; justify each suppression locally. The analyzer's rules can vary by version: record/pin the tooling version in reproducible builds. Common useful rules flag unapproved verbs, possible uninitialized variables, plain-text passwords, unsafe `Invoke-Expression`, nonportable commands, and unnecessary `Write-Host`.

### 24.3 Pester tests

Use a **pinned, documented Pester major version**. The examples here use **Pester 5 syntax** (`Describe`, `It`, `BeforeAll`, `Should -Be`). Later major versions may change assertions and migration requirements; do not silently update the framework while keeping old commands.

```powershell
# tests/Resolve-BuildMode.Tests.ps1 — Pester 5
BeforeAll {
    . (Join-Path $PSScriptRoot '../src/Resolve-BuildMode.ps1')
}

Describe 'Resolve-BuildMode' {
    It 'normalizes a valid mode' {
        Resolve-BuildMode -Name 'debug' | Should -Be 'Debug'
    }

    It 'rejects an unknown mode' {
        { Resolve-BuildMode -Name 'invalid' } | Should -Throw
    }
}
```

Test observable results, not merely whether a mocked helper was called. Use Pester mocks **at external boundaries** (network/time/process/file adapter), not inside the core algorithm being tested. Use `$TestDrive` for isolated files. Never test file deletion against the developer's real home/workspace.

### 24.4 Parse without executing

```powershell
$Tokens = $null
$ParseErrors = $null
$null = [System.Management.Automation.Language.Parser]::ParseFile(
    (Resolve-Path -LiteralPath './scripts/Build.ps1').ProviderPath,
    [ref]$Tokens,
    [ref]$ParseErrors
)
if ($ParseErrors.Count -gt 0) {
    throw ($ParseErrors | ForEach-Object { $_.Message } | Out-String)
}
```

A successful parse is necessary but not sufficient. Unsupported syntax in a 5.1-targeted file may prevent startup even when it sits behind a feature guard.

### 24.5 Debugging and instrumentation

Use PowerShell's debugger, breakpoints, `Write-Debug`, `Write-Verbose`, `Trace-Command`, and focused repro scripts. Log meaningful operation boundaries and identifiers while redacting credentials. Do not insert repeated `Write-Host` calls into data-producing functions to trace them; that often creates output-contract bugs. Record command/engine versions and the actual error record, not a paraphrased guess.

### 24.6 CI example

```powershell
# Execute inside pinned pwsh with the required test/tool versions installed.
$ErrorActionPreference = 'Stop'
Import-Module PSScriptAnalyzer -ErrorAction Stop
Import-Module Pester -MinimumVersion 5.0 -ErrorAction Stop

$Issues = @(Invoke-ScriptAnalyzer -Path './scripts' -Recurse -Severity Error,Warning)
if ($Issues.Count -gt 0) {
    $Issues | Format-Table -AutoSize | Out-Host
    throw 'Static analysis failed.'
}

$Result = Invoke-Pester -Path './tests' -PassThru -Output Detailed
if ($Result.FailedCount -gt 0) {
    throw "$($Result.FailedCount) tests failed."
}
```

This sample assumes Pester 5 is the loaded major version; `-MinimumVersion 5.0` alone does not exclude later majors. **Pin an exact compatible release or bounded major in the environment** and verify with `(Get-Module Pester).Version` before invoking. Explicitly run Linux/macOS/Arm64 jobs when those platforms are supported, rather than marking them passed from a Windows-only pipeline.

Sources: [Microsoft — PSScriptAnalyzer](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/overview), [analyzer rules](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/rules/readme), [Pester v5 quick start](https://pester.dev/docs/v5/quick-start), [Pester v5 setup and teardown](https://pester.dev/docs/v5/usage/setup-and-teardown), [Pester v5 mocking](https://pester.dev/docs/v5/usage/mocking), [Pester v5/v6 migration](https://pester.dev/docs/migrations/v5-to-v6), [Microsoft — PowerShell debugger](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_debuggers).

## 25. Packaging, deployment, and repeatability

### 25.1 Treat the runtime and dependencies as deployment inputs

State the minimum supported PowerShell version and any required modules/native executables. A new Windows 11 installation includes Windows PowerShell 5.1, but does not imply a suitable PowerShell 7 installation. Do not hide this with a launcher that silently runs a different edition.

For dependencies, distinguish:

- **Built-in PowerShell commands** supplied by the declared engine/platform.
- **PowerShell modules** whose names, versions, repositories, and platform support are pinned or verified.
- **Native programs** whose executable names, versions, licensing, and architectures are checked.
- **System features/services** such as admin rights, a Task Scheduler component, WinRM/SSH, or specific Windows modules.

### 25.2 Install reproducibly

PowerShell 7.4+ includes `Microsoft.PowerShell.PSResourceGet` as the preferred package-management route for PowerShell resources. Prefer approved/trusted repositories, bounded dependency versions, and lockfile/manifest equivalents where tooling supports them. Do not blindly execute whatever a remote package repository returns at runtime without a dependency policy.

```powershell
Get-Module Microsoft.PowerShell.PSResourceGet -ListAvailable |
    Select-Object Name, Version, Path

# Example (review the selected repository and resolved version first):
# Install-PSResource -Name PSScriptAnalyzer -Scope CurrentUser
```

Installing a tool from a gallery is a deployment action, not something a library should perform at import time. Keep build/test tooling distinct from runtime dependencies.

### 25.3 Reproducible execution

For CI or unattended tasks, use a pinned `pwsh` release where feasible, `-NoProfile`, documented environment variables, a known working directory, deterministic input paths, and explicit time zone/culture assumptions. When writing persistent timestamps, prefer UTC and a precise ISO 8601 representation unless domain rules require local time.

### 25.4 Release and rollback

Document the install/uninstall process, persistent files, configuration migration, and rollback behavior. Scripts that modify system state must support repeat execution or state clearly when rerun is unsafe. For signed scripts, verify signatures after packaging. For native dependencies, ship or resolve the correct OS/architecture assets and verify their origin.

### 25.5 Keep developer convenience separate from production contracts

Personal PowerShell profiles, terminal fonts, aliases, local PATH entries, trusted workstations, and editor extensions are not dependencies an implementation may assume. A clean Windows 11 user profile and clean CI runner should produce understandable failures if prerequisites are missing.

Sources: [Microsoft — PowerShell installation](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell), [PSResourceGet/`Install-PSResource`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.psresourceget/install-psresource), [modules](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_modules), [profiles](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles), [support lifecycle](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle).

## 26. Complete script pattern

This example demonstrates a bounded Windows 11-first script that also works with PowerShell 7.4+ on Linux/macOS. It creates a JSON inventory of files under a specified directory. It uses literal paths, named parameters, a clear error boundary, structured records, UTF-8 output, a temporary file in the destination directory, `ShouldProcess`, and an explicit process exit code.

It is intentionally **not** a generic backup tool: it does not preserve file contents, follow symlinks intentionally, guarantee a durable disk flush, or recover from concurrent writes to the same destination. Do not expand its claims beyond what the code does.

**`scripts/Write-FileInventory.ps1`:**

```powershell
#Requires -Version 7.4
#Requires -PSEdition Core

<#
.SYNOPSIS
    Writes a JSON inventory of files under one directory.
.DESCRIPTION
    Enumerates files recursively, records their relative paths and byte sizes,
    and writes UTF-8 JSON without a BOM. The output directory must exist.
    Existing output requires -Force. Supports -WhatIf and -Confirm.
.PARAMETER Root
    Literal path to the source directory.
.PARAMETER OutputFile
    Literal destination path for the JSON report.
.PARAMETER Force
    Permit replacement of an existing report file.
.EXAMPLE
    pwsh -NoProfile -File ./scripts/Write-FileInventory.ps1 `
        -Root ./src -OutputFile ./inventory.json -WhatIf
.OUTPUTS
    A report summary object on successful write; no success output on -WhatIf.
#>
[CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'Medium')]
param(
    [Parameter(Mandatory)]
    [ValidateNotNullOrEmpty()]
    [string]$Root,

    [Parameter(Mandatory)]
    [ValidateNotNullOrEmpty()]
    [string]$OutputFile,

    [switch]$Force
)

Set-StrictMode -Version 3.0
$ErrorActionPreference = 'Stop'

function Get-FileInventory {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$RootDirectory
    )

    $Files = @(
        Get-ChildItem -LiteralPath $RootDirectory -Recurse -File -ErrorAction Stop |
            Sort-Object -Property FullName
    )

    foreach ($File in $Files) {
        [pscustomobject]@{
            RelativePath = [System.IO.Path]::GetRelativePath(
                $RootDirectory,
                $File.FullName
            )
            SizeBytes = [long]$File.Length
        }
    }
}

function Write-AtomicUtf8File {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$LiteralPath,

        [Parameter(Mandatory)]
        [string]$Content,

        [switch]$Overwrite
    )

    $Directory = [System.IO.Path]::GetDirectoryName($LiteralPath)
    $Temporary = Join-Path -Path $Directory -ChildPath (
        '.inventory-' + [guid]::NewGuid().ToString('N') + '.tmp'
    )

    try {
        [System.IO.File]::WriteAllText(
            $Temporary,
            $Content,
            [System.Text.UTF8Encoding]::new($false)
        )

        [System.IO.File]::Move($Temporary, $LiteralPath, $Overwrite.IsPresent)
    } finally {
        if ([System.IO.File]::Exists($Temporary)) {
            [System.IO.File]::Delete($Temporary)
        }
    }
}

try {
    # Validate the real read boundary rather than silently accepting a typo.
    $Source = (Resolve-Path -LiteralPath $Root -ErrorAction Stop).ProviderPath
    if (-not [System.IO.Directory]::Exists($Source)) {
        throw "Source is not a directory: '$Root'."
    }

    $Destination = [System.IO.Path]::GetFullPath($OutputFile)
    $Parent = [System.IO.Path]::GetDirectoryName($Destination)
    if (-not [System.IO.Directory]::Exists($Parent)) {
        throw "Output directory does not exist: '$Parent'."
    }

    if ([System.IO.Directory]::Exists($Destination)) {
        throw "Output path refers to a directory: '$Destination'."
    }

    if ([System.IO.File]::Exists($Destination) -and -not $Force) {
        throw "Output already exists; use -Force to replace it: '$Destination'."
    }

    $Entries = @(Get-FileInventory -RootDirectory $Source)
    $Report = [ordered]@{
        SourceDirectory = $Source
        GeneratedUtc = [datetime]::UtcNow.ToString('o')
        FileCount = $Entries.Count
        Files = $Entries
    }
    $Json = ConvertTo-Json -InputObject $Report -Depth 5

    if ($PSCmdlet.ShouldProcess($Destination, 'Write file inventory')) {
        Write-AtomicUtf8File -LiteralPath $Destination -Content $Json -Overwrite:$Force

        [pscustomobject]@{
            OutputFile = $Destination
            FileCount  = $Entries.Count
            Written    = $true
        }
    }

    exit 0
} catch {
    [Console]::Error.WriteLine("Inventory failed: $($_.Exception.Message)")
    exit 1
}
```

**Contract details:**

- `-WhatIf` still validates inputs and enumerates files, but does not write the report. `-Force` authorizes overwriting an existing report; it does not bypass `-WhatIf`.
- Empty directories produce a report with an empty `Files` collection and `FileCount = 0`.
- Only files are included; directory records are not. Symlink traversal follows the behavior of `Get-ChildItem` under the installed PowerShell version. If the product requires a specific link policy, implement and test it explicitly.
- A report can become out-of-date while files are changing. This is a best-effort inventory, **not** a filesystem snapshot.
- An output file placed inside the source tree may be included on subsequent runs. If that is not wanted, add a documented exclusion, with regression tests, rather than silently hard-coding an arbitrary filter.
- Same-directory temporary-file moves provide a better replacement pattern than writing the destination incrementally, but do not by themselves guarantee disk-level crash durability or solve concurrent-write conflicts.
- `-Force` and `-WhatIf` are supported at the public entry point. Internal helpers do not ask for confirmation again after `ShouldProcess` has authorized the one bounded write.

### 26.1 Integration tests for the example

**`tests/Write-FileInventory.Tests.ps1`** (Pester 5 syntax):

```powershell
BeforeAll {
    $Script = Join-Path $PSScriptRoot '../scripts/Write-FileInventory.ps1'
}

Describe 'Write-FileInventory.ps1' {
    It 'writes valid JSON and preserves a Unicode filename' {
        $Source = Join-Path $TestDrive 'source [1]'
        # Use the literal .NET API so brackets are not interpreted as a wildcard.
        $null = [System.IO.Directory]::CreateDirectory($Source)
        $InputFile = Join-Path $Source 'résumé.txt'
        Set-Content -LiteralPath $InputFile -Value 'sample' -Encoding utf8NoBOM
        $OutputFile = Join-Path $TestDrive 'report.json'

        $null = & pwsh -NoProfile -NonInteractive -File $Script `
            -Root $Source -OutputFile $OutputFile

        $LASTEXITCODE | Should -Be 0
        Test-Path -LiteralPath $OutputFile | Should -BeTrue

        $Report = Get-Content -LiteralPath $OutputFile -Raw -Encoding utf8 |
            ConvertFrom-Json
        $Report.FileCount | Should -Be 1
        $Report.Files[0].RelativePath | Should -Be 'résumé.txt'
    }

    It 'does not write under WhatIf' {
        $Source = Join-Path $TestDrive 'empty-source'
        $null = New-Item -ItemType Directory -Path $Source
        $OutputFile = Join-Path $TestDrive 'dry-run.json'

        $null = & pwsh -NoProfile -NonInteractive -File $Script `
            -Root $Source -OutputFile $OutputFile -WhatIf

        $LASTEXITCODE | Should -Be 0
        Test-Path -LiteralPath $OutputFile | Should -BeFalse
    }

    It 'fails without overwriting an existing report' {
        $Source = Join-Path $TestDrive 'source-existing'
        $null = New-Item -ItemType Directory -Path $Source
        $OutputFile = Join-Path $TestDrive 'existing.json'
        Set-Content -LiteralPath $OutputFile -Value 'original' -Encoding utf8NoBOM

        $null = & pwsh -NoProfile -NonInteractive -File $Script `
            -Root $Source -OutputFile $OutputFile 2>&1

        $LASTEXITCODE | Should -Be 1
        Get-Content -LiteralPath $OutputFile -Raw | Should -Match 'original'
    }
}
```

The example uses a backtick in the **test invocation** only to demonstrate syntax that PowerShell accepts; production code should generally use splatting for long invocations. As with all examples, test the actual script using your pinned engine and Pester major version. Additional tests should cover permission denial, nonexistent paths, file/directory confusion, empty output, existing output with `-Force`, a symlinked input, invalid JSON round-trip assumptions, and cleanup after a failed move.

### 26.2 Why the boundaries are arranged this way

- The entry point handles user parameters, target validation, confirmation, and process exit status.
- `Get-FileInventory` enumerates and transforms filesystem records; it knows nothing about JSON persistence or CLI exit codes.
- `Write-AtomicUtf8File` owns temporary-file creation, replacement, encoding, and cleanup; it knows nothing about inventory business rules.
- The JSON representation is created once from a named record shape; the human-facing success output is separate.
- This is enough decomposition for the task. Introducing a generic repository factory, filesystem service registry, logging framework, or global application context would add coupling rather than remove it.

Sources: [Microsoft — advanced functions and ShouldProcess](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute), [return/output](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_return), [file paths](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_filesystem_provider), [UTF-8](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_character_encoding), [Pester v5](https://pester.dev/docs/v5/quick-start).

## 27. Agent implementation and review checklist

The following is a **required workflow**, not a request to generate boilerplate. Use it proportionately to the task. Do not mark an item verified unless it was actually checked.

### 27.1 Before writing code

- [ ] Read the repository README, existing scripts/modules/tests, and this guide. Identify related commands and their public contracts.
- [ ] Define the supported PowerShell version, OS, CPU architecture, module set, privilege model, and external executables.
- [ ] Record what the script **reads**, **writes**, **deletes**, **launches**, **downloads**, or **changes** in system state.
- [ ] Define parameters, input validation, success output shape/cardinality, errors, exit codes, and `-WhatIf` behavior.
- [ ] Identify potentially dangerous inputs: remote data, paths, credentials, wildcard expansion, user-provided executable paths, and scripts supplied by other components.
- [ ] Decide where state is owned and which parts should be pure transformations versus side-effecting adapters.
- [ ] Confirm whether 5.1 support is actually required. If not, use PowerShell 7 idioms without unnecessary compatibility clutter.

### 27.2 While implementing

- [ ] Spell out commands (no aliases); use approved Verb-Noun names and the repository's formatting convention.
- [ ] Keep filenames and executable arguments as separate values; do not concatenate a shell command string and evaluate it.
- [ ] Use `$PSScriptRoot`/explicit input paths rather than relying on the current working directory.
- [ ] Use `-LiteralPath` where a path is literal. Verify mutation boundaries, symlink behavior, and destination existence.
- [ ] Use `-ErrorAction Stop` or appropriate terminating errors for required operations; capture native exit codes immediately.
- [ ] Ensure function data output contains no accidental `New-Item`/formatting/debug objects.
- [ ] Define exactly what arrays, empty outputs, nulls, key casing, and serialization depths mean to callers.
- [ ] Avoid global preferences/state inside reusable modules. Do not mutate the invoker's environment without an explicit API contract.
- [ ] Use `ShouldProcess` for significant mutating public commands; verify `-WhatIf` actually blocks side effects.
- [ ] Dispose owned resources; clean up temporary files on both success and failure.
- [ ] Do not install dependencies, access the network, or change system settings merely on import.
- [ ] Keep OS/architecture-specific code in narrow adapters; maintain one shared result contract.
- [ ] Do not add layers solely to make files shorter or satisfy arbitrary metrics. Each helper must have a coherent responsibility.

### 27.3 Before reporting completion

- [ ] Parse with the minimum supported PowerShell engine. Confirm PowerShell **version and edition** from the actual test session.
- [ ] Run PSScriptAnalyzer with the project's rules; explain any intentional suppression.
- [ ] Run Pester tests covering success, empty/boundary cases, errors, `-WhatIf`, and meaningful reruns.
- [ ] Run the actual script in `pwsh -NoProfile -NonInteractive -File ...`; check both the returned data and `$LASTEXITCODE` at the caller boundary.
- [ ] Test arguments containing spaces, brackets, Unicode, quotes, and empty strings, especially when invoking native programs.
- [ ] Check UTF-8 handling, JSON depth, array cardinality, CSV type conversion, and file output round-trips where relevant.
- [ ] Test a nonexistent path, permission-denied path, preexisting output, partial failure, and cleanup.
- [ ] Test non-Windows filesystems/environment variables if Linux/macOS support is claimed.
- [ ] Test native module/executable loading and process architecture if Arm64 support is claimed.
- [ ] Test using **`powershell.exe` 5.1**, not `pwsh`, if 5.1 compatibility is claimed. Check encoding and syntax separately.
- [ ] Verify dependency/install/release paths on a clean environment, not only the developer's personal profile.
- [ ] Update help, README, module manifest, and compatibility matrix to describe **actual** behavior.
- [ ] Report precisely which OS/runtime/architecture combinations were tested and which were not.

### 27.4 Regression traps that must not be waved away

| Trap | Symptom | Required proof |
| --- | --- | --- |
| Extra success output | Return value becomes an unexpected array | Assert exact output count and object type |
| Scalar/array unwrapping | One result works differently than zero or many | Test 0, 1, and multiple results |
| Non-terminating error | Script continues after required step fails | Force the failure and assert the downstream step did not run |
| Native exit code | `try/catch` misses failed executable | Test actual nonzero exit and captured status |
| Native quoting | Spaces/quotes/empty args are mutated | Echo/inspect received argument vector in a fixture |
| Wildcard path | `[name]` path matches unexpectedly | Test literal brackets and wildcard characters |
| Destructive root | Empty/relative/symlink path escapes boundary | Test rejected roots and links; use `-WhatIf` |
| Encoding divergence | Accented characters corrupted on 5.1 | Round-trip non-ASCII text with appropriate BOM policy |
| Format in pipeline | CSV/JSON contains formatting records | Assert deserialized output schema |
| Platform assumption | Registry or Windows DLL imported on Unix | Import/execute on declared Unix target |
| Architecture assumption | x64 DLL loaded by Arm64 `pwsh` | Test OS and process architecture plus native load |
| Module import side effect | `Import-Module` changes machine state | Import in clean isolated environment and assert no mutation |
| Global session pollution | Function alters caller preferences/PATH | Snapshot and assert values before/after |
| Parallel shared state | Missing/duplicate/unsorted results | Stress repeated interleavings and count/invariant checks |
| Retry ambiguity | A POST/write applied twice | Test timeout-after-commit and retry policy |
| Fake test confidence | Mocked code bypasses real bug | Add one integration test at the real boundary |

### 27.5 Required completion report

An implementation agent should report, in this order:

1. **Scope:** Files changed, entry points, user-visible contract, PowerShell/version/platform targets.
2. **What was implemented:** Specific functions and the responsibility each owns; key error, I/O, and safety behavior.
3. **Verification:** Exact test/lint/parse commands, results, OS/edition/architecture, and representative edge cases.
4. **Regression precautions:** Nearby behavior checked, things deliberately **not** rewritten, and compatibility constraints preserved.
5. **Residual uncertainty:** Anything not executed or externally verified; environments, privileges, devices, services, modules, and platforms still needing real tests.

Do not claim tests passed without running them. Do not present pseudocode or static inspection as a working script. Do not rewrite functioning code into a new architecture merely to make it look cleaner. Fix real failure mechanisms, preserve existing guarantees, and keep the next change local.

Sources: [repository-wide review/verification requirements](README.md), [Microsoft — PSScriptAnalyzer](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/overview), [Pester v5](https://pester.dev/docs/v5/quick-start), [Google Engineering Practices — reviewing code](https://google.github.io/eng-practices/review/reviewer/looking-for.html).

## 28. Reference library

These are primary technical references, not merely suggested reading. Microsoft Learn generally includes a version selector; consult the version that matches the script's declared target. A link to a current PowerShell 7 page does **not** prove a feature exists in 5.1 or every older 7.x minor release.

### 28.1 Core language and command behavior

- Microsoft — [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- Microsoft — [`pwsh` and command-line options](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh)
- Microsoft — [Parsing and native arguments](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing)
- Microsoft — [Quoting](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_quoting_rules)
- Microsoft — [Comparison operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators)
- Microsoft — [Automatic variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables)
- Microsoft — [Preference variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables)
- Microsoft — [Functions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions)
- Microsoft — [Advanced parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters)
- Microsoft — [`CmdletBinding` / `ShouldProcess`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute)
- Microsoft — [Scopes](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scopes)
- Microsoft — [Output streams](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_output_streams)
- Microsoft — [Error handling](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_error_handling)
- Microsoft — [Redirection](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection)

### 28.2 Data, files, security, and modules

- Microsoft — [Character encoding](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_character_encoding)
- Microsoft — [Arrays](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays)
- Microsoft — [JSON conversion](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/convertfrom-json)
- Microsoft — [Filesystem provider](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_filesystem_provider)
- Microsoft — [Modules](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_modules)
- Microsoft — [Writing portable modules](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/writing-portable-modules)
- Microsoft — [Execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
- Microsoft — [Preventing script injection](https://learn.microsoft.com/en-us/powershell/scripting/security/preventing-script-injection)
- Microsoft — [PowerShell security features](https://learn.microsoft.com/en-us/powershell/scripting/security/security-features)
- Microsoft — [Approved cmdlet verbs](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands)

### 28.3 Platform support and compatibility

- Microsoft — [Support lifecycle](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle)
- Microsoft — [Install on Windows](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows)
- Microsoft — [Install on Linux](https://learn.microsoft.com/en-us/powershell/scripting/install/linux-overview)
- Microsoft — [Install on macOS](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-macos)
- Microsoft — [PowerShell on Arm](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-on-arm)
- Microsoft — [Differences on non-Windows](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/unix-support)
- Microsoft — [5.1 versus 7.x](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell)
- Microsoft — [Windows PowerShell compatibility](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_windows_powershell_compatibility)
- Microsoft .NET — [RID catalog](https://learn.microsoft.com/en-us/dotnet/core/rid-catalog)

### 28.4 Tooling and external engineering guidance

- Microsoft — [PSScriptAnalyzer overview](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/overview)
- Microsoft — [PSScriptAnalyzer rules](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/rules/readme)
- Pester project — [Pester 5 quick start](https://pester.dev/docs/v5/quick-start), [test isolation](https://pester.dev/docs/v5/usage/setup-and-teardown), [mocking](https://pester.dev/docs/v5/usage/mocking)
- Pester project — [Pester 5 to 6 migration](https://pester.dev/docs/migrations/v5-to-v6)
- Google — [Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- Google — [Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- Google — [Code Review: what to look for](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- This repository — [Code Quality and Maintenance Review Standard](README.md), [Bash guide](bash-style-guide.md), [Python guide](python-style-guide.md)

---

**Final principle:** A reliable PowerShell script has a known runtime, clean data output, explicit native process handling, bounded side effects, tested failure paths, and clear ownership. Prefer changes that make those guarantees easier to verify. Do not mistake fewer lines, more helpers, or a clean linter result for engineering quality.
