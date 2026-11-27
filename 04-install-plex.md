# 4. Install Plex Media Server

Install it from the **official repository**, with its signing key, so Plex updates along with the rest of the system (`apt update && apt full-upgrade`). In 2025 Plex asked every server owner to update because of a vulnerability (CVE-2025-34158, fixed in PMS 1.42.1).

Since PMS 1.43.0 the repository is `repo.plex.tv` with a new key (v2). Source: [Plex Support: Enable repository updating](https://support.plex.tv/articles/235974187-enable-repository-updating-for-supported-linux-server-distributions/).

```bash
sudo apt install -y curl gnupg2
curl -L https://downloads.plex.tv/plex-keys/PlexSign.v2.key \
  | sudo gpg --yes --dearmor -o /etc/apt/keyrings/plexmediaserver.v2.gpg
gpg --show-keys --with-fingerprint /etc/apt/keyrings/plexmediaserver.v2.gpg
#   expected fingerprint: 6EFF EB47 8A65 59D7 5C7C  4FE7 06C5 2179 0B9C FFDE
echo "deb [signed-by=/etc/apt/keyrings/plexmediaserver.v2.gpg] https://repo.plex.tv/deb/ public main" \
  | sudo tee /etc/apt/sources.list.d/plex.list
sudo apt update
sudo apt install -y plexmediaserver
systemctl status plexmediaserver
```

## First setup

From a computer **on the same network**, open `http://192.168.1.50:32400/web`:

1. Sign in with your Plex account.
2. Name the server.
3. **Untick "Allow me to access my media outside my home"**: this Plex is for the house. Leave *Settings → Remote Access* disabled.

If it doesn't let you claim the server, use an SSH tunnel and open `http://localhost:8888/web`:

```bash
ssh -p 26845 -L 8888:127.0.0.1:32400 itslucho@plex.itslucho.com
```

## Protect the account

Your Plex account is the key to your server:

- **Turn on two-factor authentication**: on plex.tv, *Account → Two-Factor Authentication → Enable*. You need your own account password first, and keep the recovery codes somewhere safe. After a security incident in September 2025, Plex asked users to do exactly this.
- **Optional:** in *Settings → Online Media Sources*, disable the sources you don't use (free movies and shows, live TV), so the apps only show your own libraries.
