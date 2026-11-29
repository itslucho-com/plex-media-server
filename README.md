# plex-media-server

Plex Media Server in a Proxmox VE 9 container (LXC): hardened container, container firewall, nginx with a wildcard certificate, first library and Apple TV. **Homelab From Scratch #3.**

- 🎬 Video: https://www.youtube.com/watch?v=VMo1tXNqU7c (YouTube, in Spanish with an English audio track)
- 📖 Written guide: https://www.itslucho.com/writing/plex-on-proxmox/

## The series

1. [proxmox-setup](https://github.com/itslucho-com/proxmox-setup): install Proxmox on an old server.
2. [proxmox-hardening](https://github.com/itslucho-com/proxmox-hardening): secure Proxmox (firewall, SSH with a hardware key, fail2ban, certificate, first images).
3. **plex-media-server** (this repo): your own "Netflix" at home with Plex, in a container.

This repo assumes you already followed #2: the Datacenter firewall is on, the Debian 13 container template is downloaded and you have a certificate for your domain.

## Before you start

> [!WARNING]
> This setup is for **your home network**. Do not forward port 32400 (or 80/443) on your router to the internet.
> Before touching the firewall or SSH, keep a session open (or the Proxmox console) so you can't lock yourself out.

**Example values used in this repo.** Replace them with yours:

| What | Example |
|---|---|
| Container ID | `100` |
| Container hostname | `plex` |
| Container IP / gateway | `192.168.1.50/24` / `192.168.1.1` |
| SSH port (container) | `26845` |
| User | `itslucho` |
| Domain | `plex.itslucho.com` |
| Certificate files | `itslucho-fullchain.pem`, `itslucho.key` |

## Recommended order

1. [Create the container](01-create-container.md)
2. [Harden the container](02-harden-container.md) (fast version of #2)
3. [Turn on the container's own firewall](03-container-firewall.md)
4. [Install Plex Media Server](04-install-plex.md)
5. [nginx + wildcard certificate](05-nginx-wildcard-certificate.md)
6. [Your first movie](06-first-movie.md)
7. [Watch it on the Apple TV](07-apple-tv.md)

## Repo layout

```
config/
├── fail2ban/jail.local-sshd.conf     # [sshd] jail with the new port
├── nginx/plex.conf                   # nginx site: 80 → 443 → Plex (127.0.0.1:32400)
├── pve-firewall/100.fw.example       # container firewall as Proxmox stores it
└── ssh/sshd_config-hardening.conf    # SSH settings used in the video
```

## License

[MIT](LICENSE). Movie used in the video: *Tears of Steel*, (CC) Blender Foundation | mango.blender.org, CC BY 3.0.
