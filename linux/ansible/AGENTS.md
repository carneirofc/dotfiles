# ansible

- `tasks/main.yml` runs one `pacman -Syu` up front; tasks never refresh the package lists on their own.
- Read each `setup_<tool>` toggle with `| default(false) | bool`: ansible-core 2.19+ rejects string conditionals.
- File lists live in `vars/main.yml` and point at `linux/<tool>/` or `common/<tool>/`; tasks never carry their own copies of configs.
- Configs are copied, not symlinked: trees through `copy-tree.yml` (git-tracked files only), old links removed by `remove-links.yml`, optional packages through `install-optional.yml`.
- Per-machine overrides go in the git-ignored `local.yml`; document them in `local.example.yml`.
- Set `become: true` per task, not at play level.
