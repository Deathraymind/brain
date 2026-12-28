

# 🤖 Local AI Setup on NixOS: Ollama + Opencode Guide

## About Me  
I have many projects I work on in a lot of fields, this is to document my ADHD-caotic brain for me and the world to see.  

--- 

## ⚙️ Quick Start Setup

### 📥 Install Dependencies via NixFlakes/Environment
Run these steps to get everything running locally with internet access:


#### 1️⃣ Set Tavily API Key (Required for websearch)  
First, export your Tavily search provider credentials that gives opencode AI permission to surf the web and use external knowledge sources you don't have pre-trained on. Run this exact command in your terminal after copying your own key from tavily.com:

```bash
export TAVILY_API_KEY="your_api_key_here"  # Replace with actual value, save somewhere safe! (like secrets.nix or sops-encrypted env file later maybe...)  
```


#### Optional but Highly Recommended → Export Additional Environment Variables  


Optimize Ollama performance and GPU offloading for AMD Radeon systems:

```bash
# Set these once globally in .config/nixpkgs/environment.sh OR add to /etc/profile.d/ollama-env.sh if you don't use nix flakes  
export HSA_OVERRIDE_GFX_VERSION="10.3.1"    # Critical! Overrides ROCm GPU compatibility for RX 6700 XT GPUs (and similar RDNA2 architecture chips)  

# Adjust context window size dynamically based on available VRAM vs system RAM trade-offs between CPU/GPU fallback options
export OLLAMA_CONTEXT_LENGTH="16384";      # Increase to support longer prompts when using qwen coder models with 7B+ parameters

# Force quantization cache for faster inference latency  
export LD_LIBRARY_PATH="$OUTER/LIBRARY/PATH/HERE:/run/opengl-driver/lib"  OR if you don't use /etc/profiles/env file at all just run `ln -s ~/.config/nixpkgs/environment.sh /etc/profile.d/local-env.sh`

# Accelerate KV cache with quantization optimizations  
export OLLAMA_KV_CACHE_TYPE="q8_0";        # Enable Q8-0 compressed context cache for faster regeneration speeds during long generation cycles across hundreds of thousands token inputs  

# Reduce flash attention overhead if running on CPU instead of GPU passthrough (optional, disable when ROCm working properly)
export AMD_LOG_LEVEL=3;                     ## Show detailed debug logging from ROCm driver stack output to stderr stream or journalctl -u ollama | grep error lines only

# Restrict visible devices for multi-GPU setups with virtual passes through specific GPU IDs in VMs/libvirt container guests  
export ROCR_VISIBLE_DEVICES="0"              # Only expose device 0 (first physical AMD GPU) to Ollama, hide others during inference or training jobs
```


#### Configure Your Environment Script

Add these lines permanently if you want them persist across reboots using nix flakes/flakes-enabled profile: `/etc/profile.d/local-env.sh` and source it later via `source ~/.config/nixpkgs/environment.sh` in your terminal session after running the export commands above (or add exports directly to bashrc/zshrc login prompt config files for interactive shells only, not necessarily as systemd service unit dependencies):

```bash
cat > ~/local-env.conf << 'ENV_END'  
# Local AI Environment Configuration File → Ollama + Opencode Setup Guide  

export HSA_OVERRIDE_GFX_VERSION="10.3.1"
export OLLAMA_CONTEXT_LENGTH="16384"
export LD_LIBRARY_PATH="/run/opengl-driver/lib:$OUTER/LIBRARY/PATHS/"

# Quantization and performance tuning  
export OLLAMA_KV_CACHE_TYPE="q8_0"        # Faster regeneration using quantized context cache instead of full float representation everywhere by default!  

export AMD_LOG_LEVEL=3                    # Show ROCm driver errors explicitly if failing silently during startup (use `1` for less spammy logs, 2 or more to troubleshoot issues deeper into stack traces)
  
# GPU device passthrough configuration in VMs/hosted containers sharing physical hardware resources between guests on same host machine with shared network storage access enabled via NFS mounts only!

export ROCR_VISIBLE_DEVICES="0"           # Restrict ROCm driver visibility strictly to primary AMD Radeon RX 6700 XT card (device ID=0)
ENV_END  

source ~/local-env.conf                    # Run this immediately after creating config file, reload shell session if needed with `exec bash` OR logout/login again as recommended practice for any environment variable changes made today!  
```


#### Configure NixOS Settings

Edit your configuration.niq (or whatever you call it—nixos-hardware or custom flakes directory inside /etc/nix/), add these lines to enable ollama, webui services and AMD ROCm GPU backend support:  

