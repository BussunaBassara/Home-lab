# Glance Dashboard

## What is Glance and Why Am I Using It?
![Glance](images/Glance_home.png)
![Glance](images/Glance_homelab.png)

Glance is a free, open-source self-hosted dashboard that gives me a single page to monitor everything running in my homelab. Instead of opening multiple browser tabs to check Proxmox, Pi-hole, news feeds and YouTube channels separately, Glance pulls it all into one place.

For this project, Glance serves as my homelab's control centre. It shows me the health of my services in real time, DNS statistics from Pi-hole, server resource usage, and tech news — all from one URL. It is also my first hands-on experience configuring a YAML-based application, which is a skill used heavily in DevOps and cloud infrastructure roles.

---

## What You Need

- Proxmox VE installed and running
- A network connection on the Proxmox node

---

## Step 1 — Install Glance via Community Script

In the Proxmox web UI, click on your node name in the left panel, then click **Shell** and run:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/glance.sh)"
```

The script will:
- Create a new LXC container automatically
- Install Glance inside it
- Start the Glance service

>Script source: https://community-scripts.github.io/ProxmoxVE/scripts?id=glance — always review a community script before running it on your system.

---

## Step 2 — Find Your Glance Container IP

Once the script finishes, check the IP assigned to your Glance container:

1. In the Proxmox web UI, click on the new Glance container in the left panel
2. Click **Console** and log in as root
3. Run:

```bash
ip a | grep inet
```

Note the IP address — mine is `192.168.100.114`.

---

## Step 3 — Access Glance

Open a browser and go to:

```
http://YOUR-GLANCE-IP:8080
```

You will see the default Glance dashboard.

---

## Step 4 — Find the Config File

The community script installs Glance with the config file at a different location than the official docs suggest.

To confirm where your config file is:

```bash
systemctl status glance
```

Look for `--config` in the output. Mine showed:

```
--config /opt/glance_data/glance.yml
```

---

## Step 5 — Configure the Dashboard

Edit the config file:

```bash
nano /opt/glance_data/glance.yml
```

Glance uses YAML format. Indentation matters — use spaces, never tabs.

Glance **auto-reloads** when you save the file. No restart needed for config changes.

After editing, save with **Ctrl+X → Y → Enter** and refresh your browser.

---

## Step 6 — Restart Glance

If Glance stops responding or you need to apply major changes:

```bash
systemctl restart glance
```

---

## Issues I Ran Into

| Problem | Cause | Fix |
|---------|-------|-----|
| DNS stats widget showing 0 | Pi-hole v6 changed its API — Glance's built-in `dns-stats` widget is built for v5 | Replaced with a `custom-api` widget querying `/api/stats/summary` directly |
| Glance failing to start after config edit | YAML indentation error from pasting in nano | Used `cat >` command to write the whole file cleanly in one paste |

---

## Accessing Glance

```
URL: http://192.168.100.114:8080
```