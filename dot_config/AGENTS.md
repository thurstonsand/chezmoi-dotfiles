# Omarchy Config Cheatsheet

## Layout Overview
- Omarchy keeps its installed defaults in `~/.local/share/omarchy/`.
- Hyprland config in this repo lives under `hypr/` and layers on top of Omarchy defaults kept in `~/.local/share/omarchy/default/`.
- `hypr/hyprland.conf` only sources defaults plus the local override files; leave it alone and edit the targeted files it pulls in.
- UI integrations sit in `waybar/`, `walker/`, `mako/`, and `swayosd/`. Terminal profiles are in `ghostty/`, `alacritty/`, and `kitty/`.
- Config layering resolves in three passes: Omarchy defaults → theme overrides → files tracked in this repo.

## Do Not Use: Reset Scripts
These commands copy Omarchy defaults into `~/.config` (this folder), deleting local tweaks. Avoid them unless you explicitly need to revert to stock:
- `omarchy-refresh-config <path>` — mirrors a single file from `~/.local/share/omarchy/config/`.
- `omarchy-refresh-hyprland`, `omarchy-refresh-hypridle`, `omarchy-refresh-hyprsunset`, `omarchy-refresh-hyprlock`
- `omarchy-refresh-waybar`, `omarchy-refresh-walker`, `omarchy-refresh-swayosd`, `omarchy-refresh-fastfetch`
- `omarchy-refresh-applications`, `omarchy-refresh-pacman-mirrorlist`, `omarchy-refresh-plymouth`

## Package Management
- `omarchy-pkg-install <pkg>` installs Arch packages via pacman with Omarchy presets.
- `omarchy-pkg-aur-install <pkg>` handles AUR packages with the Omarchy helper.
- `omarchy-pkg-remove <pkg>` removes packages that were added through Omarchy helpers.
- `omarchy-tui-install` launches the guided package installer.

## Keybindings (`hypr/bindings.conf`)
- Edit this file to customize shortcuts.
- Changes are applied automatically, no reload needed.
- Use raw keycodes for shifted number keys (`code:19` for the `0` key) so chords fire regardless of modifier state.
- When replacing existing binds, first look up the current binding to preserve the exact dispatcher and args before unbinding and redefining.
  - Check specific keybind: `hyprctl binds -j | jq -r '.[] | select(.modmask == 64 and .key == "W")'` (SUPER+W example; modmask 64=SUPER, 12=CTRL+ALT, 8=ALT, 4=CTRL).

### Custom Scripts for Special Workspace Apps
- `thurstonsand-launch-webapp-special <workspace> <window-pattern> <url>` - Launch webapps in special workspaces with toggle behavior
- `thurstonsand-launch-app-special <workspace> <window-class> <launch-command> [window-pattern]` - Launch regular apps in special workspaces with toggle behavior

### Browser Integration
- Default browser is `google-chrome-profile-router.desktop` registered via xdg-settings.
- Router script lives at `~/.local/bin/google-chrome-profile-router` and routes Chrome launches to dedicated profiles (Default for regular browsing, WebApp for `--app=` launches).
- Global Chrome flags like `--restore-last-session` and `--disable-session-crashed-bubble` are set in the router script and apply to all Chrome instances.
- Desktop entry at `~/.local/share/applications/google-chrome-profile-router.desktop` makes the router available to Omarchy's `omarchy-launch-browser` and `omarchy-launch-webapp`.

## Input Devices (`hypr/input.conf`)
- Adjust keyboard layouts, repeat rates, touchpad behaviour, and window rules here.
- Reload with `hyprctl reload`.

### Window Rules Note
- `windowrule` behaves like v2 and `windowrulev2` is effectively deprecated. Prefer `windowrule` going forward.
- Window rules cannot be easily queried via `hyprctl getoption` - they are processed at config load time and applied to the window matching system.

## Monitor Profiles (`hypr/monitors.conf`)
- Declare monitor resolution, position, and scale along with display-related env vars (e.g., `GDK_SCALE`).
- Monitor env changes require a full Hyprland restart (use your power menu → Relaunch) rather than a hot reload.

## Look & Feel (`hypr/looknfeel.conf`)
- Override gaps, layouts, decoration rounding, etc. Any values you set here replace the defaults sourced from Omarchy.
- Use `hyprctl reload` to apply changes.

## Environment Variables (`hypr/envs.conf`)
- Add compositor-wide env vars (`env = KEY,value`). Handy for app compatibility tweaks.
- Reload with `hyprctl reload` after edits.

## Autostart Hooks (`hypr/autostart.conf`)
- Place additional `exec-once = ...` entries here for background daemons you want Hyprland to launch on start.
- Requires a Hyprland restart to pick up new commands (they only execute on login).

## Idle & Locking
- `hypr/hypridle.conf` controls idle timers and lock behaviour. After editing, run `omarchy-restart-hypridle` to reload without touching defaults.
- `hypr/hyprlock.conf` sets lock screen visuals. It is sourced on demand; reopen the lock screen to see changes.
- `hypr/hyprsunset.conf` holds nightlight profiles. Use `omarchy-restart-hyprsunset` to apply tweaks.

## UI Components
- **Waybar** (`waybar/config.jsonc`, `waybar/style.css`): Restart with `omarchy-restart-waybar` after changes.
- **Walker** (`walker/config.toml`, `walker/themes/`): Restart with `omarchy-restart-walker` after changes.
- **Mako** (`mako/config`): adjust notification styling; restart with `omarchy-restart-app mako` after changes.
- **SwayOSD** (`swayosd/config.toml`, `swayosd/style.css`): tweak volume/brightness overlays; restart with `omarchy-restart-swayosd` after changes.
- **Fastfetch** (`fastfetch/config.jsonc`): edit for system summary output; rerun `fastfetch` to view updates.

## Terminal: Ghostty (`ghostty/config`)
- Default terminal is Ghostty. The config pulls theme colors from `omarchy/current/theme/ghostty.conf` and sets fonts, padding, and keybinds.
- Ghostty reloads settings for new windows; restart the app (close/reopen) to apply changes globally.
- Add keybinds with `keybind = sequence=action` lines; compose-friendly options live in the main config file.

## Themes
- Theme assets flow through `omarchy/current/theme/`, where Omarchy symlinks whatever theme is active.
- Inspect the active theme with `omarchy-theme-current` and switch via `omarchy-theme-set <name>`.
- Background rotation uses `omarchy-theme-bg-next`.
- Customize theme assets by editing the files in this repo that correspond to the symlink targets under `omarchy/current/theme/`.

## Package Management
```bash
omarchy-pkg-install <pkg>    # Install package via pacman
omarchy-pkg-aur-install <pkg> # Install AUR package
omarchy-pkg-remove <pkg>     # Remove package
omarchy-tui-install          # TUI package installer
omarchy-install-dev-env      # Install development tools
```

## System Integration
- Uses systemd user services for session management
- UWSM (Universal Wayland Session Manager) integration
- Hyprland with XWayland support
- NVIDIA-specific environment variables configured

