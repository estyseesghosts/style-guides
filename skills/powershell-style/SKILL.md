---
name: powershell-style
description: Write and review PowerShell 7 scripts and modules following this repository's style, covering .ps1/.psm1/.psd1 files, pwsh invocation, advanced functions, PSScriptAnalyzer checks, and Pester tests. Use for any PowerShell scripting or module task.
---

# Powershell Style

Write and review PowerShell 7 (`pwsh`) scripts and modules so data output,
diagnostics, and process status stay separate and failures are explicit.
This skill distills `pwsh-style-guide.md`; the repo-wide standard in
`README.md` applies first.

## When to use this skill

*   Writing or editing `.ps1` scripts, `.psm1` script modules, or `.psd1`
    manifests/data files.
*   Reviewing PowerShell for correctness, error handling, and safety.
*   Calling native programs (`git`, `ffmpeg`, `cargo`) from PowerShell.
*   Windows automation, cross-platform scripts, or CI steps run via `pwsh`.

## When not to use this skill

*   Bash/Zsh shell scripts (`.sh`, `.bash`, `.zsh`) - use the `bash-style`
    or `zsh-style` skill instead. PowerShell has an object pipeline, not a
    text pipeline; do not copy Bash quoting, `$@`, or backslash escaping.
*   Windows PowerShell 5.1 (`powershell.exe`) as the primary target without
    an explicit legacy requirement - default new work to `pwsh`.
*   `.bat`/`.cmd` launchers - keep them thin wrappers, not the
    implementation.

## Prerequisites

*   PowerShell 7 on `pwsh` (7.4+ recommended; state the exact minimum the
    script actually needs via `#Requires`). Check with
    `$PSVersionTable.PSVersion` and `$PSVersionTable.PSEdition`
    (`Core` for 7.x, `Desktop` for 5.1).
*   PSScriptAnalyzer and Pester 5 for analysis/tests when available;
    record their versions in reproducible builds.
*   Declare native executables, modules, and OS/architecture the script
    depends on before writing code.

## Workflow

1.  Read `README.md`, then `pwsh-style-guide.md` for the relevant section.
    Read surrounding scripts/tests and trace one full call path.
2.  Fix the runtime contract: minimum `pwsh` version, OS/architecture,
    privilege needs, inputs, success-output shape, errors, and exit codes.
    Add `#Requires -Version` / `#Requires -PSEdition Core` only for features
    actually required.
3.  Put `param()` at the boundary with `[CmdletBinding()]`, typed and
    validated parameters, and named arguments at every call site.
    Entry points set `Set-StrictMode -Version 3.0` and
    `$ErrorActionPreference = 'Stop'`; reusable modules use per-command
    `-ErrorAction Stop` instead of mutating the caller's session.
4.  Separate the CLI boundary (args, exit code) from work functions.
    Functions emit clean data on the success stream; diagnostics go to
    `Write-Verbose`/`Write-Warning`/`Write-Information`, never as data.
5.  Handle every failure path: `-ErrorAction Stop` for required commands,
    `try`/`catch`/`finally` for cleanup, and immediate `$LASTEXITCODE`
    capture after native programs.
6.  Verify in order: parse on the minimum supported engine, run
    PSScriptAnalyzer, run Pester tests (0/1/many results, errors,
    `-WhatIf`, reruns), then execute via
    `pwsh -NoProfile -NonInteractive -File ...` and check output and exit
    code. Report exactly which OS/runtime/architecture was tested.

## Examples

Minimal complete script - inventory files under a literal directory path
and write UTF-8 JSON atomically:

