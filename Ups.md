# UPS — Power Protection

## What is a UPS and Why Am I Using It?
![UPS](images/ups.jpeg)

A UPS (Uninterruptible Power Supply) is a battery backup device that keeps equipment running during a power outage. When the main power cuts, the UPS switches to battery instantly — giving connected devices time to either keep running or shut down cleanly without data loss.

For this project, the UPS protects my Proxmox node from sudden power cuts which are common in Nairobi. A sudden power loss to a running server can corrupt the filesystem, damage virtual machines, and lose unsaved data. The UPS prevents all of that.

---

## Hardware

| Component | Detail |
|-----------|--------|
| Model | Hikvision DS-UPS2000 (2000VA) |
| Connection | USB data cable to Proxmox node |
| Purpose | Power protection for Proxmox node |

---

## Step 1 — Connect the UPS

1. Plug the Proxmox node power cable into the UPS output socket
2. Connect the USB data cable from the UPS to the Proxmox node
3. Power on the UPS

The node is now protected. If mains power cuts, the UPS battery keeps the node running.

---

## Step 2 — Attempt Software Monitoring with NUT

NUT (Network UPS Tools) is an open-source tool that monitors a UPS over USB and can automatically shut down the server safely when the battery runs low.

I attempted to set up NUT to monitor the Hikvision UPS.

Install NUT on the Proxmox node:

```bash
apt install nut nut-client nut-server -y
```

Scan for the UPS:

```bash
nut-scanner -U
```

The scanner detected the UPS using the `richcomm_usb` driver.

---

## Issues I Ran Into

| Problem | Cause | Fix |
|---------|-------|-----|
| NUT driver returning fatal errors | Hikvision UPS does not use standard USB HID protocol | No fix available — Hikvision is not on the NUT compatible hardware list |
| `richcomm_usb` driver detected but failed | vendorid/productid parameters rejected | Abandoned NUT for this UPS model |

---

## Current Status

The UPS is used for **power protection only**. Software monitoring via NUT was not achievable with this hardware.

The Proxmox node stays running during short power cuts. For extended outages, the node must be shut down manually.

---

## Future Options

When budget allows, replace or add a UPS with full NUT support:

| Model | Estimated Cost (KES) | NUT Support |
|-------|----------------------|-------------|
| APC Back-UPS 650VA | 8,000 – 10,000 | ✅ Plug and play |
| Eaton 5S | 12,000 – 15,000 | ✅ Well supported |

Both are available in Nairobi via Jumia or local computer shops.

---

## References

- [NUT Compatible Hardware List](https://networkupstools.org/stable-hcl.html)
- [NUT Documentation](https://networkupstools.org/docs/user-manual.chunked/)