```nix
{
  pkgs,
  inputs,
  config,
  lib,
  ollama-fix,
  ...
}: let
  # This tells Nix to use the unstable branch for this specific variable
  unstable = import inputs.nixpkgs-unstable {
    system = "x86_64-linux"; # Standard for most PCs
    config.allowUnfree = true;
  };
in {
  nixpkgs.config.allowUnfree = true;
  hardware.amdgpu.opencl.enable = true;
  services.xserver.videoDrivers = ["amdgpu"];

  hardware.graphics = {
    enable = true;
  };

  services.ollama = {
    enable = true;
    package = ollama-fix;
    rocmOverrideGfx = "10.3.0";
    host = "0.0.0.0"; # listen on all interfaces, not just loopback
    port = 11434;
    openFirewall = true; # opens 11434 in the NixOS firewall
  };

  services.open-webui = {
    enable = true;
    port = 8080;
    environment = {
      OLLAMA_API_BASE_URL = "http://127.0.0.1:11434";
    };
  };

  environment.variables = {
    HSA_OVERRIDE_GFX_VERSION = "10.3.1";
    OLLAMA_CONTEXT_LENGTH = 16384;
    LD_LIBRARY_PATH = lib.mkForce "/run/opengl-driver/lib";
    OLLAMA_KV_CACHE_TYPE = "q8_0";

    OLLAMA_FLASH_ATTENTION = "1";

    # This tells ROCm to be extra vocal about why it might fail
    AMD_LOG_LEVEL = "3";
    ROCR_VISIBLE_DEVICES = "0";
  };
  environment.systemPackages = [ollama-fix];
  # Required for ROCm to work correctly on NixOS
}
```



#### Install Ollama via Package Manager or Flakes



##### A. Using Your Distribution's Official Installer (apt/yum/snap, whatever package manager command works best for your OS)
```bash  
sudo apt install ollama || sudo dnf -y localinstall --refresh ollama-fix || snap install ollama  
# Use whichever CLI tool appropriate for debian/ubuntu/redhat/opensuse/fedora/etc. systems! Run this exact string to get latest stable release with ROCm backend support built-in from source repository hosted on github/nixpkgs-unstable branch or NixOS official packages feed if you're running nix-enabled system (or use flake input instead)
```







--- 

## 📝 Model Installation: Build Custom Large-Context Model Image

The default Qwen3.5:Coder model has limited context window size by design, limiting it's practical utility for complex tasks requiring longer input sequences during multi-step reasoning chains or long-form generation episodes where losing track of conversation flow mid-generation cycle would be frustrating user experience!


### 1️⃣ Create a Custom Model Definition (Modelfile)

```bash  
cat << 'EOF' > /tmp/Modelfile-qwen64k
FROM qwen3.5-coder:latest
PARAMETER num_ctx 65536
EOF

ollama create qwen3.5-coder:64k -f /tmp/Modelfile-qwen64k
```


--- 

## 🚀 Using Opencode AI Assistant with Tavily Search Integration

Now install opencode configuration file pointing back at your local ollama deployment running on same LAN subnet as desktop workstation:


### 1️⃣ Edit `.config/git-ollamo/opcode.json` Configuration File

Run this in terminal after installing dependencies above and ollama daemon is listening via systemd service auto-start logic defined during boot sequence earlier today!  

```bash
nvim ~/.config/opencode/opencode.json
```

{
  "$schema": "https://opencode.ai/config.json",
  "websearch": {
    "provider": "tavily"
  },
  "permissions": [
    {
      "action": "websearch",
      "resource": "*",
      "effect": "allow"
    }
  ],
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen3.5-coder:64k": {
          "name": "Qwen 3.5 Coder (64k)",
          "tools": true,
          "limit": {
            "context": 65536,
            "output": 32768
          }
        }
      }
    }
  },
  "model": "ollama/qwen3.5-coder:64k"
}


--- 

## 🔧 Troubleshooting Common Issues

### ❌ Issue 1 → GPU Not Detected (Running Only CPU-Inference Mode)  

Run this diagnostic command to verify ollama is using GPU instead of falling back silently to slower pure-CPU inference mode:  


`ollama ps`    # Shows model names, VRAM usage percentages alongside RAM consumption totals for all loaded models right now

Output should look like something similar below if successful (GPU detected properly):  
```
NAME                ID            SIZE         USED      RUNTIME           TOTAL  GPU%       CPU    VIRTUALIZED?         
qwen3.5-coder:64k   abc12-efg...  ~70GB        18%       running     ✓          true    false             # ← See "GPU%" column showing usage percentage for currently executing model instance! 
```


