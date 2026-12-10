# retro-wall

A live desktop wallpaper: a scene that moves (a synthwave horizon, a rainy neon city, an arctic night,
the digital rain, a winter field, a pirate island, an engine of copper and steam, a road at sunset, a
forest with a river, a farm of blocks, a city of files in glass towers) that shows how the machine is
doing: meters, a tape deck that plays with the disks, the network's traffic as mountains, its status line.

One Rust binary. It draws on the GPU (OpenGL 3.3, or 2.1 on older hardware), presents a frame only when
something in it changed, and stops while the picture is covered or the machine is on battery.

[![test](https://github.com/PacAnimal/retro-wall/actions/workflows/test.yml/badge.svg)](https://github.com/PacAnimal/retro-wall/actions/workflows/test.yml)
![Linux X11](https://img.shields.io/badge/Linux%20X11-XFCE%20%7C%20KDE%20%7C%20GNOME%20%7C%20Cinnamon%20%7C%20MATE%20%7C%20LXDE-e8813a)
![Linux Wayland](https://img.shields.io/badge/Linux%20Wayland-sway%20%7C%20Hyprland%20%7C%20Omarchy%20%7C%20KDE%20%7C%20GNOME-e8813a)
![macOS](https://img.shields.io/badge/macOS-Apple%20silicon-e8813a)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-e8813a)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-e8813a)

[![retro-wall, live](screenshots/live.gif)](screenshots/landscape.png)

<sub>Scaled down. Click for a full-resolution still.</sub>

## Themes

Pick one with `--theme NAME`. Click a picture for a full-resolution still.

<table>
<tr><td>
<a href="screenshots/landscape.png"><img src="screenshots/live.gif" width="800" alt="phosphor"></a><br>
<b>phosphor</b> (default): a synthwave horizon in CRT amber
</td></tr>
<tr><td>
<a href="screenshots/themes/neon_rain.png"><img src="screenshots/themes/neon_rain.gif" width="800" alt="neon_rain"></a><br>
<b>neon_rain</b>: a room over a rainy neon city
</td></tr>
<tr><td>
<a href="screenshots/themes/night_city.png"><img src="screenshots/themes/night_city.gif" width="800" alt="night_city"></a><br>
<b>night_city</b>: a cyberpunk city in the rain
</td></tr>
<tr><td>
<a href="screenshots/themes/matrix.png"><img src="screenshots/themes/matrix.gif" width="800" alt="matrix"></a><br>
<b>matrix</b>: the digital rain
</td></tr>
<tr><td>
<a href="screenshots/themes/aurora.png"><img src="screenshots/themes/aurora.gif" width="800" alt="aurora"></a><br>
<b>aurora</b>: northern lights over open water
</td></tr>
<tr><td>
<a href="screenshots/themes/guybrush.png"><img src="screenshots/themes/guybrush.gif" width="800" alt="guybrush"></a><br>
<b>guybrush</b>: a painted pirate island
</td></tr>
<tr><td>
<a href="screenshots/themes/copperworks.png"><img src="screenshots/themes/copperworks.gif" width="800" alt="copperworks"></a><br>
<b>copperworks</b>: an alchemical engine that runs on the machine's readings
</td></tr>
<tr><td>
<a href="screenshots/themes/winter.png"><img src="screenshots/themes/winter.gif" width="800" alt="winter"></a><br>
<b>winter</b>: a snowfield that follows the clock
<br><img src="screenshots/themes/winter-times.png" width="800" alt="winter at 13:00 and at 23:00">
</td></tr>
<tr><td>
<a href="screenshots/themes/racing.png"><img src="screenshots/themes/racing.gif" width="800" alt="racing"></a><br>
<b>racing</b>: an old DOS racer that follows the clock
<br><img src="screenshots/themes/racing-times.png" width="800" alt="racing at 07:00, 13:00, 18:30 and 23:00">
</td></tr>
<tr><td>
<a href="screenshots/themes/forest.png"><img src="screenshots/themes/forest.gif" width="800" alt="forest"></a><br>
<b>forest</b>: an isometric woodland, laid out anew each start
<br><a href="screenshots/themes/forest-1.jpg"><img src="screenshots/themes/forest-1.jpg" width="196" alt="a forest layout"></a>
<a href="screenshots/themes/forest-2.jpg"><img src="screenshots/themes/forest-2.jpg" width="196" alt="a second forest layout"></a>
<a href="screenshots/themes/forest-3.jpg"><img src="screenshots/themes/forest-3.jpg" width="196" alt="a third forest layout"></a>
<a href="screenshots/themes/forest-4.jpg"><img src="screenshots/themes/forest-4.jpg" width="196" alt="a fourth forest layout"></a>
<br>Four layouts at 4K: click one for the full picture.
</td></tr>
<tr><td>
<a href="screenshots/themes/blocky.png"><img src="screenshots/themes/blocky.gif" width="800" alt="blocky"></a><br>
<b>blocky</b>: a block game's farm seen from the hill above it, traced block by block; it follows the clock,
the torches lighting it at night. Its interface shows the machine: the hearts are the processor's idle time,
the food the free memory, the experience bar the disk's activity and its level how full the disk is
<br><img src="screenshots/themes/blocky-times.png" width="800" alt="blocky at 07:00 with the scene alone, at 13:00 with its interface, at 19:15 with the interface and the hand, and at 23:00 with the hostname alone">
<br>The scene alone, with its interface (the default), with the interface and the hand, and with the hostname.
</td></tr>
<tr><td>
<a href="screenshots/themes/gibson.png"><img src="screenshots/themes/gibson.gif" width="800" alt="gibson: a street between glass towers covered in lists of files, over a glowing circuit board, signals running its wires"></a><br>
<b>gibson</b>: down a street of a big computer's insides, drawn as a city of glass towers covered in its files,
over a circuit board. Files are scanned, fetched and copied from tower to tower, lists scroll and are written
again, graphs update, and signals run the board's wires: the disk's activity sets how many files move, the
processor's how busy the wires are
</td></tr>
</table>

matrix, racing, forest and gibson show only the scene by default, and blocky the scene and its interface. Set
`[monitors]` in `retro.toml` to show the hostname, instruments and graph, as here. Any theme's parts are
settings `retro.toml` can change, so a part is hidden or moved without a theme of your own: blocky's hand
is off by default, and `[element.block-world]` with `hand = true` turns it on; `ui = false` hides the
interface. `pig = true` lets a pig loose on blocky's farm that keeps to no physics, though never through a
wall: it walks straight up walls and over the roofs, jumps from roof to roof, wanders between the houses,
treks up to the lodge in the mountains, swims in the pond, flies by many ways, does flips, headstands and
the zoomies, naps, goes up in a puff of smoke and comes down in another or drops out of the sky, peeks up
into your face, tumbles down the mountains, and eats the crops.

Made a theme of your own? Share it: `retro-wall --new theme NAME` starts one, `EXTENDING.md` shows what
it can do, and a pull request with the theme and a GIF of it (made from `--snapshot --frames`) puts it here
for everyone.

It stays below every window and desktop icon, and clicks go to the desktop:

![a desktop, with work on it](screenshots/terminal.png)

Every size is a fraction of the screen, so each theme fits any resolution, portrait included. A painted
theme is cropped around a point the theme sets:

![every theme in portrait](screenshots/themes/portraits.png)

## Install

Each [release](https://github.com/PacAnimal/retro-wall/releases/latest) has an archive for Linux
(x86_64), macOS (Apple silicon) and Windows (x86_64): the program, the themes and that system's
installer. Unpack it and run the installer as yourself, not as
an administrator. Running it again updates; the uninstaller puts the desktop's own wallpaper back.

**Arch Linux**: `packaging/aur/PKGBUILD` builds the latest release from its tag (it is not in the AUR
yet). Build and install the package, then, as each user, inside the desktop session, set it up:

```sh
git clone https://github.com/PacAnimal/retro-wall && cd retro-wall/packaging/aur && makepkg -si
/usr/lib/retro-wall/linux/install           # starts it now and at every login; the package's updates reach it
/usr/lib/retro-wall/linux/uninstall         # before removing the package: the desktop's wallpaper back
```

**Linux** (Wayland: sway, Hyprland, Omarchy, KDE Plasma, GNOME, and any compositor with layer-shell; X11: XFCE,
KDE Plasma, GNOME, Cinnamon, MATE, LXDE, or a window manager alone; glibc 2.35 or
newer: Debian 12, Ubuntu 22.04 and later):

```sh
tar xzf retro-wall-VERSION-linux-x86_64.tar.gz && cd retro-wall-VERSION-linux-x86_64
linux/install                 # libraries if missing, ~/.local/share/retro, starts at login and now
linux/uninstall               # back as it was
```

On **Wayland** the wall is a surface on each monitor's background layer (wlr-layer-shell): below every
window, on every workspace, with no input of its own, drawn at the monitor's own pixels at any scale. It
lies over the compositor's wallpaper (swaybg, hyprpaper) and leaves it as it is. Under sway and
Hyprland, which start no autostart entries, the installer adds one marked line to the compositor's
config, and the uninstaller takes it out. GNOME has no layer-shell: there the wall runs through
XWayland, as GNOME's own desktop icons do. `RETRO_BACKEND=x11` or `=wayland` chooses for yourself.
Wayland does not tell a program where the panels are: give their room with `--reserve-top` and the
like. On KDE Plasma the installer adds a Plasma wallpaper of retro-wall's and a KWin script, which keep
Plasma's icons and widgets over the wall (Plasma's desktop is started again once, the first time it
is installed from inside a Wayland session; installed from outside one, from the next login).

On **Omarchy** each theme is a background: it is listed in Omarchy's background picker
(`Super + Ctrl + W`) with the theme's own, and plays while it is the background, through retro-wall's
[Omarchy plugin](https://github.com/PacAnimal/omarchy-retro-wall). There the installer starts nothing at
login and offers to add the plugin, through Omarchy's own `omarchy plugin add`; the uninstaller puts the
theme's background back and offers to remove it. The bar, its panels, the menus, the notifications, the
screensaver and the lock screen stay over the wall, which keeps clear of the bar on each monitor and
pauses while the session is locked or a fullscreen window covers every monitor.

On every desktop the icons, panels, widgets and right-click menu stay over the wall. The install tests
check that on each desktop below, in a container (`tests/linux/container`): install, update and
uninstall; each icon, panel and widget seen over the wall as over the user's own wallpaper, after the
install, after an update, and after the desktop's own program starts again under the running wall; the
right-click menu over the wall; a click anywhere going to the desktop; and the wall left where it is
while nothing changes.

| Environment | Session | Tested on | Over the wall, checked | Notes |
|---|---|---|---|---|
| XFCE | X11 | Debian 13, Ubuntu 24.04, Fedora, Arch | icons, panel, menu | |
| KDE Plasma 6 | X11 | Debian 13 | icons, panel, widget, menu | |
| KDE Plasma 6 | Wayland | Debian 13 | icons, panel, widget, menu | a Plasma wallpaper and a KWin script, both removed on uninstall |
| GNOME | X11 | Debian 13 | panel, menu | GNOME draws no desktop icons of its own |
| GNOME | Wayland | Debian 13 | panel, menu | through XWayland (GNOME has no layer-shell) |
| Cinnamon | X11 | Debian 13 | icons, panel, menu | retro-wall added to Nemo's `ignored-desktop-handlers` |
| MATE | X11 | Debian 13 | icons, panel, menu | |
| LXDE | X11 | Debian 13 | icons, panel, menu | |
| A window manager alone (openbox) | X11 | Debian 13 | panel, the window manager's menu | the still picture under the wall |
| sway | Wayland | Debian 13 | bar | over swaybg's wallpaper |
| Hyprland | Wayland | Arch Linux, in a virtual machine | bar | started from the line added to its config at the next login; tested in a throwaway virtual machine, as it renders only through a KMS device |
| Omarchy 4.5 | Wayland (Hyprland) | Omarchy, in a virtual machine | bar, panels, menu, notifications, OSD, background picker, screensaver, lock screen | a background in the picker, through [its plugin](https://github.com/PacAnimal/omarchy-retro-wall); checked by hand in a throwaway virtual machine (the plugin's `test/vm`) |
| Other layer-shell compositors (labwc, niri, COSMIC) | Wayland | not tested | | expected to work as sway does |
| macOS 11 or later | | macOS (CI) | | the program's tests |
| Windows 10 and 11 | | built in CI | | the program's tests run on Linux and macOS |

**macOS** (11 or later):

```sh
tar xzf retro-wall-VERSION-macos-arm64.tar.gz && cd retro-wall-VERSION-macos-arm64
xattr -dr com.apple.quarantine .   # a downloaded program is held back until this, or until allowed
macos/install                 # ~/Library/Application Support/retro-wall, a LaunchAgent, starts now
macos/uninstall
```

**Windows** (10 or 11): download `retro-wall-VERSION-windows-setup.exe` and open it. Pick a theme and
the rest on its tabs, then *Install*: for you only, no administrator needed. Change the settings later
from the Start menu (*retro-wall settings*); remove it in Settings, Installed apps. The program is not
signed yet, so Windows may first show "Windows protected your PC": choose *More info*, then *Run
anyway*.

Or, from `retro-wall-VERSION-windows-x86_64.zip`, in its directory:

```powershell
powershell -ExecutionPolicy Bypass -File windows\install.ps1     # %LOCALAPPDATA%\retro-wall, at logon and now
powershell -ExecutionPolicy Bypass -File windows\uninstall.ps1
```

### From source

With Rust (`rustup`, edition 2024) and cairo's development files:

```sh
# Linux: apt install libcairo2-dev, dnf install cairo-devel, or pacman -S cairo
cargo build --release
linux/install
```

The release build is stripped; `cargo build --profile profiling` keeps symbols and line tables for a
profiler. macOS and Windows builds link cairo statically, so the binary needs nothing installed. The
release recipes, the Linux one in an older system for its glibc, are in `ci/README.md`. Then
`macos/install`, or `windows\install.ps1` with `retro-wall.exe` from
`target\x86_64-pc-windows-gnu\release` put beside `windows\`.

The typeface, DejaVu Sans Mono, is carried in the program: nothing to install.

### macOS installer

`macos/install [OPTION]...` works from a release archive or a checkout (it builds with cargo). The
OPTIONs are retro-wall's own and go in the LaunchAgent; run `macos/install` again to change them. On a
Mac whose desktop picture is set by a configuration profile, retro-wall shows its still picture itself.

### Windows setup program

`retro-wall-setup.exe` carries the wall and its themes. Its window has a tab each for the theme (with a
preview), the screens (one, every one, and where the hostname, instruments, graph and status line show
on several), the instruments, pausing (on battery, with the screen off, during a Remote Desktop or VNC
connection) and the rest. It keeps them in `%APPDATA%\retro`: the options on the `windows` line of
`retro-wall.conf`, the screens and instruments in `retro.toml`, where your own lines are kept. It also
works without a window:

```powershell
retro-wall-setup.exe --install theme=winter battery=on      # install or update; settings for a first install
retro-wall-setup.exe --set hide=swap,deck rdp=3389          # change settings, and restart the wall
retro-wall-setup.exe --get                                  # every setting
retro-wall-setup.exe --uninstall --quiet [--keep-settings]
```

`retro-wall-setup.exe --help` names the keys. `windows\test-setup.ps1` tests it on a Windows machine
that does not have retro-wall: install, change, update, uninstall, and its window, driven as
clicks drive it.

### Windows scripts

`windows\install.ps1 [OPTION]...` takes retro-wall's options, for example `--theme neon_rain`. It
installs into `%LOCALAPPDATA%\retro-wall` and registers the scheduled task `\retro-wall\retro-wall`,
which starts it at logon and brings it back within 5 minutes if it stops. Run it again to update or to
change the options. The log is `%LOCALAPPDATA%\retro-wall\retro-wall.log` (a run from a
console writes to the console). `retro.toml`, plugins and your own themes go in `%APPDATA%\retro`.

## Use

```sh
retro-wall                                   # the live wallpaper (the installer starts it)
retro-wall --theme neon_rain                 # another theme
retro-wall --all-monitors                    # every monitor, followed as they come and go
retro-wall --snapshot out.png                # one frame, fixed readings
retro-wall --snapshot f.png --frames 90      # three seconds of it playing: f-0000.png to f-0089.png
retro-wall --preview out.png 2560x1440       # the still picture
retro-wall --list                            # themes, element kinds, sources, widget types
retro-wall --help                            # every option
```

Options for the autostarted instance go in `~/.config/retro/retro-wall.conf`, one line per display:
`:0.0  --theme winter --battery --pause-screen-off`. In a Wayland session the line of its socket comes
first (`wayland-1  --theme winter`), then the X display's. The theme, the instruments' layout and plugin
sources go in `~/.config/retro/retro.toml`.

On Linux and macOS the live wall pauses on `SIGUSR1` and runs again on `SIGUSR2`
(`pkill -USR1 -f retro-wall`), for a desktop that knows when the wall cannot be seen: the Omarchy
plugin sends them under a fullscreen window and while the session is locked.

Themes: `phosphor` (the default), `neon_rain`, `night_city`, `aurora`, `winter`, `matrix`, `guybrush`,
`copperworks`, `racing`, `forest`, `blocky`, `gibson`.

## Extending

A new measurement is a program that prints a number; a new instrument a program that answers with
drawing operations; a new theme a `theme.toml` and pictures, with GLSL for motion of its own.
`retro-wall --new source|face|theme NAME` writes a working, commented start, and `examples/` has more
to copy: a `retro.toml` with the instruments moved and plugins added, sources (a clock, the GPU's
temperature, news headlines), an instrument, and a theme with a shader. See `EXTENDING.md`. Themes and
plugins are written against a numbered format and protocol that stay the same across releases
(`EXTENDING.md`, "What stays stable").

Contributions are welcome: `CONTRIBUTING.md`.

## Tests

```sh
cargo test --release          # under Xvfb where it is installed: the GL tests are skipped without it
```

In a container with everything the tests need: `ci/README.md`, "Tests".

The multi-monitor tests run the wall on several virtual monitors, plugged in and out as it runs: Xorg's
dummy driver, `xrandr` and `xwd` (Debian: `xserver-xorg-video-dummy x11-xserver-utils x11-apps`).
Without them they are skipped.

`RETRO_BLESS=1 cargo test --release --test gl` writes the reference pictures again;
`RETRO_TEST_FULL=1` runs every limit case, not a sample. The install test runs a desktop in a
container: `docker run --rm -v "$PWD:/src:ro" debian:trixie /src/tests/linux/container xfce` (after
`cargo build --release --example screen`); the table under "Install" names every desktop it runs.
`sway`, `kde-wayland` and `gnome-wayland` run the Wayland desktops, nested on a virtual X server.
Hyprland, which renders only through a KMS device, runs in a throwaway virtual machine instead:
`tests/linux/vm hyprland` (KVM and QEMU; it boots Arch Linux's cloud image). `packaging/aur/test` builds
the Arch Linux package from the working tree in a container, checks it with namcap, installs it and sets
it up for a user. CI (`.github/workflows/`) runs all of it, and builds for
macOS and Windows. A `v*` tag on a commit whose tests passed makes a release, its notes from
`CHANGELOG.md`.

How it is built: `ARCHITECTURE.md`. License: GPL-3.0-only (`LICENSE`), copyright © 2026 Øyvind Hvidsten; the font's own is `fonts/LICENSE`.
