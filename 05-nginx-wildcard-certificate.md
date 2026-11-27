# 5. A name and a padlock: nginx + wildcard certificate

Plex works at `http://IP:32400/web`, but that's an IP, an odd port and no padlock. The goal is `https://plex.itslucho.com` with the same **wildcard certificate** (`*.itslucho.com`) used for Proxmox in #2.

**nginx** sits in front of Plex like a building's receptionist: it greets everyone at the main door (443, with the padlock) and walks them inside to Plex (`127.0.0.1:32400`).

## Install nginx and copy the certificate

```bash
sudo apt install -y nginx
```

From your computer (never print the private key on screen):

```bash
scp -P 26845 itslucho-fullchain.pem itslucho.key itslucho@plex.itslucho.com:~
```

On the container:

```bash
sudo install -d -m 700 /etc/nginx/ssl
sudo install -m 644 ~/itslucho-fullchain.pem /etc/nginx/ssl/
sudo install -m 600 ~/itslucho.key /etc/nginx/ssl/      # only root can read the key
rm ~/itslucho-fullchain.pem ~/itslucho.key
```

The certificate must be the **full chain** (certificate + intermediates) and the key must have **no passphrase**.

## The site

Copy [`config/nginx/plex.conf`](config/nginx/plex.conf) and enable it:

```bash
sudo vim /etc/nginx/sites-available/plex
sudo ln -s /etc/nginx/sites-available/plex /etc/nginx/sites-enabled/plex
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

What each part of `plex.conf` does:

| Line | What it does |
|---|---|
| `listen 80` + `return 301 https://…` | Anything on port 80 is redirected to HTTPS. |
| `listen 443 ssl` / `http2 on` | HTTPS (and HTTP/2) on 443. `http2 on` needs nginx 1.25.1+; Debian 13 ships a newer one. |
| `server_name plex.itslucho.com` | The name this site answers to. |
| `ssl_certificate` / `ssl_certificate_key` | The wildcard full chain and its private key. |
| `ssl_protocols TLSv1.2 TLSv1.3` | Modern TLS only. |
| `client_max_body_size 100M` | Allows bigger uploads from the web UI (e.g. posters). |
| `proxy_buffering off` | Streams video as it arrives instead of buffering it in nginx. |
| `location = /` + `if ($http_x_plex_device_name = '')` | A browser opening `https://plex.itslucho.com/` goes to the web app at `/web`; Plex apps (which send `X-Plex-*` headers) still reach `/`. |
| `proxy_pass http://127.0.0.1:32400` | Hands every request to Plex inside the container. |
| `Host`, `X-Real-IP`, `X-Forwarded-*` headers | Tell Plex the original name, client IP and scheme. |
| `Upgrade` / `Connection "upgrade"` | WebSockets, used by the Plex web app for live updates. |
| `proxy_read_timeout 86400` | Long timeout so streams and WebSockets aren't cut. |

Open `https://plex.itslucho.com` from the computer that has the `hosts` entry: padlock.

**Optional:** in Plex, *Settings → Network → Custom server access URLs*: `https://plex.itslucho.com:443`, so Plex apps also know that address.

## No wildcard certificate?

Get one with Let's Encrypt and a DNS challenge (certbot with your DNS provider's plugin, or acme.sh). Whatever you use: when the certificate renews, copy it again and run `sudo systemctl reload nginx`.
