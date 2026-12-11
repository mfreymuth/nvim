# nvim

Personal Neovim configuration for Cloud/DevOps engineering and software development.
Based on [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim), using the built-in
plugin manager `vim.pack`.

## Prerequisites

- [Neovim](https://neovim.io/) >= 0.12
- git, make, unzip, a C compiler (Xcode Command Line Tools on macOS)
- [ripgrep](https://github.com/BurntSushi/ripgrep) (Telescope grep)
- [tree-sitter CLI](https://github.com/tree-sitter/tree-sitter) (compiles treesitter parsers)
- node (Mason installs bash, JSON, YAML and TypeScript servers with npm)
- go (Mason installs gopls, goimports and delve with `go install`)
- Python >= 3.10 (basedpyright), Java >= 25 (jdtls)
- A [Nerd Font](https://www.nerdfonts.com/) (optional, for icons)

On macOS:

```bash
brew install neovim ripgrep tree-sitter-cli node go
```

Plugins, LSP servers, formatters and treesitter parsers are installed automatically
on first launch by `vim.pack` and Mason.

## Languages

One LSP server per language, which also formats on save:

| Language   | Server                          |
| ---------- | ------------------------------- |
| Go         | gopls (+ goimports)             |
| Python     | basedpyright + ruff             |
| Lua        | lua_ls + stylua                 |
| C/C++      | clangd                          |
| Java       | jdtls                           |
| TypeScript | ts_ls                           |
| Terraform  | terraformls + tflint            |
| YAML, JSON | yamlls, jsonls                  |
| Bash       | bashls (shellcheck, shfmt)      |
| Docker     | docker_language_server          |
| Markdown   | marksman                        |

## Structure

```
init.lua                  -- kickstart config with personal settings (options, keymaps, plugins, LSP)
nvim-pack-lock.json       -- plugin versions pinned by vim.pack
lua/custom/plugins/       -- personal plugins, every file is loaded (harpoon)
lua/kickstart/plugins/    -- upstream kickstart optional plugins (debug, lint, ...)
```

## Install

```bash
git clone git@github.com:mfreymuth/nvim.git ~/.config/nvim
nvim
```

Confirm the plugin install prompt, then wait for Mason to install the tools.

## Useful commands

- `:checkhealth`: verify config, LSP, plugins, and external deps
- `:checkhealth lsp`: show attached LSP clients
- `:packupdate`: update plugins (review, then `:w` to apply or `:q` to cancel)
- `:packdel <name>`: remove a plugin from disk (after removing its `vim.pack.add`)
- `:restart`: restart Neovim after a config change
- `:Mason`: manage LSP servers and formatters
