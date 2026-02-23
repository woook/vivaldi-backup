# vivaldi-backup

A shell script to back up the Vivaldi browser profile on Linux.

## What it backs up

Only data that cannot be recovered from Vivaldi Sync or auto-downloaded:

- AdBlock rules
- Preferences / Secure Preferences
- Local extension settings
- Sync state
- Web Data (autofill, saved addresses)
- Other small config files

## What it excludes

- GPU / shader caches
- Browsing history, favicons, visited links
- Sessions and session storage
- Cookies
- Data already covered by Vivaldi Sync (bookmarks, passwords, notes, extensions)
- Site storage (IndexedDB, Local Storage, File System, Service Worker caches)
- Calendar, Mail, Contacts
- Regeneratable top-level caches (component cache, Safe Browsing DB, etc.)

## Usage

```bash
# Back up to default location (~/vivaldi-backups/)
./vivaldi-backup.sh

# Or specify a custom destination
./vivaldi-backup.sh /mnt/external/backups
```

Each backup is saved as a timestamped `.tar.gz` archive. The script keeps the
5 most recent backups and removes older ones automatically.

## Restore

```bash
tar -xzf ~/vivaldi-backups/vivaldi-backup_YYYY-MM-DD_HH-MM-SS.tar.gz -C ~/.config/
```

## Automate with cron

```bash
crontab -e
```

Add:
```
0 9 * * 1  /path/to/vivaldi-backup.sh
```

Runs every Monday at 9am.
