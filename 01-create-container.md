# 1. Create the container

Plex is a Linux service, so it goes in a **container (CT)**, not a VM (rule from video #2). The CT uses the **Debian 13** template downloaded in #2.

## In the web UI (Create CT)

| Tab | Setting | Value |
|---|---|---|
| General | CT ID / Hostname | `100` / `plex` |
| General | Unprivileged container | ✅ (default) |
| General | Nesting | ✅ (Debian 13 needs it) |
| General | Password | a long one (only for the console) |
| General | SSH public key | your public key (mine lives on a YubiKey) |
| Template | Template | `debian-13-standard_…_amd64.tar.zst` |
| Disks | Storage / Size | `local-lvm` / `500` GB |
| CPU | Cores | `2` |
| Memory | Memory / Swap | `2048` / `512` MB |
| Network | Bridge / IPv4 | `vmbr0` / static `192.168.1.50/24`, gateway `192.168.1.1` |
| Network | Firewall | ✅ **(keep it ticked: see step 3)** |

**Unprivileged** means root inside the container is mapped to a regular user on the host.

**About 500 GB:** `local-lvm` is *thin*: the disk only uses what you actually write. If the SSD where Proxmox lives is smaller, the disk is still created, but filling it with movies fills that SSD. Check the free space first in *Datacenter → your node → local-lvm → Summary*, and pick a size that fits.

## Same thing from the node shell

```bash
pveam list local                                   # find the exact template name
pct create 100 local:vztmpl/debian-13-standard_<version>_amd64.tar.zst \
  --hostname plex --unprivileged 1 --features nesting=1 \
  --cores 2 --memory 2048 --swap 512 \
  --rootfs local-lvm:500 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.1.50/24,gw=192.168.1.1,firewall=1 \
  --ssh-public-keys /root/my_key.pub \
  --start 1
pct enter 100                                      # console as root inside the CT
passwd                                             # set root's password from inside
```

> When you create the network card from the shell, `firewall=1` is **not** added by default. Without it, the container firewall rules do nothing.

## Need more space for movies?

Add a disk to the server and give it to the container, only for your movies:

1. *Datacenter → Storage → Add*: create the new disk as storage (LVM-Thin or Directory).
2. *CT 100 → Resources → Add → Mount Point*: pick that storage, a size, and the path `/media/movies`.

From the shell: `pct set 100 -mp0 <storage>:<size-in-GB>,mp=/media/movies`.

Prefer a **mount point** over a *bind mount* (a host folder shared with the CT): in unprivileged containers, bind mounts need UID/GID mapping to get the permissions right.