```powershell
#Requires -Version 7.4
#Requires -PSEdition Core

<#
.SYNOPSIS
    Writes a JSON file inventory for one directory.
.DESCRIPTION
    Records relative paths and sizes as UTF-8 JSON (no BOM).
    Existing output requires -Force. Supports -WhatIf.
.PARAMETER Root
    Literal path to the source directory.
.PARAMETER OutputFile
    Literal destination path for the JSON report.
.PARAMETER Force
    Permit replacement of an existing report.
.EXAMPLE
    pwsh -NoProfile -File ./Write-FileInventory.ps1 -Root ./src -OutputFile ./inventory.json -WhatIf
.OUTPUTS
    A summary object on a successful write; nothing on -WhatIf.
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
    [OutputType([pscustomobject])]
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
    $Source = (Resolve-Path -LiteralPath $Root -ErrorAction Stop).ProviderPath
    if (-not [System.IO.Directory]::Exists($Source)) {
        throw "Source is not a directory: '$Root'."
    }

    $Destination = [System.IO.Path]::GetFullPath($OutputFile)
    $Parent = [System.IO.Path]::GetDirectoryName($Destination)
    if (-not [System.IO.Directory]::Exists($Parent)) {
        throw "Output directory does not exist: '$Parent'."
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

Invoke it noninteractively:

```powershell
pwsh -NoProfile -NonInteractive -File ./Write-FileInventory.ps1 -Root ./src -OutputFile ./inventory.json -WhatIf
```

Analyze (when PSScriptAnalyzer is installed):

```powershell
$Issues = @(Invoke-ScriptAnalyzer -Path '.' -Recurse -Severity Error,Warning)
$Issues | Format-Table RuleName, Severity, ScriptName, Line, Message -AutoSize
if ($Issues.Count -gt 0) { throw "PSScriptAnalyzer found $($Issues.Count) issue(s)." }
```

## Common pitfalls

❌ **Don't** use aliases (`gci`, `ls`, `cat`, `rm`, `?`, `%`, `iex`) or
unapproved verbs (`Process-Thing`, `Do-Stuff`) in committed code.
✅ **Do** spell out commands and use approved `Verb-SingularNoun` names;
check with `Get-Verb`. `Test-*` returns a truth value; `Get-*` only reads.

❌ **Don't** leak incidental output: an uncaptured `New-Item` result makes
the caller receive two values, not one.
✅ **Do** capture or discard with `$null = ...`; any uncaptured success
output is part of the function's return value.

❌ **Don't** build `"git status -- $Path"` or pipe text to
`Invoke-Expression`, and don't assume `& $CommandString` tokenizes it.
✅ **Do** call `& $Executable @Arguments` with a separate argument array,
and capture `$LASTEXITCODE` immediately after.

❌ **Don't** rely on `try/catch` or `$?` to catch a failed native program,
and don't use `-ErrorAction SilentlyContinue` to hide a broken operation.
✅ **Do** check `$LASTEXITCODE -ne 0` and `throw` with context; use
`-ErrorAction Stop` where failure must abort.

❌ **Don't** compare `$Collection -eq $Value` for null checks or write
`Write-Host` inside a data-producing function.
✅ **Do** write `$null -eq $Result`, and send diagnostics to
`Write-Verbose`/`Write-Warning` so the success stream stays clean.

❌ **Don't** use `-Path` for user-supplied filenames, backtick line
continuation, or `Format-Table | Export-Csv`.
✅ **Do** use `-LiteralPath`, break lines after `|`, and format only at
the display boundary - never in the middle of a data pipeline.

❌ **Don't** let a library function call `exit`, set session-wide
preferences, or prompt in CI.
✅ **Do** keep `exit` at the CLI entry point and fail fast under
`-NonInteractive` instead of hanging on a mandatory prompt.

## Best practices

*   Use `pwsh` for new scripts; use `powershell.exe` only when 5.1 is
    intentionally required, and test it separately when claimed.
*   Indent 4 spaces, opening brace on the declaration line, `param()` one
    parameter per line, pipeline breaks after `|`. Prefer single quotes
    unless interpolation is needed; use `$()` for complex expansion.
*   Type parameters at boundaries (`[string]`, `[int]`, `[switch]`),
    validate with `[ValidateSet()]`/`[ValidateRange()]`/
    `[ValidateNotNullOrEmpty()]`, and prefer `[switch]$Force` over
    string flags.
*   Use `@(...)` when a collection is required at 0/1/many results,
    `[pscustomobject]` for records and `[ordered]@{}`/hashtables for
    lookup; avoid `$Array += $Item` in hot loops.
*   Gate side-effecting public commands with `SupportsShouldProcess` and
    `$PSCmdlet.ShouldProcess(...)`; verify `-WhatIf` blocks writes.
*   Build paths with `Join-Path`/`[System.IO.Path]` and `$PSScriptRoot`;
    never hard-code separators or assume the working directory.
*   Specify UTF-8 at I/O boundaries (`-Encoding utf8`/`utf8NoBOM`); parse
    JSON/CSV as data with explicit `-Depth`, never as code or via regex.
*   Never evaluate untrusted strings, disable certificate validation, or
    embed secrets in source, URLs, native-process arguments, or logs.
*   Isolate OS-specific code behind `$IsWindows`/`$IsLinux`/`$IsMacOS`
    plus a `Get-Command` availability check; keep one shared result shape.
*   Add comment-based help (`.SYNOPSIS`, `.PARAMETER`, `.EXAMPLE`,
    `.OUTPUTS`) to public commands with runnable examples.

## Reference files

*   `pwsh-style-guide.md` (repository root) - full authoritative guide:
    runtime contract, quoting, native calls, security, cross-platform and
    Arm64 rules, 5.1 compatibility, and the complete script pattern.
*   `README.md` (repository root) - repo-wide code review standard;
    applies before any language-specific advice.
