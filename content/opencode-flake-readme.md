# opencode-flake README

Source: https://github.com/Deathraymind/opencode-flake

> ⚠️ **Possibly deprecated — flagged for later review.** The README still references owner `aodhanhayter/opencode-flake`, which is not the current upstream. Current opencode upstream is `anomalyco/opencode` (latest release v2.6.7, 2026-12-22). The fork's `package.nix` only bumps the version string to `github-v1.3.17` while leaving the source hash stale, so it may not build as-is.

OpenCode is a terminal-based AI assistant for developers, developed by SST (Serverless Stack). This flake packages it as a Nix flake that auto-updates every 6 hours.

## Quick start

Run directly from the flake:

```
nix run github:aodhanhayter/opencode-flake
```

Check the version:

```
nix run github:aodhanhayter/opencode-flake -- --version
```

Install to your profile:

```
nix profile install github:aodhanhayter/opencode-flake
```

## Profile installation

```
nix profile install github:aodhanhayter/opencode-flake
```

## NixOS / Home Manager configuration

NixOS — add to `configuration.nix`:

```nix
{
  inputs.opencode-flake.url = "github:aodhanhayter/opencode-flake";

  # In your configuration:
  environment.systemPackages = [ inputs.opencode-flake.packages.${pkgs.system}.default ];

  # Or in home-manager:
  home.packages = [ inputs.opencode-flake.packages.${pkgs.system}.default ];
}
```

## Packaging / development

This flake builds OpenCode from source (fetching from the official `sst/opencode` repo). If you don't need the latest version, the official nixpkgs version is likely more stable.

Development shell with OpenCode available:

```
nix develop github:aodhanhayter/opencode-flake
```

Build locally:

```
nix build
```

Test the package:

```
nix flake check
```
