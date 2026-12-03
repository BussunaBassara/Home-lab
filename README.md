# My_Homelab

I have always believed that the best way to learn is by doing. As someone working
toward a Cloud Infrastructure Engineer role, I wanted to go beyond reading documentation
and actually get my hands dirty with the tools used in real production environments.

So I built a homelab.

The idea is simple — take a small, energy-efficient machine, install a hypervisor,
and start deploying real services. Every problem I run into, every fix I figure out,
every service I get running is a skill I now actually have, not just one I read about.

This is me, building in public. Happy labbing. 🖥️

---

## Table of Contents

- [Goals](#goals)
- [Hardware](#hardware)
- [Infrastructure](#infrastructure)
- [Network](#network)
- [Documentation](#documentation)
- [Roadmap](#roadmap)

---

## Goals

The purpose of this homelab is to build real, hands-on experience with tools and
concepts used in cloud infrastructure roles — by actually deploying and running them,
not just reading about them.

- Virtualisation and container fundamentals (Proxmox, LXC, Docker)
- Network infrastructure (DNS, VLANs, pfSense)
- Infrastructure as Code (Terraform, Ansible)
- Kubernetes — deploy and manage a cluster
- CI/CD pipelines and GitOps workflows
- Monitoring and observability (Grafana, Prometheus)
- Cloud-native and cloud-adjacent infrastructure
- Automated backups and disaster recovery

---

## Hardware

| Component | Spec |
|-----------|------|
| Node | Lenovo ThinkCentre M720q Tiny 16GB DDR4 512GB SSD
| UPS | Hikvision 2000VA | — |


> The Lenovo M-series Tiny PCs are lightweight, quiet and energy efficient (11–13W idle),
> making them ideal for a homelab that runs 24/7 without shooting up your electricity bill.
> Kenya has a good second hand market for these — worth checking before buying new.

---

## Infrastructure

| Service | Type | IP | Purpose |
|---------|------|----|---------|
| Proxmox VE 9.2 | Hypervisor (bare metal) | 192.168.100.200 | Virtualisation host |
| Pi-hole + Unbound | LXC Container | 192.168.100.112 | Network-wide DNS ad blocking + recursive resolver |
| Glance | LXC Container | 192.168.100.114 | Homelab dashboard |

---

## Network

```
Safaricom Fibre
      │
 HG8546M Router (192.168.100.1)
      │
 Proxmox Node — 192.168.100.200
      ├── Pi-hole LXC — 192.168.100.112
      └── Glance LXC  — 192.168.100.114
```

**DNS chain:** `Devices → Pi-hole (192.168.100.112) → Unbound → Root DNS servers`


---

## Documentation

Step-by-step write-ups for everything I have set up, including issues I ran into
and how I fixed them.

| # | Doc | Description |
|---|-----|-------------|
| 01 | [Proxmox Setup](proxmox.md) | Bare metal install, BIOS config, post-install script |
| 02 | [Pi-hole + Unbound](Pi-hole.md) | DNS filtering, recursive resolver, reboot fixes |
| 03 | [Glance](Glance.md) | Glance dashboard configuration and fixes |
| 04 | [UPS](Ups.md) | Power protection, NUT attempt, lessons learned |

---

## Roadmap

## Roadmap

### Phase 1 — One Machine, A Few Useful Things 
- [x] Install Proxmox VE on bare metal
- [x] Deploy LXC containers for lightweight services
- [x] Pi-hole + Unbound for network-wide DNS filtering
- [x] Glance dashboard as a homelab start page
- [ ] Add Tailscale for remote access from anywhere

### Phase 2 — Make the House Use It
- [ ] Reverse proxy with Caddy (friendly names instead of IP:port)
- [ ] First Docker applications
- [ ] AdGuard Home as an alternative DNS option

### Phase 3 — Add a Second and Third Node
- [ ] Proxmox cluster across multiple nodes
- [ ] k3s (lightweight Kubernetes)
- [ ] Gitea — self-hosted Git server
- [ ] ArgoCD — GitOps, deploy what you commit
- [ ] Prometheus + Grafana + Loki — monitoring and observability
- [ ] Ansible — patch and manage every machine consistently

> Note: Phase 3 is only necessary if you want to learn Kubernetes.
> Plenty of good labs stop at Phase 2.

### Phase 4 — Local AI
- [ ] Dedicated node for local AI workloads
- [ ] Ollama + Open WebUI for running local models

---

### Remote Access Strategy

| Tool | Purpose |
|------|---------|
| [Tailscale](https://tailscale.com/) | For me — advertise home network, split DNS, access from anywhere |
| [Cloudflare Zero Trust](https://www.cloudflare.com/zero-trust/) | For others — publish a service on a subdomain without opening router ports |

---

## Resources

- [Proxmox VE Documentation](https://pve.proxmox.com/wiki/Main_Page)
- [Pi-hole Documentation](https://docs.pi-hole.net/)
- [ServeTheHome — Tiny/Mini/Micro Guide](https://www.servethehome.com/introducing-project-tinyminimicro-home-lab-revolution/)
- [Glance Dashboard](https://github.com/glanceapp/glance)