# 2. Harden the container (fast version)

Same steps as [proxmox-hardening](https://github.com/itslucho-com/proxmox-hardening), applied to the container. Every setting is explained there.

## Reach it by name (on your computer)

Until there is a local DNS, add the name to your computer's `hosts` file:

```bash
sudo vim /etc/hosts
# 192.168.1.50   plex.itslucho.com
```

## Update, user and key

```bash
ssh root@plex.itslucho.com              # works with the key added when creating the CT
apt update && apt full-upgrade
adduser itslucho
apt install sudo                        # if it's already installed, apt says so
usermod -aG sudo itslucho
```

From your computer, copy your public key to the new user and test it:

```bash
ssh-copy-id itslucho@plex.itslucho.com
ssh itslucho@plex.itslucho.com
```

## SSH: only my user, only with a key, on a new port

Apply [`config/ssh/sshd_config-hardening.conf`](config/ssh/sshd_config-hardening.conf) (in the video I edit `/etc/ssh/sshd_config`; the drop-in file works the same).

```bash
sudo vim /etc/ssh/sshd_config            # or: sudo cp sshd_config-hardening.conf /etc/ssh/sshd_config.d/hardening.conf
sudo sshd -t                             # no output = no errors
sudo sshd -T | grep -Ei 'port|permitrootlogin|passwordauthentication|allowusers'
sudo systemctl restart ssh
```

**Without closing this session**, test from another terminal:

```bash
ssh -p 26845 itslucho@plex.itslucho.com  # gets in
ssh -p 26845 root@plex.itslucho.com      # Permission denied
```

> If the new port doesn't take effect, check whether SSH runs through socket activation (`systemctl status ssh.socket`). If it's active, switch to the service: `sudo systemctl disable --now ssh.socket && sudo systemctl enable --now ssh.service`.

The container firewall is still off at this point; step 3 opens only the new port.

## fail2ban for SSH

```bash
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo vim /etc/fail2ban/jail.local        # [sshd] section → config/fail2ban/jail.local-sshd.conf
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

> **Unprivileged container:** fail2ban bans with nftables inside the container. Test it once (a few failed logins from another machine, then `sudo fail2ban-client status sshd` and `sudo nft list ruleset`). Don't make the container privileged just for this.

## Locked out?

That's the perk of a container: from the node shell, `pct enter 100` (or *CT 100 → Console* in the web UI) gets you in as root. Revert the change and restart the service.
