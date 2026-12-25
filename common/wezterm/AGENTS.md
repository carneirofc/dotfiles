# wezterm

- `wezterm.lua` must never raise: load every module and side effect through `utils/safe.lua` (`safe.require`), so a broken module degrades to the inline `FALLBACK` instead of killing the terminal. It only wires modules.
- Settings go in `config/`, helpers in `utils/` (no config values), platform branches only in `config/platform.lua` and `utils/platform.lua`.

## Verification

- Start WezTerm and open the debug overlay (`CTRL+SHIFT+L`): no errors. Fallback colours mean the real config failed to build.
