# June's Doom Emacs Config

Yes, that.

## Setting up a new machine (macOS)

### 1. Homebrew packages

```sh
# Doom's required/optional dependencies
brew install git ripgrep fd coreutils

# Tools used by this config
brew install shellcheck direnv expert

# Font (Baskerville, the variable-pitch font, ships with macOS)
brew install --cask font-iosevka
```

### 2. Emacs (Emacs+ 31, prebuilt cask with native compilation)

Create the icon config *before* installing, so it's applied on first install:

```sh
mkdir -p ~/.config/emacs-plus
echo "icon: liquid-glass" > ~/.config/emacs-plus/build.yml
```

Then install:

```sh
brew tap d12frosted/emacs-plus
brew trust d12frosted/emacs-plus
brew install --cask emacs-plus-app
```

(To change the icon later: edit `build.yml`, then `brew reinstall --cask emacs-plus-app`.)

### 3. macOS input settings

These reduce input lag/stutter in the macOS build, and make held keys repeat
(e.g. `j`/`k`) instead of opening the accent picker:

```sh
defaults write org.gnu.Emacs NSEventConcurrentProcessingEnabled -bool NO
defaults write org.gnu.Emacs NSApplicationUpdateCycleEnabled -bool NO
defaults write org.gnu.Emacs ApplePressAndHoldEnabled -bool NO
```

### 4. Doom Emacs

Clone this config *before* running `doom install`, so Doom uses it:

```sh
git clone git@github.com:JuneKelly/dot-config-doom.git ~/.config/doom
git clone --depth 1 https://github.com/doomemacs/core ~/.config/emacs
~/.config/emacs/bin/doom install
```

Put `doom` on your `PATH`, either by adding `~/.config/emacs/bin` to it, or:

```sh
ln -s ~/.config/emacs/bin/doom ~/bin/doom
```

The Emacs+ cask can't pass your shell's `PATH` to the GUI app, so generate
Doom's env file (re-run whenever your shell `PATH` changes):

```sh
doom env
```

### 5. Known issue: Magit `s` opens evil-snipe (`2>` prompt)

Until [doomemacs/core#8915](https://github.com/doomemacs/core/issues/8915) is
resolved, Doom's recorded modules version pins a broken evil-snipe. Pull the
latest modules:

```sh
cd ~/.config/emacs && git submodule update --remote && doom sync
```

`doom upgrade` resets the modules to core's recorded version, so re-run the
above after each upgrade until the issue is closed.

### 6. First run

- `doom doctor` checks for missing dependencies.
- The first `M-x ghostel` offers to download a prebuilt native module.
- Tree-sitter offers to install grammars when you first open a file that needs
  one.
