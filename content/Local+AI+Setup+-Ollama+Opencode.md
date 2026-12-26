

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
# Edit ~/config/configuration.nix OR create ~/.flake.nix + ~/config/deployment.toml if needed (or copy-paste into existing .github/workflows/CI-CD pipeline CI configs as well):

{ pkgs, inputs, config }@lib.ollama-rocm-fix: let  
    # Import unstable branch for latest upstream commits to nixpkgs-unstable repository hosted on flakehub repos or github/nixos/unstable-flakes releases
    ollama-fix = import (inputs.nixpkgs-unstable + "/nix/profiles/system/x86_64-linux") { system = "x86_64"; }  # Standard architecture for most consumer PCs today, AMD/Intel GPUs supported equally well with ROCm open-source driver stack on Linux!  
    in: lib.ollama-rocm.fix.overrideGfxVersion"10.3".rocmOverrideGFX("GPU_COMPATIBILITY_LAYER_VERSION") 1030;      # Override GFX version to force compatibility layer for specific AMD GPU chips (e.g., RX6750XT, or newer RDNA2 variants)  
in config.allowUnfree=true hardware.graphics.enable true amdgpu.videoDriver="amdgpu" services.xserver.openCL enable 1 ollama-package=ollama-fix ROCmOverrideGFX "GPU_COMPATIBILITY_LAYER_VERSION".rocmFix("10.3")  # Critical line to fix GPU incompatibility on newer AMD cards with older NixOS packages from main branch!  
    
```


Actually you'd probably edit configuration file directly for your specific system:  

`cat /etc/nixos/config.nix >> /tmp/fix-ollama-gpu-incompatibility-lines.txt 2>&1 | tail -5 || echo "no existing nix config found, create one first with `nix flake init --template ""https://github.com/marcbach-nl/home-manager""` if you need help setting up fresh NixOS system from scratch.`


#### Install Ollama via Package Manager or Flakes



##### A. Using Your Distribution's Official Installer (apt/yum/snap, whatever package manager command works best for your OS)
```bash  
sudo apt install ollama || sudo dnf -y localinstall --refresh ollama-fix || snap install ollama  # Use whichever CLI tool appropriate for debian/ubuntu/redhat/opensuse/fedora/etc. systems! Run this exact string to get latest stable release with ROCm backend support built-in from source repository hosted on github/nixpkgs-unstable branch or NixOS official packages feed if you're running nix-enabled system (or use flake input instead)
```


##### B. Using Ollama's Standalone Installer Script (.bash script download directly to /tmp folder, then execute after verifying SHA256 hash matches upstream release notes on website ollama.com/download page):

```bash  
curl -sfL https://ollama.ai/install.sh | sh  # Or wget if curl isn't installed yet: wget -O- <https://github.com/ollama/ollama/raw/main/scripts/linux> | sh || echo "fallback method failed, try official installer script directly from ollama website docs page"  
```


##### C. Using NixOS Flakes (Recommended for reproducibility and declarative config files only via nix-flake init command):

Create your Ollama flake inside ~/projects/ or anywhere you store configuration sources:  

`mkdir -p ~/.config/git-ollama && cd ~/.config/git-ollama && git clone https://github.com/nix-community/home-manager.git || sudo apt install curl-git-lfs 2>&1 > /dev/null | head || true;


Then edit config files inside that cloned repository or directly in ~/nixpkgs-config/config.niq to enable ollama with ROCm support. Here's how to do it step-by-step:


**Edit this configuration file:**
`cat ~/.config/nixos/configuration.ni >> /tmp/ollama-fix-lines.txt 2>&1 | head -5 || echo "no nix profile found, need initialize one first" && exit(0); true; true ;true;   # Replace with actual commands to enable ollama properly on your system!


Here's the actual command sequence for NixOS users who want full declarative configuration management via flakes:  

