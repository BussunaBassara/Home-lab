# Proxmox VE 9.2 Installation

## What is Proxmox and Why Am I Using It?
![Proxmox Web UI](images/Proxmox_webUI.png)

Proxmox VE (Virtual Environment) is a free, open-source platform 
that allows me to run multiple virtual machines and containers on 
a single physical server. Think of it as the foundation of my 
homelab — everything I build runs on top of it.

Instead of buying multiple physical computers for each service I 
want to run, Proxmox lets me create isolated environments on one 
machine. This means I can run a DNS server, a file server, a 
firewall, and a monitoring tool all on the same node at the same 
time — each in its own separate space.

For this project, Proxmox gives me a real-world environment to 
practice the skills required for a cloud infrastructure role. 
The way I manage virtual machines and containers in my homelab 
mirrors how infrastructure is managed in production cloud 
environments. It is hands-on experience I can speak to 
confidently in an interview or on the job.

## What You Need
- A node (I used a Lenovo ThinkCentre M720q Tiny)
- A USB drive (8GB minimum)
- Rufus (Windows) or Balena Etcher to flash the USB
- The Proxmox VE ISO file

## Step 1 — Download the ISO
1. Go to https://www.proxmox.com/en/downloads
2. Click **Proxmox Virtual Environment**
3. Download **Proxmox VE 9.2 ISO Installer**

> ⚠️ Make sure you download the standard version — NOT the ARM64 version.
> ARM64 is for a different processor and will not work on most PCs and mini PCs.

## Step 2 — Flash the USB Drive
1. Open Rufus
2. Select your USB drive
3. Select the Proxmox ISO file
4. Set Write mode to **DD Image mode**
5. Click Start

## Step 3 — Configure BIOS
1. Plug the USB into your node
2. Power on and press **F1** to enter BIOS
3. Disable **Fast Boot**
4. Disable **Secure Boot**
5. Set boot order so USB boots first
6. Save and exit

> Press **F12** at startup to get a one-time boot menu if you don't 
> want to change BIOS settings permanently.

## Step 4 — Install Proxmox
1. Node will boot from USB and show the Proxmox installer
2. Select **Install Proxmox VE (Graphical)**
3. Follow the wizard:
   - Set your country and timezone
   - Set a root password
   - Set a static IP address for your node
   - Set your gateway (your router IP)
4. Click Install and wait for it to complete
5. Remove the USB when prompted and reboot

## Step 5 — Access the Web UI
Once rebooted, open a browser on any device on your network: https://YOUR-NODE-IP:8006

Login with:
- Username: `root`
- Password: (what you set during install)

> Your browser will warn about the certificate — click Advanced and 
> proceed. This is normal for a local self-signed certificate.

## Issues I Ran Into
| Problem | Cause | Fix |
|---------|-------|-----|
| Node wouldn't boot from USB | Fast Boot enabled in BIOS | Disabled Fast Boot |
| Downloaded wrong ISO | ARM64 version downloaded by mistake | Re-downloaded the standard x86_64 ISO |
| No boot menu on F12 | Secure Boot blocking USB | Disabled Secure Boot in BIOS |

## Step 6 — Post Installation Setup

After logging into the web UI for the first time, I ran a 
community post-install script in the Proxmox shell to configure 
the repositories and remove the subscription nag.

The script handles:
- Disabling the Enterprise Repository (requires a paid subscription)
- Enabling the No-Subscription Repository (free, community use)
- Removing the subscription nag popup on login
- Updating Proxmox VE to the latest packages
- Rebooting the system

### How to Run It

1. In the Proxmox web UI, click on your node name in the left panel
2. Click **Shell**
3. Paste and run:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"
```

4. Follow the prompts — accept the recommended options
5. The script will update Proxmox and reboot when done

> Script source: https://community-scripts.github.io/ProxmoxVE/
> Always review a community script before running it on your system.

### Why This Matters
Without this step, Proxmox shows a subscription nag on every 
login and the enterprise repo causes update errors since it 
requires a paid licence. This script fixes both issues and 
ensures the system is fully up to date before building on it.
