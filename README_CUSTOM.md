# Tom's Neovim configuration

Customized Kickstart setup using Neovim's native `vim.pack` plugin manager.
Requires Neovim 0.12+; the local installation is 0.12.6.

## Layout and maintenance

- `init.lua`: editor options, plugin installation, search, LSP, formatting,
  completion, Treesitter, and enabled optional modules.
- `lua/kickstart/plugins/`: extra plugin configurations. Indent guides, lint
  hooks, autopairs, and Git hunk mappings are enabled. Neo-tree and the Go
  debugging example are disabled.
- `lua/custom/plugins/init.lua`: requires every sibling Lua module. Custom
  modules must execute their installation/setup code themselves.
- `after/ftplugin/markdown.lua`: sets Markdown conceal level to 2.
- `nvim-pack-lock.json`: current plugin revisions. `lazy-lock.json` is a
  leftover from the previous plugin manager.

Inspect updates with `:lua vim.pack.update(nil, { offline = true })`; fetch
updates with `:lua vim.pack.update()` (`:write` applies, `:quit` cancels).
Use `:Mason` to inspect/install language tools and `:checkhealth kickstart`
for basic environment checks. External dependencies include Git, make, a C
compiler, ripgrep, fd, and the tree-sitter CLI; language tools need their
respective runtimes. Nerd Font icons are enabled.

## Editor and plugins

- **Editing:** Space is both leader keys; four-space expanded tabs by default
  (guess-indent/filetype rules can override them), absolute line numbers,
  mouse support, persistent undo, smart-case search, visible whitespace,
  cursor-line highlighting, and splits opening right/below. System clipboard
  synchronization is commented out.
- **Appearance:** Gruvbox dark with hard contrast overrides the initially
  loaded Tokyo Night theme. Which-key displays shortcuts; mini.nvim provides
  the status line, text objects, and surround operations. Indent guides,
  automatic bracket pairing, TODO highlighting, and Gitsigns are enabled.
- **Search:** Telescope handles files, text, buffers, diagnostics, and LSP
  symbols; UI-select and optional native FZF extensions are loaded.
- **LSP:** native `vim.lsp.config` / `vim.lsp.enable`, nvim-lspconfig defaults,
  Mason/tool-installer, and Fidget progress. Configured servers are Lua
  (`lua_ls`), Python (`pyright`), Rust (`rust_analyzer`), Java (`jdtls`, with
  nvim-java/Spring Boot integration), and LaTeX (`texlab`, chktex on open/save).
  Go's `gopls` entry is currently commented out. Diagnostics appear inline.
- **Completion:** Blink with LSP/path/snippet sources and LuaSnip; signature
  help enabled, Lua fuzzy matcher, documentation shown on request. Premade
  friendly-snippets are disabled.
- **Formatting:** Conform autoformats Lua (StyLua) and Python (isort then
  Black) on save. Manual formatting also supports LaTeX (`latexindent`) and
  JS/TS/JSX/TSX, JSON, CSS/SCSS, HTML (`prettierd`, falling back to `prettier`).
  LSP formatting is the fallback. Mason also requests markdownlint and
  prettierd; latexindent/chktex must be supplied separately.
- **Treesitter:** installs a base parser set and automatically installs
  additional supported languages on filetype detection; enables highlighting
  and available indentation queries. Treesitter folding is commented out.
- **Inactive remnants:** `notes.lua`, `md_preview.lua`, and `jdtls.lua` return
  Lazy-style specs that the current custom loader ignores. Their Obsidian
  vault settings/shortcuts, Markdown preview, and nvim-jdtls spec are inactive;
  Java support instead comes from `init.lua`. nvim-lint is loaded but its
  filetype-to-linter table is empty. StyLua is also mistakenly listed in the
  LSP server table; it is a formatter, not a language server.

## Everyday shortcuts

Normal mode unless noted; `<leader>` means Space. LSP shortcuts require an
attached server.

| Keys | Action |
| --- | --- |
| `<leader>sf`, `<leader>sg` | Find files / search project text |
| `<leader><leader>`, `<leader>/` | Find buffers / search current buffer |
| `<leader>sh`, `<leader>sk`, `<leader>sn` | Search help / keymaps / config files |
| `grd`, `grr`, `gri`, `grt` | Definition / references / implementation / type definition |
| `grn`, `gra`, `grD` | Rename / code action / declaration |
| `gO`, `gW` | Document / workspace symbols |
| `<leader>sd`, `<leader>q` | Search diagnostics / diagnostic location list |
| `<leader>f` | Format buffer or visual selection |
| `[c`, `]c`, `<leader>hp` | Previous/next Git hunk / preview hunk |
| `<leader>hs`, `<leader>hr`, `<leader>hb` | Stage hunk / reset hunk / blame line |
| `Ctrl-h/j/k/l` | Move between splits |
| `Ctrl-y`, `Ctrl-Space` (insert) | Accept completion / open completion or docs |
| `Esc`, `Esc Esc` (terminal) | Clear search highlights / leave terminal mode |

## Recommended Go definition support (not yet enabled)

Use [gopls, the Go team's language server](https://go.dev/gopls/), which
supports [definition navigation](https://go.dev/gopls/features/navigation).
In `init.lua`, inside `local servers`, uncomment the existing entry:

```lua
gopls = {},
```

The existing server loop handles configuration/enabling, and Mason's tool
installer includes it automatically. No additional plugin or custom settings
are needed for basic navigation.

Ensure `go` is available on Neovim's PATH, restart Neovim, and wait for Mason
to install gopls (or run `:MasonInstall gopls`). Reopen a `.go` file in a
project with `go.mod` or `go.work`. Check attachment with
`:checkhealth vim.lsp`, put the cursor on a function call, and press `grd` to
jump to its definition; `Ctrl-t` returns. `gd` has no custom LSP mapping in
this setup.
