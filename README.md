# dotfiles

Managed with [chezmoi](https://www.chezmoi.io/). One branch serves every machine;
per-machine differences are templates under `home/` (chosen by `.chezmoiroot`).

| Machine | How it's detected | What differs |
|---|---|---|
| Ubuntu/Debian servers | `osRelease.id` / `idLike` | apt packages, Neovim tarball, `chsh` to zsh |
| WSL | same as above, plus kernel `osrelease` contains `microsoft` | also: `ssh`/`ssh-add` aliased to Windows' `ssh.exe`, so keys come from the Windows agent |
| Steam Deck | `osRelease.id == "steamos"` → `isDeck` | no system packages (read-only root fs); bash `exec`s zsh; keeps the Deck awake while SSH'd in |
| Windows | `.chezmoi.os == "windows"` | only `.vimrc`, nvim config (`%LOCALAPPDATA%\nvim`), Windows Terminal settings and PowerShell profiles (`vim`/`v` → nvim, `cz` → chezmoi); winget installs Git, Neovim, Windows Terminal |

To override detection on one machine, edit `isDeck` in `~/.config/chezmoi/chezmoi.toml`.

The same on every Linux host:
- oh-my-zsh, zsh-autosuggestions, zsh-syntax-highlighting and powerlevel10k are chezmoi
  externals: cloned on first apply and refreshed weekly. They're cloned with
  `core.autocrlf=false`, because a global `autocrlf=true` (as on WSL) would give them CRLF
  line endings that zsh can't parse.
- The prompt always shows `user@host`.
- Optional tools load only if present: brew, uv (`~/.local/bin/env`), cargo, `~/.zfunc`
  completions, bun.

## New machine

Linux (Ubuntu/Debian, WSL, Steam Deck):

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply ROODAY
exec zsh
```

Windows (PowerShell):

```powershell
winget install twpayne.chezmoi
chezmoi init --apply ROODAY
```

On Ubuntu/Debian the first apply installs packages (sudo prompts) and switches the login
shell to zsh. No SSH key is needed, because the repo is public and clones over HTTPS. To
push from a machine, use `init --ssh` instead, or see below.

## Staying up to date

New zsh shells check GitHub in the background about once a day, and print
`dotfiles: N new commit(s), run cz update` when the host is behind. `cz update` pulls and
applies. Nothing applies automatically.

## Day to day

| Task | Command |
|---|---|
| Edit a managed file | `cz edit --apply ~/.zshrc` |
| Changed a plain (non-template) file in place | `cz re-add` |
| See what would change | `cz diff` |
| Pull + apply | `cz update` |
| Commit/push changes | `cz cd`, then use git as normal (`exit` to come back) |
| Start tracking a new file | `cz add ~/.something` |

`cz` is an alias for `chezmoi` in zsh, bash and PowerShell.

Templates (`.tmpl`): `.zshrc`, `.bashrc`, and Windows' nvim config and Windows PowerShell
profile (copies of the Linux nvim files and the PowerShell 7 profile). `cz re-add` skips
templates, so use `cz edit` for those.

To push from a machine that cloned over HTTPS:
`cz git -- remote set-url origin git@github.com:ROODAY/dotfiles.git`

## Adding a new kind of host

Add a detected flag to `home/.chezmoi.toml.tmpl` (machines pick it up on `cz init`), or
test `.chezmoi.*` directly in a template. Then wrap the differing lines in
`{{ if .flag }} … {{ end }}`. Use `home/.chezmoiignore` for files that shouldn't exist on
some hosts at all.