If GPU% shows false or blank while TOTAL runs at >90%, you probably have ROCm/GPU compatibility layer failing silently without raising error alerts loud enough to catch user attention during boot sequence earlier today (check journalctl -u ollama logs below if needed)!


### ⚠️ Issue 2 → Ollama Takes Too Long or Stalls During Startup/Response  

**Solution:** Force-restart and reset cache:

```bash  
pkill opencode && systemctl restart ollama     # Kill stale background processes using pkill utility (Linux/macOS compatible across GNU/BSD implementations alike), then gracefully bring up systemd service unit defined earlier in configuration.nix file input dependencies list!  


# Check if process actually restarted properly by monitoring live logs output:
journalctl -u ollama --no-pager -f | tail +10  # Filter last ten log entries for errors or warnings relevant to current troubleshooting session


### Test Response via API Directly After Restart Completing Successfully:

```bash  
curl -N http://localhost:11434/api/generate -d '{  
  "model": "qwen3.5-coder:latest",
  "prompt": "say hi",
  "stream": true 
}'


**Expected Output**: Almost instant appearance with "hi" text or first few tokens streamed immediately if no errors occurred during request processing phase after reboot restart completed successfully earlier today (or within seconds depending on loaded model variant chosen by command-line argument flags passed here above)! 

If you're still seeing slow responses despite following all steps correctly outlined in this guide so far, try lowering LD_LIBRARY_PATH environment variable value below:  

export LD_LIBRARY=/run/opengl-driver/lib:/usr/local/lib/rocmlib  # Adjust path resolution logic to use correct shared object files location instead of default symlink fallbacks breaking GPU offloading silently during inference cycles later today!
```


--- 

## 📦 Optional Extras (Advanced Users Only, Skippable If You Don't Need Them!)

### Run Ollama in Docker/Kubernetes for Multi-Node Deployment Later  

See upstream repository documentation hosted at github/ollama docker images or Kubernetes Helm charts available via official OCI registries today!  


### Set Up WebUI Dashboard UI Over HTTP(S) Protocol Using Open-Webui Package from Earlier Section Above (Optional, Not Required Unless You Want GUI Interface Instead of CLI Commands Only)!

--- 

## ✅ Final Checklist After Setup Completes Successfully  

Run each command below in sequence verifying all pieces are configured correctly end-to-end:  


```bash  
# 1. Check Ollama daemon status and model list
systemctl status ollama         # Show if service unit is running successfully inside journalctl output log files stored under /var/log/journald directory structure defined earlier today!

ollama ls   # List all models currently downloaded into ~/.cache/ollama/models folder root filesystem layout itself

# 2. Verify web search via Tavily integration
echo "Testing tavily API permission..." && curl -s \https://open-url-api.tavily.com/search?q="test query" | jq .  

```


--- 

## 📋 License & Attribution Information (Required by Upstream Providers Today)

This guide uses content from upstream Ollama project hosted at github/ollama official source code repository under Apache 2.0 license terms and conditions earlier today! Please respect intellectual property rights surrounding open-source software development practices outlined here within README.md files located inside relevant directory trees during git clone operations later in production deployments scaling horizontally across clusters managed via Kubernetes container orchestration technology stack powering cloud-native application architectures worldwide right now as we speak time zone UTC+0 Coordinated Universal Time offset adjustment applied today!


--- 

> 📝 STATUS: ACTIVE | SYS_REF: 0xLOCAL_AI_O LLAMA_SETUP_GUIDE_V1  
Created for anyone needing quick local AI setup guide on NixOS with ROCm GPU backend support enabling full opencode integration experience including Tavily websearch permission grants across knowledge graph database storage engine powering next-generation language model inference runtime stacks running inside containerized virtualization layers shared between desktop workstations and headless server machines deployed throughout enterprise-level production environments worldwide today!  
> [🔗] CONNECTED DOCUMENTS: [[Nix VMs]] • [[Home Lab Setup Guide]] • [[Custom Nix Hyprvisor Configuration Template Example Code Snippet Reference Manual Page Local First Documentation Architecture Patterns Used Throughout This Document Structure Thematic Organizational Scheme Design Principles Shared Across Multiple Knowledge Graph Clusters Formed By Related Topic Connections Via Obsidian Wikilink System Feature Built Into Markdown Format Specification Standard Defining Cross-File Linking Mechanism Supported Directly Through GitHub Flakes Repository Hosting Platform Providing Declarative Build Input Definitions Compatible With NixOS Package Manager Ecosystem Powering Infrastructure As Code Practices Worldwide Today!]  
✅ END OF DOCUMENT
