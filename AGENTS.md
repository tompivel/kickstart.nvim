# Repository Guidelines

## Project Structure & Module Organization

This is a customized Kickstart Neovim configuration targeting Neovim 0.12+.
`init.lua` contains editor settings and numbered sections for plugins, Telescope,
LSP, formatting, completion, and Treesitter.

- `lua/custom/plugins/`: personal plugin modules, automatically required by
  `init.lua` in that directory. Modules must execute `vim.pack.add` and setup
  calls; returned Lazy-style specification tables are ignored.
- `lua/kickstart/plugins/`: optional modules explicitly enabled from the main
  configuration. Presence on disk does not imply activation.
- `after/ftplugin/`: buffer-local overrides, such as Markdown conceal settings.
- `lua/kickstart/health.lua`: environment checks.
- `doc/`, `README.md`, `README_CUSTOM.md`: help and setup documentation.
- `nvim-pack-lock.json`: native plugin revisions; `lazy-lock.json` is legacy.

There is no application build, dedicated test directory, or asset pipeline.

## Build, Test, and Development Commands

- `nvim`: start the configuration; initial startup may download plugins/tools.
- `stylua --check .`: check Lua formatting without modifying files.
- `stylua init.lua lua/custom/plugins/example.lua`: format changed Lua files.
- `:checkhealth kickstart`: check Neovim and basic external dependencies.
- `:checkhealth vim.lsp` and `:Mason`: inspect LSP attachment and installed tools.
- `:lua vim.pack.update(nil, { offline = true })`: inspect plugin updates locally.

## Coding Style & Naming Conventions

Follow `.stylua.toml`: two-space Lua indentation, Unix line endings, 160-column
width, preferred single quotes, and omitted call parentheses where supported.
The editor's four-space indentation defaults are separate from repository style.
Use descriptive snake_case module names, local variables, and existing section
boundaries. Use native `vim.pack` and `vim.lsp.config`/`vim.lsp.enable` patterns.
Keep formatter tools separate from language servers.

## Testing Guidelines

No automated test framework or coverage threshold is configured. Run formatting
checks and manually validate affected behavior in a fresh Neovim session. For LSP
changes, open a representative project, verify attachment, and exercise `grd`
(definition) and `grr` (references). For filetype changes, check buffer-local
options. The formatting workflow is restricted to the upstream repository, so
run checks locally on forks.

## Commit & Pull Request Guidelines

History uses short descriptive subjects, sometimes with `fix:`; no strict commit
prefix convention is evident. Keep commits focused and state the concrete change.
PRs should explain behavior, validation, and new dependencies; link relevant
issues and include screenshots for visible UI changes. Follow the PR template's
instruction to verify the intended base repository before submission.
