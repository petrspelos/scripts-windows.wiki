# PowerShell helpers

Requires PowerShell 7. Add the repository's `scripts` directory to your user PATH
in Windows Environment Variables, then open a new PowerShell terminal. Keep the
scripts together: all three commands load `helper-configuration.ps1` beside them.

Run `setup` to diagnose all supported variables and check that `qc` resolves to
this repository. It never changes environment variables, PATH, aliases, or your profile.

## Configuration

All directory paths must be absolute, without surrounding quotes in their values.
Commands read the current process environment, so temporary overrides work:

```powershell
$env:quickcd_work = 'C:\work'
qc                         # List directory shortcuts
qc work                    # Navigate in this PowerShell session
```

For persistent configuration, use Windows Environment Variables or:

```powershell
[Environment]::SetEnvironmentVariable('quickcd_work', 'C:\work', 'User')
```

Open a new terminal after persistent environment or PATH changes.

| Variable | Directory |
| --- | --- |
| `AMNESIA_TCP_RELEASE_DIR` | Source containing `Amnesia.exe` |
| `AMNESIA_MP_CLIENT_DIR` | Source containing client `.dll`, `.exe`, and `.json` files |
| `AMNESIA_MP_RESOURCES_DIR` | Source resources tree (may be empty) |
| `AMNESIA_STAGING_DIR` | Staging output; created if missing |
| `AMNESIA_GAME_DIR` | Installed game output; created if missing |
| `quickcd_<key>` | Existing directory for `qc <key>` |

## Copying

```powershell
copy-amnesia                                      # List options and configuration; copy nothing
copy-amnesia -Output staging
copy-amnesia -Output installed-game
copy-amnesia -Output staging,installed-game -WhatIf
```

`staging` requires the release, client, resources, and staging variables,
`Amnesia.exe`, and at least one matching client file. It copies the executable
into the output root, matching top-level client files into `multimnesia.client`,
and the resources tree into the output root. `installed-game` requires only the
resources and game variables and copies resources into the game directory.
Hidden files and empty directories are included.

Every invocation must explicitly select its outputs. Copies overwrite matching
files and preserve destination-only files. Required configuration and staging
artifacts are checked before copying; validation stops at the first error.
`-WhatIf` previews the copy operations without writing.

Source/destination overlap and junctions are not checked. Choose your source and
output directories accordingly; the command performs the requested filesystem copies.

Failures stop immediately and return a nonzero exit code with the failed operation.
Earlier copies may already have completed; there is no rollback. Successful copies
return zero. A file/directory type conflict is reported as a filesystem failure.

## Development

Pester is needed only for development. Tests support Pester 3.4 and 4.10.1:

```powershell
Install-Module Pester -RequiredVersion 4.10.1 -Scope CurrentUser
Import-Module Pester -RequiredVersion 4.10.1
Invoke-Pester ./tests -EnableExit
```

Tests use temporary directories and invoke copy commands in child PowerShell
processes to verify exit codes. See the repository's
[contributor guide](https://github.com/petrspelos/scripts-windows/blob/master/CONTRIBUTING.md)
for code conventions and the
[PowerShell decision](https://github.com/petrspelos/scripts-windows/blob/master/docs/adr/0001-powershell-helpers.md)
for the runtime choice.
