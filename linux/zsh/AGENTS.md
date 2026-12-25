# zsh

- Deployed only by the ansible role; nothing is written to `/usr/share/zsh`.
- Aliases and exports go in the matching template, not in `zshrc.j2`; prompt tweaks go in `p10k.zsh`.
- Keep template variables in step with the role's `defaults/main.yml` and `vars/main.yml`. Changing the login shell is opt-in (`zsh_login_shell`).

## Verification

- After a playbook run, `zsh -i -c 'echo ok'` prints only `ok`, and `p10k configure` is not re-prompted.
