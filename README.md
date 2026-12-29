# homelab

My home server, built on a used HP EliteDesk 800 G1 (60 CHF) running Proxmox. I use it to practise sysadmin and networking for my IT studies, and to replace a few subscriptions with my own services.

## Hardware

- HP EliteDesk 800 G1 Mini, i7-4790S, 16 GB DDR3
- 256 GB SSD (system) + 1 TB HDD (data)
- Wired ethernet, static IP

## What runs

Proxmox VE on the machine, one Ubuntu Server VM on top of it:

- **AdGuard Home**: DNS ad blocking for the TV
- **Navidrome**: my music library, streamed to my phone
- **Immich** (Docker): photo backup, one library per person
- **Jellyfin** (Docker): movies for the TV
- **Samba**: network shares for the data drive
- **Tailscale**: remote access, no open ports

The 1 TB drive is passed through to the VM, formatted ext4 and mounted at `/srv/storage`.

## Things that went wrong

- Wrong gateway typed during the Proxmox install, so no network. Fixed in `/etc/network/interfaces`.
- AdGuard couldn't use port 53 because `systemd-resolved` was already on it. Turned off its stub listener.
- Samba drive invisible in Windows: I had mapped it from an admin Command Prompt.

## Security

- Proxmox web UI only on the local network
- Remote access through Tailscale only, no port forwarding

## Next

- Proper backup: second disk, `rsync` from the server
- Local DNS names with a reverse proxy
- Windows Server VM to practise Active Directory