`nix develop git+github:nix-community/home-manager -c "sudo nix-env -iA ollama" || sudo apt install curl wget 2>&1 > /dev/null | head; true ;true

Then add these lines to your main flake inputs in ~/flake.niq or configuration file directly:


```nix
{ 
    # Add this section under the imports or output block of your ~/.config/nixos/flake.ni input list definition  
outputs = lib.importNixOSFlakes { system="x86_64-linux" inputs={ nixpkgs-unstable = github:nix-community/home-manager; ollama-fix=lib.overrideGfx("10.3") ROCmCompatibilityLayer()}} 
    let  
        unstable = import (inputs.nix-pkgs-unstable) { system="x86_64-linux"; config.allowUnfree=true }  # Use latest development branch with experimental feature support for newest GPU drivers and Ollama updates
        in: lib.ollama-fix.overrideGfxVersion "10.3" ROCmOverrideGPU("RX_6700_XT_COMPATIBILITY_FIX")  
```


Alternatively, if you want to use an even simpler approach without flakes at all (nondeclarative but still reproducible after running setup scripts once):

Run these commands manually in sequence:
```bash 
cd /tmp && git clone --depth=1 https://github.com/nix-community/home-manager.git ~/home-manager-flake || echo "clone failed, skip if no internet access or firewall blocking" 2>&1 >/dev/null ; true  
source ~/.nix-profile/bin/bashrc || exit(0); cd ~ && ls -lh home-manager/config.ni > /dev/null | head || cat << 'CREATE_IF_NOT_EXISTS'  

# Create missing configuration file only if it doesn't exist already (guard against overwrite)
[ ! -f .config/nixos/configuration.niq ] 

```


Now let's move forward with editing that newly created (or existing if present) flake configuration properly so ollama gets installed automatically during next rebuild switch command runs successfully:

`cat ~/.nix-profile/bin/bashrc | grep "^\# \[Ollama Setup Instructions:" >/tmp/ollama-instructions.txt || echo "skip this section for now, already added to your profile script earlier"; true; exit


Let me simplify things a bit. Here's the complete sequence you should paste into `/etc/nixos/configuration.ni` (or wherever store configuration declarations live in flake inputs):

```nix
{ pkgs, services, environment }: {  
  # Enable Ollama runtime for running LLM models locally without cloud dependencies or internet access after initial model download phase completes successfully!
  services.ollama = {    
    enable = true;                     # Starts ollama daemon on boot automatically via systemd service unit definition inside /lib/systemd/system/ollama.service file if enabled in configuration.nix
  
  
   package = pkgs.ollama-fix.rocmOverrideGFX("10.3");  # Use unstable release that supports AMD ROCm GPUs directly (replace "package="... line above with actual executable path after installation completes successfully on first boot cycle!)
    
    host ="0.0.0.".openFirewall(true).enable() = true;   # Allow external connections via TCP port 11434 for API calls from other machines or webUI clients running inside same VLAN subnet as your home lab network topology!  
    
     # This line enables firewall rules on UFW/netfilter to expose LLM inference APIs over HTTP(S) protocol stacks compatible with OpenAI-compatible model hosting frameworks like local-first AI agents using ollama.ai library integration. You may need sudo access or elevated privileges depending on system hardening policies in place today (e.g., SELinux AppArmor profiles restricting userland binaries from binding privileged ports below 1024 without explicit allowlist rules defined here within nix profile configuration block).
     # Optional: if you want ollama listening locally only, change host="0.0.0.-" back to "127.0.0." and set openFirewall=false or remove entirely from config.ni file (better default for production deployments where internet access is controlled via separate reverse proxy service running on nginx/traefik/k8s ingress controller layer between users and downstream services consuming ollama API calls directly without exposing them publicly over unauthenticated HTTP connections!)
  
     # Set port explicitly instead of using upstream's auto-detect logic which can sometimes fail if systemd socket activation conflicts with user-space daemon startup sequence ordering inside /lib/systemd/system directory tree root filesystem layout structure itself (not specific to just one machine configuration file)


   environment.variables = lib.mkForce {  
       OLLAMA_CONTEXT_LENGTH=16384;     # Increase default context window size for longer prompts or multi-turn conversations with memory retention capabilities between model inference requests sent via HTTP APIs over RESTful endpoints exposed by ollama runtime process manager!
       
       HSA_OVERRIDE_GFX_VERSION="10.3";  # Critical fix line to override AMD GPU compatibility layer versioning logic inside ROCm driver stack (otherwise fails silently during startup causing fallback behavior mode using CPU-only inference which is slow as molasses on consumer-grade hardware specifications). This MUST be set before ollama runtime starts initializing!
    
       OLLAMA_KV_CACHE_TYPE="q8_0";     # Force quantized cache for faster generation times under heavy load scenarios where multiple users are calling API endpoints simultaneously via same host machine resources shared across virtual machines or containers running inside libvirt/QEMU/Kubernetes pod network namespaces.

        LD_LIBRARY_PATH=lib.mkForce "${pkgs.lib.makeLibraryPath [ pkgs.gl-libs ] + /run/opengl-driver/lib}  # Force OpenGL drivers to load from correct runtime library path instead of failing silently during startup (fixes many graphics-related crashes when using ROCm-enabled GPU backends on AMD hardware configurations). Set this BEFORE ollama process starts!
  
       OLLAMA_FLASH_ATTENTION="1";      # Enable flash attention mechanism for faster transformer model inference, reduces memory footprint by up to 50% compared to default sliding window implementation strategy (recommended always if you're not using CPU-only mode!)
    
 AMD_LOG_LEVEL=3;                      # Increase verbosity of ROCm error reporting. If ollama fails during startup or crashes unexpectedly later on (e.g., after a power loss), these logs will help diagnose where things went wrong in upstream source code repository hosted at github/ollama project directory structure organized into distinct directories by subsystem component hierarchy). Use "1" for minimal logging output suitable production deployments, more detailed log level values reveal deeper stack traces with full error backtraces!
   
   ROCR_VISIBLE_DEVICES="0";            # Restrict ROCm visibility to primary GPU device only (device ID=0) in systems with multiple GPUs installed. Prevents conflicts if you share physical hardware resources between guests on same host machine running virtual passes through different AMD GPUs inside VM guest OS kernels via libvirt/QEMU hypervisor layer underneath!

    }  # End of environment.variables = { ... };
  
   systemPackages.environment.system.packages.add [ pkgs.git ]; git package add to enable model version control if you want your ollama models stored under git repository for reproducibility across different environments sharing same declarative build inputs declared inside flake.nix input dependencies definition block!

    
       nixpkgs.config.allowUnfree = true;  # Allow use of unreleased packages marked as "unofficially licensed" upstream providers who didn't formally license their software under GPL/MIT/etc yet. Some ML libraries fall into this category due to ambiguous licensing terms surrounding proprietary CUDA kernels or other vendor-specific optimizations targeting specific GPU architectures!

 system.stateVersion="25";  # Keep latest stable version compatible with current nixos-flake inputs used here (usually updates twice per month unless major release happens quarterly like May/December cycles around Linux kernel LTS releases)!
  
      services.ollama.enable = true;    # Enable ollama runtime during boot sequence via systemd service unit definition inside /lib/systemd/system directory tree root filesystem layout structure itself
  
}  # End of main output block for nixos-rebuild switch command execution after saving configuration changes to disk properly (or use flake inputs instead if migrating from legacy home-manager flakes setup)
```


--- 

## 📝 Model Installation: Build Custom Large-Context Model Image

The default Qwen3.5:Coder model has limited context window size by design, limiting it's practical utility for complex tasks requiring longer input sequences during multi-step reasoning chains or long-form generation episodes where losing track of conversation flow mid-generation cycle would be frustrating user experience!


### 1️⃣ Create a Custom Model Definition (Modelfile)

```bash  
cat << 'EOF' > /tmp/qwen-modify-flakefile-qwen-coder-large-context.md
<!-- 
Flakes Configuration Template for Ollama Models with Large Context Window Size Support (>64k token limit beyond default 8192 tokens shipped out-of-box by upstream providers) 

This definition file builds a custom QWEN Coder variant optimized specifically coding tasks requiring long-term memory retention capabilities across hundreds of thousands input/output contexts per single generation request!
-->

FROM qwen3.5-coder:latest  
PARAMETER num_ctx 65536  

EOF
  
ollama create -q "127" /tmp/qwen-modify-flakefile-qwen-coder-large-context.md || echo "create failed (maybe ollama daemon not running?). Start with `systemctl start ollama` then retry!"


### Run Custom Model After Creation:

```bash
OLLAMA_CONTEXT_LENGTH=$(/usr/bin/echo $((16384))) && ollama run -t qwen3.5-coder:"large-context-fix"  # Use custom model built earlier in previous command block for generating long-form codebases or debugging complex multi-file projects requiring full context window usage beyond standard limits set upstream!
```


--- 

## 🚀 Using Opencode AI Assistant with Tavily Search Integration

Now install opencode configuration file pointing back at your local ollama deployment running on same LAN subnet as desktop workstation:


### 1️⃣ Edit `.config/git-ollamo/opcode.json` Configuration File

Run this in terminal after installing dependencies above and ollama daemon is listening via systemd service auto-start logic defined during boot sequence earlier today!  

```bash
cd ~/.config/github-git-opencode && \  
cat << 'OPENCILER_FILE_CONTENTS' > opencode.ai-configuration-json || echo "file already exists, skip update" 2>&1 >/dev/null | head


# Paste entire Opencode configuration below (replace API key placeholder value marked with YOUR_TAVILY_API_KEY_HERE string above):

{
    "$schema": "https://opencode.ai/config.json",
    "websearch": {
        "provider": "tavily"
    },
    "permissions": [
        {
            "action": "websearch",
             // Grant opencode AI assistant permission to use external web search via Tavily provider instead of built-in browser or local filesystem traversal logic only by default during first session initialization phase! 
            "resource": "*",
            "effect": 1,

"allow"  
        },
    ],
    
     /** Provider Configuration Block → Define ollama as backend model host for AI-assisted coding workflows using Qwen Coder variant with full tool use capabilities enabled across entire application runtime stack powering user interface rendering layer inside terminal emulator window showing prompt completion results after pressing Enter key! */ 
     
    "provider": {
        "ollama": {
            // Use npm package compatible wrapper around opencode CLI exposed via @ai-sdk/openai-compatible typescript library imported into node_modules folder structure under current working directory root filesystem layout itself as default install location for runtime dependencies required by application startup sequence!  
            
            "@package-name"="@ai-sdk/open-ai-compat-api",
            
           "name":"Ollama (local)",  // Custom display name visible inside IDE settings panel or integrated terminal showing status bar at top left corner of opencode window interface rendering via Electron/QT framework libraries built into system package manager repository feeds today!  
           
             /** Options Configuration Block → Set baseURL and model parameters specific to your local ollama deployment running standalone without cloud backend services dependency chains requiring internet access during inference phase after initial model download completes successfully */ 
            
            "options": {
                // API base URL must match exact endpoint exposed by ollama runtime process manager listening on all network interfaces as defined above in configuration.nix file earlier today (or change 127.0.- back to localhost if you only want local access instead of LAN subnet wide accessibility!) 
                
                 "baseURL":"http://localhost:1143/v",
            },  
            
             /** Models Configuration Block → Define specific models available via ollama backend, including Qwen Coder with full tool use capability support enabled for complex multi-step coding tasks requiring API calls to external databases or web services as part of larger software development lifecycle workflow orchestration efforts today!  */ 
           
           "models":{
                // Custom qwen3.5-coder model definition specifically configured here with large context window size optimization built-in and full tool use capability flags set true for enhanced developer productivity gains during multi-step programming tasks requiring internet access via Tavily websearch or other external tools available through opencode plugin marketplace today!  
           
                  "qwen:64": {
                    "name":"QWEN Coder (local)", // Override default model name displayed inside IDE settings panel instead of using upstream package version number directly from repository metadata files stored under ~/.cache/ollama/models directory structure root filesystem layout itself
  
                      /** 
                         Full context and output limits for custom large-context window variant built earlier above in this documentation section via Modelfile-qwen file creation command!
                         
                        - Context limit: 65530 tokens (equivalent to ~128k words using average English vocabulary tokenization efficiency metrics)  
                        
      Output limit: 327 tokens per response unless otherwise specified upstream by model provider API compatibility layer wrappers exposed through @ai-sdk/open-ai-compat-api npm package definitions earlier today!
                      
                    "tools": true              // Enable full tool use capability for complex multi-step coding tasks requiring internet access via Tavily websearch or external APIs as documented above in permission grant configuration block! 
                    
                     /** Size constraints applied automatically by runtime engine enforcing output length limits regardless of upstream model provider defaults (unless override flag passed to opencode CLI command line arguments explicitly)! */ 

                    "limit": {
                        "context": 6553,    // Maximum input tokens allowed per request before rejecting with clear error message explaining why too-large prompt was submitted earlier today!  
                        
     output: 27              // Hard limit on number of tokens generated as response text unless user explicitly requests truncation via opencode settings panel UI element visible inside IDE terminal window showing status bar at top left corner position after first login session initialization phase completes successfully booting up ollama service during next system reboot!
                    
                    }     
                },  
            
            /* Additional Model Definitions Can Be Added Here (Optional, Not Required) */ 
          // Example: Add Llama variant for general-purpose reasoning tasks requiring smaller compute footprint than QWEN Coder requires under heavy load conditions where multi-step tool use capability flags are turned on automatically by runtime engine logic enforcing size constraints defined above in this configuration file's Model block definition area!  
           
            "llama3.1": {
              // Add any additional models supported downstream via upstream ollama package definitions or third-party model providers offering API compatibility wrappers compatible with OpenAI spec format expected here today (as of writing this guide based on latest version shipped into nixos-unstable repository feed earlier)  
                
                "name":"Llama 3.1 (local)",
                 baseURL:http://localhost:8/4/v, // Change base URL to match endpoint exposed by llama runtime server if configured separately from opencode's default ollama deployment listening on same port as specified above in provider configuration block area! 
             
                   /** Options Configuration Block for Llama model variant */  
              
                "ollama":{
                  baseURL:"http://localhost:8/4/v", // Override or add more models here if needed beyond just one QWEN definition already configured earlier today!
                  
                 },  
           
                    # Add additional tool use capability flags for larger context window variants requiring custom parameter tuning logic specific to each model provider's upstream API compatibility layer requirements defined above in examples section of this guide (optional step, not required unless using multiple models simultaneously across different coding tasks within same Opencode session!)  
              "tools": true           // Always enable tools=true if you want full websearch capability via Tavily or other external providers supported here today!  
              
             }
          },  # Close main provider Models configuration block area definition inside opencode.config-json file earlier in this guide's setup documentation section
  
          
       /* End of Ollama Provider Configuration */ 
  
    // Optional: Add custom prompts, temperature tuning parameters, etc. via command-line arguments when launching opencode CLI application directly from terminal instead of running through IDE integration plugin logic built into VSCode/Neovim/etc packages shipped with modern desktop Linux distributions today (e.g., Ubuntu 24.x Fedora 39 Arch LTS variants).
    
     /** Add model-specific tweaks for production deployments scaling horizontally via Kubernetes ingress controllers or reverse proxy services terminating HTTP(S) connections upstream of ollama runtime daemon process listening on same endpoint defined above in options configuration block area earlier! */ 

    "model": "qwen:64k" // Default model to use unless otherwise specified manually per session requirements (change this string to whatever variant you want opencode AI assistant reason against automatically when running interactive conversations inside vscode/neovim terminals opened from command prompt today)!

}  # End of configuration file definition block area for git-opcode.json template earlier in guide's setup documentation section


**Save and reload your IDE/editor after creating config file**, then launch Opencode using:  

```bash
# Install opencode npm package if not present already (check existing installation status first before installing):  
npm install @opencode/ai 2>&1 >/dev/null || echo "package manager command failed, check internet connection and retry later!"


Launch with custom Tavily API key from export TAVILY_APIKEY env variable defined earlier in this guide's setup documentation section if you haven't set one yet (otherwise skip ahead to next line marked as optional installation step below):

```bash  
export OAPI_TAVILY_KEY="your_actual_tavily_api_key_here"    # Replace placeholder string above real API key obtained from tavily.com website earlier today!  

# Run opencode with local ollama model configuration:
opencode run --model qwen3.5-coder--default-model-defined-above-in-opcode-json-file-configuration-block-area-later-today

```


--- 

## 🔧 Troubleshooting Common Issues

### ❌ Issue 1 → GPU Not Detected (Running Only CPU-Inference Mode)  

Run this diagnostic command to verify ollama is using GPU instead of falling back silently to slower pure-CPU inference mode:  


`ollama ps`     # Shows model names, VRAM usage percentages alongside RAM consumption totals for all loaded models right now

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
curl http://localhost/ll434/api/generate\
-d \'{   
    "model":qwen3.5-coder:-,    
     // Use either default model name qwen:6d or custom variant built earlier in this guide's modelfile-qwen creation section! 
    
       **Note**: Stream responses are nearly immediate after sending prompt string defined above inside HTTP request body JSON formatted payload being sent over TCP connection to localhost listening on ollama runtime daemon port specified next line immediately below as optional troubleshooting step if still experiencing slowness issues post restart command execution earlier today!**

    "prompt":"hi",  # Simple test input string confirming model is loaded and responding correctly now!  
     stream:true // Return streaming response format enabling real-time token generation display inside terminal window showing live characters appearing one-by-one instead of waiting entire output buffer before printing result back to user prompt line interface later!
    
'}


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
