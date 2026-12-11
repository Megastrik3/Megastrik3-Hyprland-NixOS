---
name: nixos-install-software
description: >-
  Use this skill when the user asks to install, add, remove, or manage software packages, CLI tools, GUI applications, or system services on this NixOS configuration.
---

# NixOS Software Installation Guide

This runbook guides you through searching, categorizing, configuring, evaluating, and applying software packages in this NixOS repository.

---

## 1. Architecture & Placement Reference

Before editing any file, determine whether the software is a Home Manager user package, a Home Manager program module, a system daemon/service, or a NixOS system package.

### Home Manager Bundles (`modules/home-manager/bundles/`)
Most user-facing applications and command-line utilities belong here:

| Bundle File | Scope & Typical Software | Examples |
| :--- | :--- | :--- |
| [`general.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/bundles/general.nix) | Desktop productivity, mod managers, games, communication, design tools | `vesktop`, `vivaldi`, `gimp`, `prismlauncher`, `bitwarden-desktop`, `r2modman`, `gale`, `zotero` |
| [`cli.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/bundles/cli.nix) | Command-line utilities, shell tools, DevOps/cloud CLI tools | `jq`, `wget`, `tmux`, `rclone`, `mutagen`, `kubectl`, `inxi`, `unzip` |
| [`gui.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/bundles/gui.nix) | Desktop environment utilities, file viewers, system monitors, disk tools | `baobab`, `gnome-system-monitor`, `loupe`, `xarchiver`, `mousepad`, `waytrogen`, `toast` |
| [`media.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/bundles/media.nix) | Media processing, audio/video capture & control | `ffmpeg`, `cava`, `imagemagick`, `pavucontrol`, `playerctl`, `gpu-screen-recorder-gtk` |
| [`wayland.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/bundles/wayland.nix) | Wayland & Hyprland specific tools | `wl-clipboard`, `hyprpicker`, `swappy`, `swaylock` |

### Home Manager Program Modules (`modules/home-manager/programs/`)
Applications that have structured Home Manager configuration options (such as custom config files, plugins, or flags):
- [`common-apps.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/programs/common-apps.nix): Standard application enables (`programs.firefox`, `programs.git`, `programs.neovim`, `programs.vscode`, `programs.mpv`, `programs.waybar`, etc.).
- Dedicated program files (e.g. [`kitty.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/programs/kitty.nix), [`btop.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/programs/btop.nix), [`obs-studio.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/home-manager/programs/obs-studio.nix)).

### System-Wide Services & Packages (`modules/nixos/`)
Software that requires root privileges, setuid binaries, kernel modules, udev rules, or system services:
- [`desktop.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/nixos/desktop.nix): Hyprland options, display manager, system fonts, and base desktop tools (`programs.steam`, `programs.virt-manager`, `environment.systemPackages`).
- [`core.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/nixos/core.nix): Core system services, networking, bootloader, sound, user definitions.

---

## 2. Procedure: Installing a Package

### Step 1: Verify Package Name & Availability
Check if the package exists in Nixpkgs and find its attribute name:
```bash
nix-env -qaP '.*<search_term>.*'
```
or inspect description:
```bash
nix eval --raw nixpkgs#<pname>.meta.description
```
Dry-run the package fetch to ensure binary cache availability:
```bash
nix build nixpkgs#<pname> --dry-run
```

### Step 2: Add Package to Configuration
Using `replace_file_content`, add the package attribute to the appropriate bundle (e.g., `modules/home-manager/bundles/general.nix` or `cli.nix`).

### Step 3: Validate Flake Evaluation
Verify that the flake evaluates cleanly before attempting a system rebuild:
```bash
nix eval .#nixosConfigurations.$(hostname).config.system.nixos.label
```
Or check specifically that the package is present in the home packages list:
```bash
nix eval .#nixosConfigurations.$(hostname).config.home-manager.users.hudsonb.home.packages --apply "pkgs: builtins.any (p: p.pname or \"\" == \"<pkg>\") pkgs"
```

### Step 4: Rebuild the System
Apply the updated configuration to the active host:
```bash
sudo nixos-rebuild switch --flake .#$(hostname)
```

> [!NOTE]
> If `switch-to-configuration switch` exits with code 4 mentioning `Failed to reload reload-systemd-vconsole-setup.service`, the build and activation still succeeded. Proceed to Step 5 to verify the binary in the user profile.

### Step 5: Verify Installation
Confirm the program is installed and accessible in the user path:
```bash
which <command>
```
For desktop/GUI applications, verify the desktop entry exists for the application launcher (Rofi / desktop menu):
```bash
find /etc/profiles/per-user/hudsonb/share/applications -iname '*<pkg>*'
```
