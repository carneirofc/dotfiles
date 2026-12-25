# nvim

- Load order in `lua/carneirofc/init.lua` is fixed: LSP last, because it depends on plugins.
- One `plugins/setup-<plugin>.lua` per plugin, registered in `plugins/init.lua`; delete it when the plugin goes.
- Configure servers with `vim.lsp.config` and `vim.lsp.enable`, never `require('lspconfig').<server>.setup` (removed in nvim-lspconfig v3).
- Mason-installable servers go in `mason_servers`, system ones in `system_servers`, none-ls tools in `mason_tools` plus `setup_null_ls`. Keep the README Neovim dependency list in step.
- `lazydev.nvim` provides the lua_ls workspace; do not set `Lua.workspace.library`.
- `<C-h/j/k/l>` are window navigation: plugins and LSP must not rebind them.
- Python, perl, ruby and node providers are disabled; no plugin may depend on them.
- Do not use galaxyline's built-in `Diagnostic*` or `GetLspClient` providers: they call deprecated LSP APIs.

## Verification

- `nvim --headless -c 'messages' -c 'qa!'` prints nothing; any output is a startup error or deprecation.
- `nvim --headless -c 'checkhealth vim.deprecated vim.provider null-ls vim.lsp' -c 'w! /tmp/h.txt' -c 'qa!'`: no `ERROR` in `/tmp/h.txt` from this config.
- `mason-lspconfig` skips `ensure_installed` under `--headless`; force it with `require("mason-lspconfig.features.ensure_installed")()` after a registry refresh.
