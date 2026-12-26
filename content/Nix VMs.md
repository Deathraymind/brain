

# 📝 NIX-OS Virtual Machine Guide

## About Me  
I have many projects I work on in a lot of fields, this is to document my ADHD-caotic brain for me and the world to see.  

--- 

## ✅ Declarative: Why I Use Nix
I hated **setting up Ansible scripts** and `.sh` automation that would break when Ubuntu updates touched them—forcing you to edit those messy shell files without knowing what they originally did after a year of silence... ew, no! Instead, we fix undeclaraive messes with declarative solutions: `nix`.

While I've used Linux much more than Windows in practice (that's just inefficient thinking), Nix provides perfect reproducibility. Any service or image—whether running via Hypervisors like my [[Custom Nix Hyprvisor]] desktop environment on ErebOS, can be fully reproducible and versioned properly through the same declarative build system that powers my main workstation...

--- 

## 🛠 How to Create VM Images from Flakes
I found you can run any NixOS flake image directly as a machine with this command:

```bash  
nixos-generate -F .#caddy -f raw  # Outputs /nix/store/./../.nixos.img (CADDY example)
nirm -> caddy.qcow2 converted later from there!  
```  

To convert your NixOS flake to QEMU disk format, run:

```bash
qemu-img convert -f "raw" \ 
  /nix/store/./../.nixos.img \ 
  CADDY.QCOW2
``` 

Then copy it using SCP (you can do this for any VM you create anywhere):  
```bash
scp caddy.qcow2 deathraymind@[your-libvirt-host-ip]:/var/lib/libvirt/images/caddy.qcow2
```

---  

