# windows

- The account is locked down: copy files, never symlink; no elevation, no Developer Mode.
- Copy directories with `Install-Tree` (git-tracked files only). Nothing in a destination is ever deleted.
- Only configs that need Windows-specific values get a variant here; the rest come from `common/`.
- Zellij installs to `%APPDATA%\Zellij\config` with a capital Z; the lower-case dir is never read.
- A new config needs an `Install-File` or `Install-Tree` block in `setup-windows.ps1` and its destination in the README "Windows setup" section.

## Verification

- `pwsh -File .\windows\setup-windows.ps1` twice in a row: the second run reports no errors and changes nothing. `zellij setup --check` for the zellij copy.
