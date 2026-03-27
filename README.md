# Homelab Backups

Encrypted nightly backups of critical homelab databases and configs. Disaster recovery target: if the Proxmox host (trigkey) dies, everything needed to rebuild is here.

## What's in each backup

**Databases** (from `backup-critical.sh` on VM 300):
- Vaultwarden (LXC 107) — password vault, SQLite
- Vikunja (LXC 116) — kanban board, SQLite
- Pi-hole gravity (LXC 101) — DNS blocklists, SQLite
- Pi-hole config (LXC 101) — pihole.toml
- Homebox (LXC 103) — home inventory, SQLite
- Wiki.js (LXC 104) — documentation, PostgreSQL dump
- Miniflux (LXC 117) — RSS reader, PostgreSQL dump

**Configs** (from `backup-offsite-github.sh`):
- Wazuh (LXC 113) — custom rules, decoders, agent.conf, ossec.conf
- NPM (LXC 105) — SSL certs, docker-compose.yml
- Dashboard (LXC 109) — .env (API tokens), systemd services
- Unbound (LXC 101) — recursive resolver config
- Vikunja (LXC 116) — config.yml

**Not included** (too large for git):
- Uptime Kuma (LXC 102) — ~489MB, backed up via MacBook rsync instead

## Encryption

All backups are encrypted with GPG symmetric (AES-256) before push. The passphrase is stored at `/home/john/.backup-passphrase` on VM 300 (mode 600).

**CRITICAL:** The passphrase must also be stored somewhere accessible WITHOUT Vaultwarden or the Proxmox host — otherwise you can't decrypt when you need it most. Recommended: iCloud Keychain, printed copy in a safe, or similar break-glass location.

## Restore procedure

### From MacBook (or any machine with repo access)

```bash
# Clone the repo
git clone git@github.com:jayfirns/homelab-backups.git
cd homelab-backups/backups

# Decrypt (you'll need the passphrase)
gpg --decrypt homelab-backup-YYYYMMDD.tar.gz.gpg > homelab-backup.tar.gz

# Extract
mkdir restore && tar xzf homelab-backup.tar.gz -C restore

# Databases are in restore/databases/
# Configs are in restore/configs/
```

### Restoring individual services

**Vaultwarden:**
```bash
# Stop Vaultwarden, replace DB, start
cp restore/databases/vaultwarden-YYYY-MM-DD.db /opt/vaultwarden/vw-data/db.sqlite3
```

**Vikunja:**
```bash
cp restore/databases/vikunja-YYYY-MM-DD.db /opt/vikunja/vikunja.db
```

**Wiki.js (PostgreSQL):**
```bash
gunzip restore/databases/wikijs-postgres-YYYY-MM-DD.sql.gz
su - postgres -c 'dropdb wiki && createdb wiki'
su - postgres -c 'psql wiki < wikijs-postgres-YYYY-MM-DD.sql'
```

**Pi-hole:**
```bash
cp restore/databases/pihole-gravity-YYYY-MM-DD.db /etc/pihole/gravity.db
cp restore/databases/pihole-YYYY-MM-DD.toml /etc/pihole/pihole.toml
tar xzf restore/configs/unbound.tar.gz -C /
systemctl restart pihole-FTL unbound
```

**NPM SSL certs:**
```bash
tar xzf restore/configs/npm-certs.tar.gz -C /
# Restart NPM container
```

**Wazuh:**
```bash
tar xzf restore/configs/wazuh.tar.gz -C /
systemctl restart wazuh-manager
```

## Retention

Only the last **2 backups** are kept in the repo to control size. Older backups are pruned on each run.

Git history will grow over time with binary diffs. Run a periodic cleanup (quarterly):
```bash
# Reset repo history to reclaim space
git checkout --orphan temp
git add -A
git commit -m "reset: quarterly history cleanup"
git branch -D main
git branch -m main
git push -f origin main
```

## Schedule

| Script | Runs | Time |
|--------|------|------|
| `backup-critical.sh` | VM 300 systemd timer | 3:00 AM |
| `backup-offsite-github.sh` | VM 300 systemd timer | 3:30 AM |
| MacBook rsync | Part of backup-critical.sh | ~3:05 AM |

## Source

Scripts live in `ExternalAccess/scripts/ops/` (SSOT). Symlinked from `~/scripts/` on VM 300.
