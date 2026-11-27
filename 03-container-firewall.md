# 3. The container's own firewall

**The twist:** the rules in *Datacenter → Firewall* protect the **Proxmox hosts**, not the guests. Each VM or container has **its own firewall**, and it comes **off** (`enable: 0`). The host's automatic exceptions (the `management` IP set: 8006, 22, 3128, 5900–5999, 60000–60050) don't apply to guests either.

Think of an apartment complex: the main gatehouse guards the entrance (Datacenter firewall), but your apartment door is up to you (the container firewall).

For a guest firewall to work you need **three switches**:

1. The Datacenter firewall turned on (done in #2).
2. *CT 100 → Firewall → Options → Firewall: Yes*.
3. The **Firewall** checkbox on the container's network card (*CT 100 → Network → net0*). It's ticked by default when you create the card in the web UI, but not from the shell (`firewall=1`).

## Rules (CT 100 → Firewall → Add)

| Direction | Action | Protocol | Dest. port | Why |
|---|---|---|---|---|
| in | ACCEPT | tcp | `26845` | SSH (new port) |
| in | ACCEPT | tcp | `80` | HTTP → redirected to HTTPS by nginx |
| in | ACCEPT | tcp | `443` | HTTPS (nginx → Plex) |
| in | ACCEPT | tcp | `32400` | Plex's own port: local apps like the Apple TV connect here directly |

Then *Options → Input Policy: DROP* (check it; it's the guest default) and *Firewall: Yes*.

On a home network I leave them open to any source. **None of these ports is opened to the internet on the router.** On a server exposed to the internet, limit the source to an IP set of trusted addresses.

Proxmox stores it in `/etc/pve/firewall/100.fw`: see [`config/pve-firewall/100.fw.example`](config/pve-firewall/100.fw.example).

## Why 32400 if there's nginx on 443?

Plex apps on your network (Apple TV, Smart TVs, phones) connect straight to the server on `…plex.direct:32400`, with Plex's own encrypted certificate. They can't use your computer's `hosts` file, so `plex.itslucho.com` doesn't exist for them yet. Without 32400 they'd fall back to Plex's relay: slow, and treated as a remote connection.

**Optional, not needed for this setup:** Plex discovery uses UDP 32410 and 32412–32414 (GDM) and DLNA uses UDP 1900 / TCP 32469. The Apple TV finds the server through your Plex account.

## Locked out by the firewall?

The Proxmox web UI runs on the host, so it keeps working: turn the container firewall off in *CT 100 → Firewall → Options*, fix the rules and turn it on again.
