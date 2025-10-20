# CLAUDE.md

## Overview

This is an Omarchy-based dotfiles configuration repository. Omarchy is a complete Arch Linux desktop setup based on Hyprland that provides a modern, beautiful, and fully-configured web development environment.

See @AGENTS.md for configuration details.

## Architecture

### Configuration Structure
- **Primary config location**: `~/.config/` (this directory)
- **Omarchy installation**: `~/.local/share/omarchy/`
- **Theme system**: Symlinked through `~/.config/omarchy/current/theme/`
- **Default configs**: `~/.local/share/omarchy/default/`

### Configuration Hierarchy
1. **Omarchy defaults** (in `~/.local/share/omarchy/default/`)
2. **Theme overrides** (in `~/.config/omarchy/current/theme/`)
3. **User customizations** (in individual app config directories)
