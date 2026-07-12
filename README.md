# Proxmox SD Card Backup via rsync (macOS → Proxmox host)

Reference notes for backing up MacBook folders (Desktop, Documents, Pictures, Projects) to an SD card mounted directly on a Proxmox host, using rsync over SSH.

## Environment

- **Proxmox host:** `pve`, Debian-based (Proxmox VE 9.2.3 / kernel 7.0.12-1-pve)
- **Client:** macOS, zsh shell
- **Backup target:** SD card (SDXC, 119.1G) connected via USB reader to the Proxmox host, mounted at `/mnt/sdcard`
- **Filesystem:** exFAT (chosen over FAT32 for no 4GB file-size limit; chosen over ext4 to keep native macOS readability if the card is ever read directly on the Mac)
- **Access:** root over SSH, password auth (key-based auth deliberately not set up — password entry preferred)

## 1. Identify the SD card device

```bash
lsblk
# or, right after plugging it in:
dmesg | tail -20
```

Look for a `disk`/`part` entry like `mmcblk0` / `mmcblk0p1` (SD/MMC readers show up as `mmcblk*`, not `sd*`). `lsblk` only shows raw size and device type — it does **not** show filesystem type.

## 2. Format as exFAT

```bash
apt update
apt install exfatprogs        # modern exFAT tools, no FUSE needed on kernels 5.4+
mkfs.exfat -n BACKUPSD /dev/mmcblk0p1
blkid /dev/mmcblk0p1          # confirm TYPE="exfat"
```

## 3. Mount it

```bash
mkdir -p /mnt/sdcard
mount /dev/mmcblk0p1 /mnt/sdcard
df -h /mnt/sdcard
```

## 4. Make the mount persistent (fstab)

Get the UUID (more stable than device name — `mmcblk0p1` can shift if reader/ports change):

```bash
blkid /dev/mmcblk0p1
```

Add to `/etc/fstab`:

```
UUID=EE5F-98A7  /mnt/sdcard  exfat  defaults  0  0
```

