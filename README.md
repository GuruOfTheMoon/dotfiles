# dotfiles

My Wayland rice on CachyOS: **niri** (scrollable tiling) + **Noctalia** shell.

## Included

| Path | What |
| --- | --- |
| `.config/niri/` | niri compositor config, split into `cfg/*.kdl` |
| `.config/noctalia/` | Noctalia shell base config |
| `.local/state/noctalia/settings.toml` | Noctalia v5 shell/bar/lockscreen settings (Wallhaven API key removed) |
| `.config/alacritty/` | Alacritty terminal + Noctalia color theme |
| `.config/fish/` | fish shell config and functions |
| `.config/micro/` | micro editor settings |
| `.config/mimeapps.list` | default applications |
| `.config/systemd/user/` | user services (Genshin watchdog/cursor lock, ONLYOFFICE, rclone) |
| `.local/bin/` | helper scripts used by the niri keybinds and services |
| `.bashrc`, `.bash_profile`, `.zshrc`, `.zshenv` | shell startup files |

## Install

Back up the existing files first, then copy or symlink them into `$HOME`:

```sh
git clone https://github.com/GuruOfTheMoon/dotfiles.git
cp -a dotfiles/.config ~/
cp -a dotfiles/.local ~/
cp -a dotfiles/.bashrc dotfiles/.bash_profile \
      dotfiles/.zshrc dotfiles/.zshenv ~/
```

The Wallhaven API key is stripped from the published Noctalia settings. Add
your own before using the wallpaper plugin:

```sh
$EDITOR ~/.local/state/noctalia/settings.toml   # wallhaven_api_key = "..."
```

Enable the user services:

```sh
systemctl --user daemon-reload
systemctl --user enable --now genshin-cursor-lock.service \
                             genshin-watchdog.service \
                             onlyoffice-maximize.service
# Optional Google Drive mount; requires a configured rclone remote and the
# rclone binary at ~/.local/bin/rclone:
# systemctl --user enable --now rclone-gdrive.service
```

The Genshin helpers assume the game lives in `~/Games/genshin-impact` (override
with `GAME_DIR`). Set your own git identity (the repo intentionally ships no
`.gitconfig`):

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Log out and back in (or restart niri) to apply.

## Other tools I use for my desktop experience:

- [arch-app-manager](https://github.com/GuruOfTheMoon/arch-app-manager) — pacman/AUR package manager and web-app creator TUI. Also provides `~/.local/bin/launch-webapp`.
- [niri-display-manager](https://github.com/GuruOfTheMoon/niri-display-manager) — Win+P-style display menu (mirror, extend, resolution, rotation, scale, VRR) for niri.

## Not included

- `~/.config/fish/fish_variables` — machine state and local paths.
- The `app-manager`, `display-manager` and `launch-webapp` scripts — they live in the standalone repos above.
- `~/.local/bin/gh` and `~/.local/bin/rclone` — downloaded binaries.
- Wallpapers (`~/Bilder/Wallpaper`, ~123 MB).
- Browser, Bitwarden, VPN, mail, Discord and other app data.
