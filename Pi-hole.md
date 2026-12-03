# Pi-hole Setup

## What is Pi-hole and Why Am I Using It?
![Pihole Dashboard](images/Pihole_dashboard.png)

Pi-hole is a free, open-source network-level ad and tracker blocker.
Instead of installing an ad blocker on every device separately, Pi-hole
works at the DNS level — meaning every device on my network is protected
automatically, including phones, smart TVs, and laptops.

When a device tries to load an ad or tracker, it asks Pi-hole for the
domain's IP address. Pi-hole checks its blocklist and if the domain is
blocked, it returns nothing — the ad never loads. This protects my
privacy and speeds up browsing across my entire network.

For my homelab, Pi-hole also gives me visibility into all DNS traffic
on my network through its dashboard, which is valuable for monitoring
and troubleshooting.

---

## Prerequisites

- Proxmox VE installed and running
- Access to the Proxmox shell

---

## Installation

I used the tteck community script which automates the creation of an
LXC container and installs Pi-hole inside it.

In the Proxmox shell, run:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/pihole.sh)"
```

The script will ask a few questions:
- Keep the default settings unless you have a reason to change them
- Note the IP address assigned to the container when it finishes

> Script source: https://community-scripts.github.io/ProxmoxVE/
> Always review a community script before running it on your system.

---

## Accessing the Dashboard

Once installed, open a browser and go to:
```
http://YOUR-PIHOLE-IP/admin
```

My Pi-hole IP is `192.168.100.112`, so I go to:
```
http://192.168.100.112/admin
```

---

## Pointing Devices to Pi-hole

Since my Safaricom HG8546M router has locked DNS settings, I had to
set DNS manually on each device.

**Proxmox node:**
```bash
nano /etc/resolv.conf

nameserver 192.168.100.112
nameserver 192.168.100.1
```


**Windows laptop:**
Control Panel → Network Connections → WiFi → IPv4 Properties
- Preferred DNS: `192.168.100.112`
- Alternate DNS: `192.168.100.1`

---

## Issues I Ran Into

### Gravity database corrupted
Updating blocklists failed with a database
corruption error.

**Cause:** I added too many blocked-lists in pihole which consumed a lot of disk space. The tteck script creates a 2GB container by default.
Pi-hole's gravity database needs more space to rebuild during updates.

**Fix:**
```bash
rm /etc/pihole/gravity.db
pihole -g
```

Then resize the container disk in Proxmox: Container → Resources →
Disk → Resize → add enough space to bring usage below 60%.

### Pi-hole not using itself for DNS after reboot
The container's `/etc/resolv.conf` was being reset on reboot.

**Fix:**
```bash
systemctl disable systemd-resolved
systemctl stop systemd-resolved
rm /etc/resolv.conf
nano /etc/resolv.conf
# Add: nameserver 127.0.0.1 and nameserver 192.168.100.1
```
