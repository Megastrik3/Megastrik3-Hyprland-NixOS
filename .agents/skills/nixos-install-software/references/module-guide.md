# NixOS Configuration & Module Reference

## Host Configurations
The repository contains configurations for two primary machines:
- **`centari`** ([`hosts/centari/`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/hosts/centari/)): Desktop / workstation configuration.
- **`voyager`** ([`hosts/voyager/`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/hosts/voyager/)): Secondary machine / laptop configuration.

Each host entry point imports:
- `hardware.nix`: Hardware scan results, disks, kernel modules, file systems.
- `config.nix`: System services, modules, drivers (e.g. AMD, Intel, or Nvidia).
- `home.nix`: User Home Manager environment importing bundles and programs.
- `users.nix`: User account definition (`hudsonb`), groups, shell, and script helpers.

## Package Overlays and Unfree Packages
- `allowUnfree = true` is configured in [`flake.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/flake.nix) as well as [`modules/nixos/desktop.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/modules/nixos/desktop.nix).
- Custom overlays live in [`overlays/default.nix`](file:///home/hudsonb/Megastrik3-NixOS-Hyprland-ai-working/overlays/default.nix).
- Separate package instance `pkgs-cuda` is maintained in `flake.nix` for CUDA-accelerated packages without rebuilding the entire system with CUDA support enabled.
