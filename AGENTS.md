# Agent Guidance

This project is a configuration for [Doom Emacs](https://github.com/doomemacs/core).

The user of this configuration uses emacs to edit primarily [elixir](https://elixir-lang.org/) projects, usually with [phoenix](https://www.phoenixframework.org/) and [liveview](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html). The user needs syntax highligting and LSP to work well when editing a project with phoenix and liveview.

The user primarily uses MacOS.

The user prefers stability, dependability, and maintainability over flashy features.

While assisting the user, think hard about the problem first before exploring solutions. Search for documentation when necessary to enhance your understanding. When faced with complex problems, make a plan before executing.

## Key files

- [init.el]: activation of doom modules
- [config.el]: general configuration
- [packages.el]: definition of extra packages not included in doom
- [README.md]: setup steps for a new machine; keep it in sync with setup changes

## Environment

- Emacs: Emacs+ 31.1, installed as the `emacs-plus-app` Homebrew cask
  (`d12frosted/emacs-plus` tap), with native compilation.
- Doom core lives in `~/.config/emacs` (repo: `doomemacs/core`).
- Doom's modules are a git submodule at `~/.config/emacs/sources/doom+`
  (repo: `doomemacs/modules`). Read module source there, e.g.
  `sources/doom+/modules/lang/elixir/`.
- Package sources are in `~/.config/emacs/.local/straight/repos/`.
- Run `doom sync` after changing `init.el` or `packages.el`, then restart
  Emacs. Changes to `config.el` only need a restart (or re-evaluation).
- `doom doctor` reports missing dependencies.
- An Emacs server is usually running, so `emacsclient --eval '...'` can
  inspect live state (variables, keybindings, active modes). Prefer read-only
  queries; ask before changing the user's running session.

## Notable choices

- Elixir LSP: eglot with `expert` (`/opt/homebrew/bin/expert`).
- Project sidebar: dirvish (`(dired +dirvish)`, `SPC o p`), not treemacs.
- Markdown soft-wraps at 80 columns via the `word-wrap` module.
- The macOS `defaults` settings in the README exist because of past typing
  lag/freezes; keep them.
