# Umbriel + Noctalia (dwm-style Wayland setup)

Umbriel is a Wayland compositor; Noctalia is its shell (bar, launcher, OSD,
notifications). This repo holds the Umbriel **source** and the working
**configs** (`Configs/`) — a dwm/X11 setup recreated on Wayland with the same
muscle memory (tags, J/K focus, H/L master, Alt monitor moves).

## Dependencies

Runtime (Arch/CachyOS packages):

```
umbriel noctalia            # the WM + shell (from repo packages)
wlroots0.20 libinput libxkbcommon wayland pixman cairo pango glib2
libdrm libdisplay-info lcms2 libei libxcb xcb-util-wm tomlplusplus
mesa libglvnd jemalloc xorg-xwayland xdg-desktop-portal-umbriel
```

Helper tools used by the keybinds/scripts:

```
kitty fzf grim slurp wal (python-pywal) wl-screenrec   # wl-clipboard optional
```

Optional: Doom Emacs (theming is wired into the Noctalia templates).

Build (only if building from source):

```
meson ninja gcc/clang pkg-config wayland-scanner python3 zig
```

## Install

```sh
# 1. Build + install Umbriel (or just install the repo package)
meson setup build && ninja -C build
sudo meson install -C build

# 2. Install Noctalia from your package manager.

# 3. Put the configs in place (symlinks, dotfiles-style)
ln -s "$PWD/Configs/umbriel"  ~/.config/umbriel
ln -s "$PWD/Configs/noctalia" ~/.config/noctalia

# 4. Start a session (log out/in, or from a tty):
start-umbriel        # launches umbriel + noctalia
```

Configs are hot-reloaded — editing `Configs/**` applies live. You can also
swap configs at runtime without touching the file:

```sh
umbriel msg config-replace ~/Linux_Config/umbriel-noctalia/Configs/umbriel/config.toml
umbriel config validate   # check edits
```

## Notes on the setup

- **Tags** behave like dwm: `Mod+1..9` (created on demand), windows stay on
  their tag, empty tags hide in the bar.
- **kitty + Emacs** use the bar palette for background/foreground/accent, and
  pywal for the 16 ANSI terminal colors.
- **Loadouts**: the Noctalia `wallpaper_changed` hook runs
  `loadouts-wayland --apply` so each wallpaper applies its matching loadout
  (banner, fastfetch, keyboard, wal colors).
- **Palette source = pywal (4 backends)**: `noctalia-pywal-palette` builds a
  Noctalia custom palette per pywal backend from the current wallpaper —
  `wal` → "Pywal", `colorthief` → "Pywal Colorthief", `colorz` → "Pywal
  Colorz", `haishoku` → "Pywal Haishoku" (`~/.config/noctalia/palettes/*.json`,
  all `base = "Pywal"` so the picker groups them). The loadouts pipeline re-runs
  it on every wallpaper/theme change; each backend runs in a throwaway cache so
  the real `~/.cache/wal` is untouched. Pick one in **Settings → Appearance →
  Theme → Palette Source: Custom → "Pywal"**. It never switches the source on
  its own, so Wallpaper/Community/Built-In still work. `--enable` / `--disable`
  toggle generation + switch.
- **Emacs theme mode**: on Wayland the `emacs-apply-noctalia` post-hook follows
  the active palette — custom "Pywal" → the original pywal scheme
  (`ewal-doom-one`); anything else → the Noctalia bar theme (with pywal ANSI).
  On X11 it still always uses pywal (`my-kitty`).
- **Screenshots** go to `~/Screenshots`.
- `Configs/umbriel/noctalia.toml` + `opacity.toml` are generated at runtime
  (Noctalia theme / opacity toggle) — safe to ignore in git.

## Keybinds (Mod = Super/Win)

| Key | Action |
|---|---|
| `Mod+Return` / `Mod+P` | terminal (kitty) / launcher |
| `Mod+Q` / `Mod+Shift+Q` | close window / close all other windows in tag |
| `Mod+1..9` · `Mod+Shift+1..9` | switch tag · move window to tag |
| `Mod+Ctrl+1..9` · `Mod+Ctrl+Shift+1..9` | swap tags · move window silently |
| `Mod+0` / `Mod+Tab` | all windows (spread) / last tag |
| `Mod+J`/`K` · `Mod+Shift+J`/`K` | focus cycle · swap (pushstack) |
| `Mod+H`/`L` | master area smaller/larger |
| `Alt+H`/`L`/`J`/`K` | move window / focus monitor |
| `Mod+F` · `Mod+T` · `Mod+Shift+Space` | fullscreen · float · float |
| `Mod+Ctrl+Shift+P` | sticky (follows active tag) |
| `Mod+Shift+R` / `Mod+Shift+T` / `Mod+Alt+T` | screen record / trackpad / kitty opacity |
| `Mod+G` / `Mod+Shift+G` | decrease / increase gaps |
| `Mod+Shift+W` | loadouts (wallpaper) picker |
| `Mod+KP_0` | toggle layout (scrolling ↔ master) |
| `Mod+Shift+S` / `Mod+Ctrl+S` / `Mod+F2` | screenshot full / region / full |
| `Mod+BackSpace` · `Mod+Shift+BackSpace` | lock · quit session |
| `Mod+O` · `Mod+Space` · `Mod+W` | overview · scratchpad · tabs |

Media keys (volume, mic, brightness, media, mail) are routed through Noctalia
so its OSDs show. Full list lives in `Configs/umbriel/config.toml` under
`[keybinds]`.
