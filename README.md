# homelab
Home lab on Proxmox: AdGuard Home DNS filtering, Navidrome music server, documented step by step.

A personal home lab built on a second-hand mini PC with **Proxmox VE**, created to practise infrastructure and system administration skills during my ICT studies. Everything here was built, broken and fixed by hand, and documented as I went.

## What it does

- Virtualises services on a single low-power machine with Proxmox VE
- Filters ads and trackers at DNS level for my TV with AdGuard Home
- Streams my own music library with Navidrome, reachable privately from my phone through Tailscale

## Hardware

Component ; Details 

Machine : HP EliteDesk 800 G1 USDT (Desktop Mini)
CPU : Intel Core i7-4790S
RAM : 16 GB DDR3
Storage : 256 GB SSD
Network : Wired Gigabit Ethernet, static IP

## Architecture

HP EliteDesk 800 G1
└── Proxmox VE 9.2 (hypervisor, web UI on :8006)
    └── Ubuntu Server VM (26.04 LTS, 32 GB disk, static IP, start at boot)
        ├── AdGuard Home   - DNS filtering (port 53)
        ├── Navidrome      - music streaming (port 4533)
        └── Tailscale      - private remote access (Tailscale Serve, HTTPS)


Clients: a Google TV using AdGuard Home as its DNS, and an iPhone using the Flo app to stream from Navidrome.

## What I built

### 1. Proxmox VE

- Wrote the installer to a USB stick with Rufus (DD image mode)
- Enabled Intel virtualization (VT-x / VT-d) in the BIOS
- Installed Proxmox on the SSD with a static IP and managed it from my main PC through the web interface
- Replaced the paid enterprise repositories with the no-subscription ones and upgraded the system
- Uploaded the Ubuntu Server ISO and created the first VM, with the QEMU guest agent, discard/SSD emulation and CPU type `host`
- Enabled "Start at boot" for the VM and took a snapshot (`adguard-working`) before further changes

### 2. AdGuard Home (DNS-level ad blocking)

- Installed on the Ubuntu Server VM
- Upstream resolvers: Cloudflare and Quad9 over DNS-over-HTTPS, queried in parallel
- Blocklist: HaGeZi Pro, plus a 64 MB DNS cache with optimistic caching
- Set the TV to a static IP with the AdGuard VM as its DNS server
- Verified with `nslookup doubleclick.net <adguard-ip>`, which returns `0.0.0.0` for blocked domains, while normal sites resolve
- Turned off usage and diagnostics reporting and ad personalization on the TV

**Result:** thousands of blocked requests visible in the query log, and a noticeably faster TV interface.

**Scope decision:** only the TV uses it for now. I did not change the router, so a problem with the server can never take the whole household offline.

### 3. Navidrome (self-hosted music streaming)

- Installed from the official `.deb` package directly on Ubuntu Server (no Docker), managed as a systemd service
- Copied the music library from Windows to the server with `scp`
- Set up a dedicated group and SGID permissions on the music folder so my user can manage files without `sudo`
- Generated an M3U playlist with `find`
- Installed Tailscale and published Navidrome with `tailscale serve` (private HTTPS inside my tailnet, not Funnel, so it is not exposed to the internet)
- Tested streaming from the Flo app on iPhone over mobile data

Full write-up: [docs/navidrome.md](docs/navidrome.md)

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| Proxmox unreachable, ping lost most packets | IP/gateway entered during install did not match my network | Corrected `address` and `gateway` in `/etc/network/interfaces` and the IP in `/etc/hosts`, then rebooted |
| `apt update` returned 401 errors | Default enterprise repositories need a paid subscription | Disabled the `pve-enterprise` and `ceph` enterprise repos and added `pve-no-subscription` |
| AdGuard Home could not bind port 53 | `systemd-resolved` was already listening on it | Added `/etc/systemd/resolved.conf.d/adguardhome.conf` with `DNSStubListener=no`, pointed `/etc/resolv.conf` at the non-stub file, restarted the service |
| Could not edit Navidrome's music folder | Folder owned by the `navidrome` system user | Added my user to the `navidrome` group, `chmod -R g+rwX` and `chmod g+s` on the folder |
| Browser warns "not secure" on Proxmox | Self-signed certificate | Accepted for a LAN-only service; the web UI is never exposed to the internet |

## Security notes

- Proxmox web UI (8006) is reachable only on the local network
- Remote access goes through Tailscale, not port forwarding
- No credentials or keys are stored in this repository

## Next steps

- Windows Server VM as an Active Directory domain controller
- Backups to a separate disk (Proxmox Backup Server) with a documented restore test
- Ansible playbooks to configure the Linux VMs
- Monitoring (Zabbix or Grafana + Prometheus)
