---
title: OpenCode on NixOS
tags:
  - nixos
  - opencode
  - local-ai
aliases:
  - opencode setup
  - local coding agent
---

# OpenCode on NixOS

How this machine installs the [OpenCode](https://opencode.ai) AI coding agent with Nix flakes, the Nix config it uses to run local models, and the files OpenCode reads for agents and project context.

## Installing on this machine

`grep -n -i opencode ~/ErebOS/flake.nix ~/ErebOS/flake.lock` returns nothing, so OpenCode is **not** installed through the ErebOS system flake's inputs. The `opencode` binary lives in the user profile instead: `~/.nix-profile/bin/opencode` (v2.6.7). Install it separately with `nix profile install` and add `~/.nix-profile/bin` to your `PATH` if a new Nix profile changes that location.

If you prefer a flake, `github:Hy4ri/opencode-flake` ships the v2 line (the version installed here). Updates are done with `nix flake update` and a rebuild.

## The Nix config for local models

The model-serving stack lives in `modules/erebos/system/ollama.nix`. It is not a stock nixpkgs module — it is ErebOS-specific, but it relies on standard NixOS options (`services.llama-cpp`, `services.open-webui`) and the standard `hardware.graphics` / `services.xserver` options.

### `services.llama-cpp`

Runs `llama-server` as a systemd service.

- `enable = true` — start the service.
- `package = llamaVulkan` — use the Vulkan-backed build (GPU offload through RADV on AMD) instead of the CPU-only build.
- `host = "0.0.0.0"` — listen on all interfaces.
- `port = 8081` — server port; Open WebUI points here.
- `openFirewall = true` — let the firewall allow that port. There is no API key, so anyone on the LAN can use this server.
- `extraFlags = ["--models-max" "1"]` — keep only one model loaded at a time (least-recently-used is unloaded when a second is requested).

`modelsPreset` sets defaults and per-model overrides. `*` applies to every model:

- `n-gpu-layers = 99` — offload all layers to the GPU.
- `ctx-size = 65536` — 64k context window.
- `parallel = 1` — handles one request at a time.
- `flash-attn = "on"` — flash attention for faster, lower-memory attention.
- `cache-type-k` / `cache-type-v = "q8_0"` — 8-bit quantized KV cache.

Per-model presets (each maps to a `hf-repo` HuggingFace repo + quant, e.g. `unsloth/gemma-4-12B-it-qat-GGUF:UD-Q4_K_XL`):

- `gemma4-12b` — `reasoning = "off"`, `spec-type = "draft-mtp"`, `spec-draft-n-max = 2` (speculative decoding).
- `qwen4-35b` — a mixture-of-experts model; `n-cpu-moe = 36` keeps the first 36 expert layers on CPU, plus the same `draft-mtp` spec decoding.
- `ornith-9b` — the model used for this session: `reasoning-budget = 2048`, `temp = "0.6"`, `top-p = "0.95"`, `top-k = 20`.

### `services.open-webui`

The web UI for chatting with models.

- `enable = true`, `port = 8080`.
- `environment` — deliberately does **not** use Ollama (`ENABLE_OLLAMA_API = "False"`); instead it talks to `llama-cpp` over its OpenAI-compatible endpoint (`OPENAI_API_BASE_URL = "http://127.0.0.1:8081/v1"`), with `OPENAI_API_KEY = "none"`.

### `environment.systemPackages`

- `llamaVulkan` — the Vulkan build itself, so it is on `PATH` and runnable by hand.
- `unstable.vulkan-tools` — Vulkan validation/debug tools.
- `unstable.tealdeer` — a fast client for `tldr` command examples.

### `llamaVulkan` (a build patch, not a runtime option)

Defined in a `let` block as `unstable.llama-cpp-vulkan.overrideAttrs (...)`. It adds `python3` to `nativeBuildInputs` and fetches `shaderc` / `glslang` / `SPIRV-Tools` / `SPIRV-Headers` from source so the Vulkan shaders build deterministically. This is a temporary workaround for a nixpkgs build bug. Remove it once nixpkgs is fixed. Supporting lines in the same module: `hardware.graphics.enable = true` (enables the RADV Vulkan driver) and `services.xserver.videoDrivers = ["amdgpu"]`.

## Files OpenCode uses for agents and project context

OpenCode merges several config sources. Lowest to highest precedence:

1. Global config — `~/.config/opencode/opencode.json` — user-wide providers, models, permissions. CLI/TUI settings go in `~/.config/opencode/cli.json`.
2. Project config — `opencode.json` at the repo root. Safe to commit to Git; OpenCode walks from the current directory up to the nearest Git directory.
3. `.opencode/opencode.json` — project config inside a `.opencode/` directory.
4. `/etc/opencode/opencode.json` — machine-wide; overrides the rest.

### Project config

`opencode.json` starts with:

```json
{ "$schema": "https://opencode.ai/config.json", ... }
```

It declares providers and models. For this setup the real `providers` block from `~/.config/opencode/opencode.json` (API key omitted) is:

```json
"providers": {
  "llamacpp": {
    "package": "aisdk:@ai-sdk/openai-compatible",
    "name": "llama.cpp (local)",
    "settings": {
      "baseURL": "http://127.0.0.1:8081/v1"
    },
    "models": {
      "ornith-9b": {
        "name": "Ornith 1.5 9B",
        "capabilities": {
          "tools": true
        },
        "limit": {
          "context": 65536,
          "output": 8192
        }
      },
      "gemma4-12b": {
        "name": "Gemma 4 12B",
        "capabilities": {
          "tools": true
        },
        "limit": {
          "context": 32768,
          "output": 8192
        }
      },
      "qwen4-35b": {
        "name": "Qwen4 35B",
        "capabilities": {
          "tools": true
        },
        "limit": {
          "context": 32768,
          "output": 8192
        }
      }
    }
  }
}
```

### Agents

Agents are Markdown files that OpenCode loads as instructions/personas:

- Global agents: `~/.config/opencode/agents/*.md`
- Project agents: `.opencode/agents/*.md`

The root `AGENTS.md` in a repo is the top-level project instruction file. Other `.opencode/` subdirectories hold `commands/` (slash commands), `skills/`, `plugins/`, `modes/`, `themes/`, and `tools/`.

### Machine-wide config

`/etc/opencode/opencode.json` applies to every user on the machine.
