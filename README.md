# dotfiles

Managed with [chezmoi](https://www.chezmoi.io/). One branch serves every machine;
per-machine differences are templates under `home/` (chosen by `.chezmoiroot`).

| Machine | How it's detected | What differs |
|---|---|---|
| Ubuntu/Debian servers, WSL | `osRelease.id` | apt packages, Neovim tarball, `chsh` to zsh |
| Steam Deck | `osRelease.id == "steamos"` → `isDeck` | no system packages; bash `exec`s zsh; keep-awake over SSH; prompt always shows `user@host` |
| Windows | `.chezmoi.os == "windows"` | only `.vimrc`, nvim config (`%LOCALAPPDATA%\nvim`) and Windows Terminal settings; winget installs Git, Neovim, Windows Terminal |

To override detection on one machine, edit `isDeck` in `~/.config/chezmoi/chezmoi.toml`.

## New machine

Linux (Ubuntu/Debian, WSL, Steam Deck):

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply ROODAY
```

Windows (PowerShell):

```powershell
winget install twpayne.chezmoi
chezmoi init --apply ROODAY
```

Then open a new shell. On Linux the first apply installs packages (sudo prompts), clones
oh-my-zsh, zsh-autosuggestions, zsh-syntax-highlighting and powerlevel10k, and switches
the login shell to zsh. The SSH key is no longer part of setup, because the repo is public
and clones over HTTPS. To push from a machine, see below.

## Day to day

| Task | Command |
|---|---|
| Edit a managed file | `chezmoi edit ~/.zshrc` (then `chezmoi apply`), or `chezmoi edit --apply ~/.zshrc` |
| Changed a plain (non-template) file in place | `chezmoi re-add` |
| See what would change | `chezmoi diff` |
| Pull + apply on another machine | `chezmoi update` |
| Commit/push changes | `chezmoi cd`, then use git as normal (or `chezmoi git -- ...`) |
| Start tracking a new file | `chezmoi add ~/.something` |

`alias cz=chezmoi` is defined in both shells.

Templates (`.tmpl`): `.zshrc`, `.bashrc`. `chezmoi re-add` skips them, so use `chezmoi edit` for those.

To push from a machine that cloned over HTTPS:
`chezmoi git -- remote set-url origin git@github.com:ROODAY/dotfiles.git`

## Migrating a machine from the old bare repo (`~/.cfg`)

1. Commit anything unsaved in the old setup: `config status`. Fold any changes into this
   repo first, because the next steps overwrite those files.
2. Install chezmoi and clone the repo **without applying**:
   ```sh
   sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin
   ~/.local/bin/chezmoi init ROODAY            # add --branch chezmoi until it's merged into master
   ```
3. Review the changes: `~/.local/bin/chezmoi diff`. Expect only the intended changes: the
   `config` alias becomes `cz`, the brew/PATH lines, and the Deck blocks on the Deck.
4. Apply: `~/.local/bin/chezmoi apply`
5. Remove the bare repo: `rm -rf ~/.cfg`. Your files stay where they are; from now on
   chezmoi manages them.
6. `exec zsh`

**Don't run `config pull` on an unmigrated machine after the `chezmoi` branch is merged into
master.** The bare repo would apply the renames and delete `~/.zshrc`, `~/.bashrc` and the
rest from `$HOME`.
