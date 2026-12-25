# linux

- Arch-based only. Install with `pacman`, always a full `-Syu`, never a partial `-Sy`. AUR-only packages are optional and skipped where no configured repo has them.
- Scripts use `set -eu -o pipefail`, resolve paths from their own location and are idempotent. A new standalone setup script gets a step in `setup-linux.bash`.
- System-wide files are installed by the folder's `setup.bash` with `sudo`, never by hand-written instructions only.
- A folder's standalone script and the ansible role must agree on destination paths.
- A new tool needs `linux/<tool>/`, a `setup_<tool>` task in the ansible role and a README section.

## Verification

- `./linux/bootstrap.sh --check` succeeds.