`defaults` is sufficient here because access is root-only. (If a non-root user needed write access to a FAT32/exFAT mount, you'd add `uid=0,gid=0,umask=000` — FAT-family filesystems have no native Unix permissions, so Linux invents them at mount time; without a permissive umask, non-root users can get locked out even though the mount "succeeds.")

Apply and verify without rebooting:

```bash
systemctl daemon-reload   # sync systemd's view of fstab after manual edits
mount -a
df -h /mnt/sdcard
```

Test persistence with an actual `reboot` once, then confirm `df -h /mnt/sdcard` shows the mount without manual intervention.

## 5. Create backup folder structure

Only the parent needs to exist — rsync auto-creates **one** missing directory level per destination path (not multiple nested missing levels; use `--mkpath` on rsync 3.2.3+ if that's needed):

```bash
mkdir -p /mnt/sdcard/backup/
```

## 6. SSH convenience alias (Mac side)

`~/.ssh/config`:

```
Host pve-backup
    HostName 10.0.0.100
    User root
```

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
ssh pve-backup   # test
```

## 7. Fix locale warnings (`setlocale: LC_CTYPE: cannot change locale (UTF-8)`)

**Root cause:** macOS Terminal often sets `LC_CTYPE="UTF-8"` (malformed — missing a language/region prefix like `en_US.`) instead of a full locale name. SSH forwards this to the remote host, which can't resolve it, even if the proper locale (e.g. `en_US.UTF-8`) is installed there.

**Client-side fix (`SendEnv` negation) requires OpenSSH ≥ 8.7** — doesn't work silently on older clients (macOS ships OpenSSH 8.6 as of this setup).

**Fix that actually worked — server-side, on Proxmox:**

```bash
nano /etc/ssh/sshd_config
```

Comment out:

```
#AcceptEnv LANG LC_*
```

```bash
systemctl restart sshd
```

Reconnect — warnings gone, regardless of what the client tries to send.
![Fixed config in SSHD for locale issue](images/edited-sshd-config-fixed-locale-issue.png)
## 8. rsync commands (run individually, one folder at a time)

Plain sync (add/update only, exFAT-safe flags):

```bash
rsync -rtvz --progress ~/Desktop/   pve-backup:/mnt/sdcard/backup/Desktop/
rsync -rtvz --progress ~/Documents/ pve-backup:/mnt/sdcard/backup/Documents/
rsync -rtvz --progress ~/Pictures/  pve-backup:/mnt/sdcard/backup/Pictures/
rsync -rtvz --progress ~/Projects/  pve-backup:/mnt/sdcard/backup/Projects/
```

**Mirror mode** (destination deletions match source — true mirror, not an accumulating archive):

```bash
rsync -rtvz --progress --delete ~/Desktop/   pve-backup:/mnt/sdcard/backup/Desktop/
rsync -rtvz --progress --delete ~/Documents/ pve-backup:/mnt/sdcard/backup/Documents/
rsync -rtvz --progress --delete ~/Pictures/  pve-backup:/mnt/sdcard/backup/Pictures/
rsync -rtvz --progress --delete ~/Projects/  pve-backup:/mnt/sdcard/backup/Projects/
```

Preview any `--delete` run first:

```bash
rsync -rtvz --progress --delete --dry-run ~/Desktop/ pve-backup:/mnt/sdcard/backup/Desktop/
```

### Flag reference

| Flag | Meaning |
|---|---|
| `-r` | recursive (descend into subfolders) |
| `-t` | preserve modification times (needed so rsync can detect unchanged files on repeat runs) |
| `-v` | verbose (list files being transferred) |
| `-z` | compress data in transit |
| `--progress` | live per-file transfer progress |
| `--delete` | remove files from destination that no longer exist in source (true mirror) |
| `--dry-run` | simulate only, no changes made |

**Deliberately not using `-a` (archive mode):** `-a` = `-rlptgoD`, which tries to preserve symlinks, permissions, ownership, and device files. exFAT can't store any of that Unix metadata, so `-a` just produces warnings/no-ops on this destination. `-rtvz` only requests what exFAT can actually represent.

## 9. Verify a transfer

```bash
ssh pve-backup "du -sh /mnt/sdcard/backup/*"
```

## 10. Known issue: mixed Thai/English filenames → rsync error 23

**Symptom:**
```
rsync error: some files could not be transferred (code 23) ... [sender=2.6.9]
```
with an underlying `Invalid argument` on a specific file.

**Cause:** macOS ships a very old rsync (2.6.9, pre-3.0, due to GPLv3 licensing — Apple never updated it). Combined with macOS storing filenames in NFD (decomposed) Unicode normalization vs. Linux's NFC (composed) expectation, this trips up on combining characters — which Thai script uses heavily (vowel/tone marks). ASCII-only English filenames aren't affected since there's nothing to normalize.

**Fix applied:** rename the affected file(s) to English-only characters. This is a systemic limitation of the macOS-rsync + exFAT/Linux-driver chain, not a one-off — expect it to recur on any non-ASCII filename until/unless the SD card is reformatted to ext4 (better Unicode handling, but loses native Mac readability if the card is ever read directly on macOS).

## 11. Safely detaching the SD card to read on macOS

On Proxmox:

```bash
lsof /mnt/sdcard      # confirm nothing has open handles
umount /mnt/sdcard
df -h /mnt/sdcard      # confirm it's gone
```

Then physically remove the card/reader. exFAT is natively read/write on macOS — no drivers needed; it should mount automatically in Finder as `BACKUPSD`.

**To reattach to Proxmox later:** eject properly from macOS (`diskutil eject /Volumes/BACKUPSD` or Finder eject), reconnect to Proxmox, then:

```bash
mount -a   # fstab UUID entry remounts it automatically at /mnt/sdcard
```

## Open items / possible future improvements

- **Key-based SSH auth** (`ssh-copy-id pve-backup`) — deliberately skipped for now in favor of typing the password each time. Would be required if this is ever automated via `launchd`, since scheduled jobs can't respond to interactive password prompts.
- **ext4 reformat** — would fully resolve the Thai-filename issue and add proper journaling, at the cost of native macOS readability.
- **`launchd` scheduling** — not yet set up; current workflow is manual, one-folder-at-a-time rsync runs.
 