## 🏗 NixOS Configuration Files Structure: Three Important Patterns
Every machine has these three file patterns (you don't need to know what each part does—just copy-paste the template and modify as needed):


### 1️⃣ `networking.nix` 
Configures networking rules, IP addresses, DNS servers and how you access your VM. Example:
```nix
{  
  pkgs, lib, ... }: {  
    # Configure specific network interface (ENP1S0) for IPv4 with static address "IP-ADDRESS" on gateway subnet /24 prefix length
    networking.interfaces.enp1s0 = {  
      ipv4.addresses = [  
        {  
          address = "YOUR.IP.ADDRESS.HERE  # Example: '192.168.1.1'; replace with your network config; adjust if using DHCP or different subnet!";  
          prefixLength = 24;   # CIDR for /24, change to match actual gateway's net mask (usually 24 but could be less/more)
        }
      ];  

    time.timeZone = "Asia/Tokyo";   /* Change timezone as needed */

     networking = {  
       firewall.allowedTCPPorts = [8080 2022];   # Allow SSH/HTTP ports via ufw/netfilter ruleset; adjust list for your firewall needs!  
       
       defaultGateway = "YOUR.GATEWAY.INTERFACE.IP";   # Your router/LAN gateway (e.g., '192.168.1.1');
       hostName = YOUR.VM.NAME-HERE      #"caddy" is placeholder example; replace with unique name per VM!

       nameservers = [ "IP.ADDRESS.INSIDE.DNS.SERVER" ];  # DNS resolver IPs—Cloudflare/Google or internal corporate server, e.g., '1.1.1.1', '8.8.8.8'
       
      networkmanager.enable = true;   /* Enable NetworkManager daemon for modern management via nmcli commands */

       useDHCP = false;                # Disable DHCP if you've set static IPs above manually! (set to `true` instead and remove all IP/static settings lines)  
    };  

     systemd.services.systemd-networkd-wait-online.enable = lib.mkForce "false";   /* Force disable wait service for faster boot time */

      services.openssh.settings.passwordAuthentication  # Enable password login—disable if using SSH keys only, which is more secure.
       enable = true;                      // See next section's user/auth config example!  
  }  

}
```


### 2️⃣ `hardwareconfiguration.nix` 
Defines disk layouts and bootloaders for virtual machines (don't modify the QEMU import line). Example:

```nix
{modulesPath, ...}: {  
    imports = [(MODULESPATH + "/profiles/qemu-guest.NIX")];   /* Auto-detects libvirt/QEMU guest format */   

      boot.loader.grub.enable  # Enable GRUB bootloader in VM; disable if using systemd-boot or other minimal loader instead for small-footprint distros!
       = true;                  // Set to false unless you need fallback grub chainload capability during disk corruption recovery scenarios.

        boot.loader.grub.device="/DISK.LABEL.BY-MOUNT-PATH";   /* Use 'LABEL' (e.g., "/dev/disk/by-label/nixos") or UUID for reliable mountpoint access across kernel reboots */  

         fileSystems."/" = {  
          device  # Mount root partition; replace with your actual disk label/UUID from first boot!
          ="/DEV/DISK/BY-LABE/LABEL/NIXOS";   "ext4" filesystem type (default for modern NixOS VMs, use xfs/btrfs if you need journaling performance benefits)  };

        fileSystems."/"/autoResize = true;    /* Auto-expand partitions at boot time! */
         };  
}


### 3️⃣ `common.nix` 
Defines universal rules across all virtual machines (you should copy-paste this whole block for every new VM):  

```nix
{config, pkgs ...}: {

     # ⚙️ Disk Management - Auto-resize partitions at boot time!  
     virtualisation.diskSize = 20480; // Initial: ~20GB (adjust based on storage capacity needs)
      boot.growPartition=true   /* Automatically expands partition to fit libvirt/QEMU host's disk resizes */ 
        # Example scenario: Proxmox LVM-Thick/PV pool grows from initial size—NixOS auto-expands filesystem!

         fileSystems."autoResize = false // Default when not enabling above line; must enable if you want automatic partition growth after boot or migration  

          services.qemuGuest.enable=true   # Enable QEMU Guest Agent for live disk resizing operations during runtime without rebooting VM host/agent process
  
            nix.settings.experimentalFeatures=["NIX-COMMAND" "FLAKES"]; // Always enabled via flakes now—no need to add manually anymore  
          
             nix.settings.trustedUsers = ["root YOUR-USER.NICKNAME.HERE  # Add other users needing full Nix store access before enabling!  

                virtualisation.libvirtd.enable=true   /* Required for running on libvirt/QEMU hypervisors like Proxmox/ESXi/Xen */

            services.qemuGuest.enable="true"; // Enable QEMU guest agent service again here—ensures virt-manager can live-migrate without host downtime  
           
           programs.virt-manager.enable=true   # Add this if you want GUI access from desktop systems (e.g., ErebOS workstation) using `virt-manager —create command-line alternative */

             services.openssh={enable  /* Enable SSH for remote management! Disable password auth unless specifically needed; see networking.nix above.*/
               settings.PasswordAuthentication="true";   // Set to false if you're using ed25519 or RSA key authentication instead (more secure)  
           };     

            users = {
             # 👤 Define user identity and group memberships here! Replace "YOUR-USER-NICKNAME" with your preferred username/alias.  

              isNormalUser=true;  // Set to false if creating root-only admin accounts via SSH key auth only, no regular user login password access  
              
               extraGroups=["wheel",   /* Allow sudo access for these groups (wheel or staff on some distros) */
                 "libvirtd"

                kvm]   # Grant KVM/QEMU hardware passthrough device access to user running VM instances inside host OS context!
             ];    

              openssh.authorizedKeys.keys = [  
                "'SSH-KEY-COMPRESSED' YOUR-GMAIL.ADDRESS@DOMAIN.EXT"; // Replace with actual SSH public key; see your GitHub/GitLab/Dropbox for typical format or paste via scp from terminal window output below example command block:
                 # Example of ed25519 compressed base64-encoded pub-key string copied directly onto clipboard after running `ssh-add -L` on client workstation, then replacing placeholder line with actual public key value!  
              
            "SSH-KEY" deathraymind@gmail.com    // ← YOUR-PUBLIC.SSH.KEY.HERE  # Replace this exact string (including surrounding double quotes) by pasting output of:
             ];

           environment.systemPackages = builtins.map import { pkgs => [  

              git   /* Version control for your NixOS flake configs */
               vim    /* Preferred text editor over nano/vi/htop—install htpop anyway if you prefer curses interface style terminal monitoring tools (heh, typo fix)!*/  
               curl // Download CLI tool used heavily in scripting/pipewire media server deployments on Debian/Arch Nix builds! Use for HTTP requests or downloading ISO images via `curl -LOL URL-HERE.sh > filename`
                 htop   /* Terminal-based process viewer like 'ps aux' but more visual, with zoom/pan capabilities and memory usage metrics */  
               virtiofsd    /* For shared disk passthrough to host filesystems—enables fast file access between guest VM host OS (NixOS) via VirtIO-9p/Fuse protocols */  

                  qemu         // QEMU command-line executor required for converting flake-generated raw images into QCOW2/QCOW format! Required before finalizing conversion step shown in 'How to Create' section above  
               ];
           };

            nixpkgs.config.allowUnfree=true   /* Allow packages flagged as 'unofficially licensed/unfreely redistributable software.' (e.g., ffmpeg, Adobe apps if you need them) */

             system.stateVersion = "24.10"; // Keep this at latest stateVersion from `nixos-rebuild switch` during config validation step! Adjust only when major NixOS updates released—usually once per quarter or so; never change manually unless required by upstream changes to store layout/FS compatibility layer between generations of builds (older=broken, newer=safe)!
          }

}


## 🌟 Best Features: Automatic Partition Growth + Zero-Maintenance VM Creation  
The TWO best lines in `common.nix` are these automation scripts:  

```nix        
boot.growPartition = true  # Auto-expands partition to fill entire disk after boot/migration (no manual ISO install needed anymore!)
      fileSystems."autoResize"=true     // Ensures filesystem grows automatically upon host resize operation!

           ```

This is nuts. Normally, you'd need to:  
1. Boot into recovery/Rescue ISO mode from secondary partition backup media during VM boot failure due to disk corruption or missing kernel modules (old bootloader GRUB fails) → LVM volume group expansion via `lvextend` then filesystem resize (`xfs_growfs /dev/mapper/nixos-"/"` for XFS, or `/run/rescue/bin/f2fsck -f` for F2FS if you're testing next-gen storage drivers!)  

Now? Just:  
1. Increase your hypervisor's virtualized disk size (e.g., in Proxmox GUI → edit VM config → resize `ide0-0/HD/SDDHVD0`)
2) Reboot the host, then reboot guest OS automatically upon boot-up!

NixOS detects changed block device topology and auto-expands both LVM volume group + filesystem to 100% of new available storage space. No more wasting time manually resizing disks or risking data loss during recovery scenarios...  

Then your VM services just define their requirements in `config.nix` (or whatever you name it—it's all modular anyway). Build the image, convert with qemu-img like above—scp to libvirt/QEMU hypervisor host, create new virtual instance using virt-install command-line wrapper provided by Virtual Machine Manager GUI or terminal CLI equivalent. Done!

```bash  
# Example full sequence for CADDY deployment (replace placeholders in final step):
  cd /tmp; rm -f caddy.qcow2 # Clean up old disk image files before fresh build start (optional, but good practice!)
   
   nixos-generate flake=.#CADDY-NAME.HERE "-F" raw > CADDY.QCOW2  

      qemu-img convert -f "raw", /nix/store/PATH.TO.IMAGING/NIXOS.NAME.FLASE/Caddy.img → cqcow2

       scp \ 
         "/Path/to/caddy.qcow2"\    
        deathraymind@PROXMOXHOST.COM:"${HOME}/QEMU/Images/"CADDY.QCOW2  

           virsh create CADDY.xml    /* Generate XML domain definition based on common.nix + custom configuration */
```


## 💾 Where to Find More Resources  
Check out: [[SOPS Nix]] for secrets management, or browse my ErebOS main documentation!

**Bada bing bada boom!** ✨🎉  

--- 

> 📝 STATUS: `ACTIVE` | SYS_REF: 0xNIX_VM_FLAKE