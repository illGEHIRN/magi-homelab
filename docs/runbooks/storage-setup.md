# Storage setup

> Last verified: 2026-11-28 on balthasar-2, Proxmox VE 9.3.1
> GUI paths use the notation from [runbook-shape.md](runbook-shape.md). Why the storage looks like this: [storage.md](../storage.md)

## Purpose
Setup complete storage topology on balthasar-2 using Proxmox GUI and Shell. This achieves a state where block storage is available to allocate to VMs and file storage is available for backups.

## Prerequisites
1. Clean Proxmox installed with basic networking, accounts, passwords and web GUI access (Shell can be accessed via SSH [see future SSH-setup.md] or directly in web GUI: *balthasar-2 → Shell*).
	- Expected starting state: one node (balthasar-2) with natively created `local` (file storage, ~70 GB) and `local-lvm` (LVM-thin block storage, ~140 GB), both on the *Host/Root disk*.

2. Physically installed disks from the *Disks* table below.

3. *Primary VM pool disk* and *Backup disk* wiped clean before initial setup: *balthasar-2 → Disks → select the disk → Wipe Disk*, for each one. ⚠️ This erases the disk.

### Parameters

Disks (serials omitted, find yours with `ls /dev/disk/by-id/`):

| Item | Model | by-id |
|---|---|---|
| Host/Root disk | WD Green 240 GB SSD | `ata-WDC_WDS240G2G0A-00JH30_<serial>` |
| Primary VM pool disk | Crucial BX500 480 GB SSD | `ata-CT480BX500SSD1_<serial>` |
| Backup disk | WD Blue 500 GB HDD | `ata-WDC_WD5000AAKX-00ERMA0_<serial>` |

Storage:

| Proxmox storage | Type | Disk | ZFS / LVM name | Mount path |
|---|---|---|---|---|
| `local` | dir (file) | Host/Root disk | `pve/root` (LVM volume) | `/var/lib/vz` |
| `local-lvm` | lvmthin (block) | Host/Root disk | `pve/data` (LVM-thin pool) | — |
| `vmdata` | zfspool (block) | Primary VM pool disk | `vmdata` (ZFS pool) | — |
| `backup` | dir (file) | Backup disk | `backup/dump` (ZFS dataset) | `/backup/dump` |

## Steps

1. Create the `vmdata` pool. *balthasar-2 → Disks → ZFS → Create: ZFS*:
	- Tick the *Primary VM pool disk* → Name: `vmdata`
	- RAID Level: *Single Disk*
	- Compression: *on*
	- ashift: *12*
	- Add Storage: *ticked* - this also creates the `vmdata` zfspool storage, so VM disks can go there right away
	- Expected: `vmdata` shows up in the sidebar and as *ONLINE* in *Disks → ZFS*

2. Create the `backup` pool. Click *Create: ZFS* again (one pool per run):
	- Tick the *Backup disk* → Name: `backup`
	- RAID Level: *Single Disk*
	- Compression: *on*
	- ashift: *12*
	- Add Storage: **unticked** - we want the ZFS filesystem on the disk (checksums, compression) but not the zfspool storage type, because backups are files (see [storage types](../storage.md#storage-types))
	- Expected: `backup` is *ONLINE* in *Disks → ZFS*, but does **not** show up in the sidebar

3. Create a folder-like dataset for backups. *balthasar-2 → Shell*:
	- `zfs create backup/dump` creates the dataset, ZFS mounts it automatically at `/backup/dump`
	- `zfs list` should list `backup/dump` with mountpoint `/backup/dump`

4. Add the dataset as a directory storage, including the safety setting. *balthasar-2 → Shell*:
	- `pvesm add dir backup --path /backup/dump --content backup --is_mountpoint yes`
	- `--content backup` allows only backup files on this storage
	- `--is_mountpoint yes` tells Proxmox to treat the storage as offline if the HDD isn't mounted. Without it, backups would fill the system SSD instead - which is undesirable.
	- GUI alternative: *Datacenter → Storage → Add → Directory* (ID: `backup`, Directory: `/backup/dump`, Content: *Backup* only), then run `pvesm set backup --is_mountpoint yes` in Shell, because the GUI has no field for it
	- Expected: `backup` now shows up in the sidebar

## Verification

*balthasar-2 → Shell*:

```bash
zpool status    # vmdata + backup: state ONLINE, "errors: No known data errors"
zfs list        # vmdata, backup, backup/dump (mountpoint /backup/dump)
pvesm status    # all active: local (dir), local-lvm (lvmthin), vmdata (zfspool), backup (dir)
```

*Datacenter → Storage*: `vmdata` has content *Disk image, Container*, `backup` has content *Backup* only.

## Rollback
In case this setup is to be undone. Essentially do the setup in *reverse order*: remove the Proxmox storage entries first, then the ZFS pools underneath them. To undo only one pool, run the commands for that pool only.

1. Check nothing important remains on the disks! Destroying the pool permanently erases its data.
	- `pvesm list vmdata`
	- `pvesm list backup`

2. Remove the Proxmox storage entries
	- `pvesm remove vmdata`
	- `pvesm remove backup`

3. Destroy the ZFS pools (this step is irreversible!)
	- `zpool destroy vmdata`
	- `zpool destroy backup` (also destroys the `backup/dump` dataset)

4. Optional: Wipe the disks completely (partition tables, etc.)
	- `wipefs -a /dev/disk/by-id/ata-CT480BX500SSD1_<serial>`
	- `wipefs -a /dev/disk/by-id/ata-WDC_WD5000AAKX-00ERMA0_<serial>`

5. Verify.
	- `zpool list` all pools should be gone
	- `pvesm status` storage entries should be gone
	- `lsblk` the disks should be without partitions (after step 4)

*GUI equivalent:*
*balthasar-2 → Disks → ZFS →* select the pool *→ More → Destroy*. Tick *Cleanup Disks* and *Cleanup Storage Configuration*. This achieves steps 2-4 in one (shorter) go. For `backup`, remove its storage entry first (step 2), as it's a dir storage and not a zfspool one.
