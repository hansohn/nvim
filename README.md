<div align="center">
  <h1>nvim</h1>
  <p>Neovim configuration built on LazyVim for infrastructure and platform engineering</p>
  <p>
    <!-- CI -->
    <a href="https://github.com/hansohn/nvim/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/hansohn/nvim/ci.yml?branch=main&label=CI&style=for-the-badge"></a>
    <!-- Tag -->
    <a href="https://github.com/hansohn/nvim/tags"><img alt="Tag" src="https://img.shields.io/github/v/tag/hansohn/nvim?sort=semver&style=for-the-badge"></a>
    <!-- License -->
    <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/hansohn/nvim?style=for-the-badge"></a>
  </p>
  <p>
    <a href="#quick-start">Quick Start</a> •
    <a href="#usage">Usage</a> •
    <a href="#development">Development</a> •
    <a href="#contributing">Contributing</a>
  </p>
</div>

## Overview

A [LazyVim](https://github.com/LazyVim/LazyVim) configuration tuned for infrastructure work — Ansible, Terraform, Docker, Helm and Kubernetes manifests — alongside Go, Python and Lua. Plugin versions are pinned in `lazy-lock.json` so a fresh clone reproduces a known-good setup.

## Highlights

- **Infrastructure first** // Ansible, Terraform, Docker, Helm, YAML and Rego support out of the box
- **Reproducible** // Plugins pinned in `lazy-lock.json`, so a fresh clone matches a known-good setup
- **AI assistance** // Copilot, Copilot Chat and Claude Code via LazyVim extras
- **Self-documenting Makefile** // `make help` lists plugin, mason, lint and validation targets
- **CI** // stylua, selene, yamllint, actionlint, zizmor and a headless "does the config load" check

## Prerequisites

[Neovim](https://neovim.io) 0.11.2 or later — LazyVim's health check errors below that — plus `git`, `ripgrep`, `fd`, `fzf`, `curl` and `lazygit`, a C compiler for treesitter, and a [Nerd Font](https://www.nerdfonts.com) for icons. `make lint` also needs `selene`, `stylua`, `yamllint`, [`actionlint`](https://github.com/rhysd/actionlint) and [`zizmor`](https://docs.zizmor.sh/). On macOS all of these come from [hansohn/mac-setup](https://github.com/hansohn/mac-setup), which installs Neovim, the Lua toolchain and Hack Nerd Font. It does not install `actionlint` or `zizmor`; run `brew install actionlint zizmor`.

## Quick Start

```bash
# back up any existing configuration
mv ~/.config/nvim{,.bak}

# clone the repo
git clone https://github.com/hansohn/nvim.git ~/.config/nvim

# start neovim; lazy.nvim bootstraps itself and installs plugins
nvim
```

## Usage

### Language support

| Area | Provided by |
|---|---|
| Infrastructure | `ansible`, `terraform`, `docker`, `helm`, `yaml`, `rego` |
| Languages | `go`, `python`, `rust`, `java`, `kotlin`, `json`, `toml`, `markdown` |
| Templating | Jinja, with `.j2` mapped onto the `jinja` filetype for Ansible templates |
| Debug and test | `dap.core`, with adapters for Go, Python and Rust; `test.core` for neotest |
| Navigation | `git`, `harpoon2` for jumping between files, `octo` for reviewing pull requests |
| Tooling | `mason`, which installs the language servers, debug adapters and linters |

Enabled through LazyVim extras, recorded in `lazyvim.json`.

### AI

Copilot, Copilot Chat and Claude Code, via the `lazyvim.plugins.extras.ai.*` extras.

### Customization

Local overrides live in [`lua/plugins/`](lua/plugins), one file per area — `colorscheme`, `editor`, `linting`, `lsp`, `treesitter`, `ui`, `util`. The files under [`lua/config/`](lua/config) are LazyVim's own entry points and are deliberately near-empty; `options.lua` carries the Python provider path and the `.j2` filetype mapping.

| Path | Purpose |
| ---- | ------- |
| `lua/` | Neovim configuration and plugin overrides |
| `lazy-lock.json`, `lazyvim.json` | Pinned plugin commits and enabled LazyVim extras |
| `.github/` | Code owners, release-note categories |
| `.github/workflows/` | `ci` lints and load-checks the config; `pr-title` checks Conventional Commit PR titles |
| `Makefile`, `Makefile.helpers` | Project targets and the `help` target |
| `selene.toml`, `vim.toml`, `stylua.toml` | Lua lint and format settings |
| `renovate.json` | Dependency update config |
| `.editorconfig`, `.gitattributes`, `.yamllint` | Editor, Git and YAML lint settings |

## Development

The `Makefile` wraps the checks CI runs, plus the headless commands that are
easy to get wrong:

```bash
make help          # list targets
make validate      # everything CI runs: selene, stylua, yamllint, actionlint, zizmor and a clean load
make lint/format   # reformat lua in place
make lazy/sync     # update plugins and refresh the lockfile
make lazy/lock     # re-pin every plugin to its current commit
make mason/install # install the tools listed in ensure_installed
make clean         # delete plugin and tool state, for a fresh-clone test
```

Running `make` on its own prints the full target list.

Two things the targets get right that a hand-typed command usually doesn't.
`lazy/sync` and `mason/install` wait for mason to go idle before quitting —
a bare `nvim --headless ... +qa` aborts downloads mid-flight, which is how a
package like `delve` ends up half-installed. And `validate` checks stderr
rather than the exit status, because Neovim exits `0` even when the config
throws on startup.

> [!TIP]
> Add a `## Help text` comment above a target to list it in `make help`.

## Security

To report a vulnerability, see the [Security Policy](https://github.com/hansohn/.github/blob/HEAD/SECURITY.md).
Do not open a public issue.

## Contributing

Contributions are welcome. See the [Contributing Guide](https://github.com/hansohn/.github/blob/HEAD/CONTRIBUTING.md)
for the full workflow.

- Report bugs via [Bug Reports](https://github.com/hansohn/nvim/issues/new?template=bug-report.yml)
- Request features via [Feature Requests](https://github.com/hansohn/nvim/issues/new?template=feature-request.yml)
- Ask for help via [Support Requests](https://github.com/hansohn/nvim/issues/new?template=support-request.yml)
- Follow the [Code of Conduct](https://github.com/hansohn/.github/blob/HEAD/CODE_OF_CONDUCT.md)

## License

MIT. See [LICENSE](LICENSE).
