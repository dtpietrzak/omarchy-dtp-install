# omarchy-dtp-install

Installs the `omarchy-dtp-<feature>` repos you pick.

```bash
git clone https://github.com/dtpietrzak/omarchy-dtp-install.git
cd omarchy-dtp-install
./install.sh
```

The script opens a checklist with every feature ticked. `x` toggles a feature, Enter continues, and you confirm before anything installs. To skip the checklist and install everything, for example from another script, run `./install.sh --all`.

Each feature stays in its own repo and installs itself. This script runs the chosen installers in the order listed in `install.sh`. Running it again leaves anything that already matches untouched.

A checkout next to this repo is used when it is there. Otherwise the git URL on that feature's line is cloned into `~/.local/share/omarchy-dtp/<name>` and then installed. Add the next feature as `"omarchy-dtp-<feature>|<git-url>|<description>"`.

## Features

- `omarchy-dtp-app-list`, the list launcher. Plugin id `dtpietrzak.applist`.
- `omarchy-dtp-no-dock`, turns the dock off. It runs after the app list.
- `omarchy-dtp-quick-options`, a bar button with volume and mute, screen brightness and keyboard brightness sliders. Placed before the battery.
- `omarchy-dtp-battery-indicator`, a larger horizontal battery with the charge number inside and the tip on the left. Plugin id `io.github.dtpietrzak.battery-indicator`. It takes the stock battery's place on the bar.
- `omarchy-dtp-bar`, a copy of the Omarchy bar whose glassy background follows the theme's `glass-alpha`. Needs `omarchy-dtp-theme` for the value; falls back to stock.
- `omarchy-dtp-menu`, the Omarchy menu restyled like the workspace control menus and placed in the corner. Plugin id `io.github.dtpietrzak.menu`. It runs before start-menu.
- `omarchy-dtp-favorites`, an icon for each favorite app in the middle of the bar; a click opens the app. Star apps in the app list or the menu to add them; Files, Chromium and the default terminal to start. Plugin id `io.github.dtpietrzak.favorites`. Runs after the menu.
- `omarchy-dtp-tray-auto-hide`, the system tray with its chevron hidden until the pointer is over the right side of the bar. Plugin id `io.github.dtpietrzak.tray-auto-hide`.
- `omarchy-dtp-tray-the-stocks`, moves the agents, Bluetooth, Wi-Fi, sound and display buttons into the tray drawer. Edits `shell.json`; run after tray-auto-hide.
- `omarchy-dtp-glass-popups`, the bar flyouts follow the bar's glassy, opaque or clear look, with blur. Pairs with the theme.
- `omarchy-dtp-password-screen`, the lock screen with a big clock and date, a frosted password field that glows while focused, dots that animate as you type, a Caps Lock warning, and the battery along the bottom. Plugin id `io.github.dtpietrzak.password-screen`. It replaces Omarchy's lock screen; unlocking is still Omarchy's own code.
- `omarchy-dtp-theme`, the shared look as an Omarchy theme (Tokyo Night plus shell overrides). Switches the machine to the `dtp` theme.
- `omarchy-dtp-start-menu`, opens Super+Space and Super+Alt+Space in the corner beside the menu button. It runs after the app list.
- `omarchy-dtp-floating-titlebar-limits`, keeps a floating title bar on the screen.
- `omarchy-dtp-windows`, the focused window border at 50% opacity and glass floating title bars as tall as the OS bar, with smaller text. Runs after the title bar limits.
- `omarchy-dtp-workspace-swipe`, four finger workspace swipe with a fade and a 7.5% commit.
- `omarchy-dtp-better-trackpad`, MacBook trackpad fixes as modules: palm rejection (a palm resting on the trackpad while you type is ignored, and a finger still works) and inertial scrolling (two-finger scrolls keep gliding after you lift, in every app). Each module is a small daemon with a systemd service. It asks for sudo, and builds with `base-devel`, `libevdev` and `libinput`, installing any that are missing (Omarchy ships them). Picking it in the checklist shows its own list of modules; `--all` installs every module. It replaces `omarchy-dtp-palm-rejection` in place and keeps its settings.
- `omarchy-dtp-workspace-control`, four finger swipe up for a panel of workspaces and their windows, with drag and drop, and workspace numbers on the bar in place of the stock ones. Plugin id `io.github.dtpietrzak.workspace-control`.
- `omarchy-dtp-config`, personal settings: cursor size, touchpad, text size, bar, dock pins, and the Chromium video flag. It runs last.

## Screenshots

### omarchy-dtp-app-list

![Searching the list launcher beside the menu button](screenshots/app-list.gif)

### omarchy-dtp-no-dock

![A floating workspace with no dock along the screen edge](screenshots/no-dock.png)

### omarchy-dtp-start-menu

![The Omarchy menu opening in the corner beside the menu button](screenshots/start-menu.gif)

### omarchy-dtp-floating-titlebar-limits

![Dragging a floating window while its title bar stays on the screen](screenshots/floating-titlebar-limits.gif)

### omarchy-dtp-workspace-swipe

![Swiping between workspaces with four fingers, with the fade](screenshots/workspace-swipe.gif)

### omarchy-dtp-workspace-control

![Opening the workspace panel and dragging windows onto workspaces](screenshots/workspace-control.gif)

### omarchy-dtp-config

![The desktop with the personal cursor and text sizes](screenshots/config.png)
