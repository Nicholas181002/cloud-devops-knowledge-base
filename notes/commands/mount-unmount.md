# Mount and Umount

## Purpose

mount : Attach a filesystem to a directory.
umount : Detach a filesystem.

Mount point:
Directory where the filesystem is accessible.

## Common Mount Flags

-a : Mount eligible filesystems from fstab
-t : Specify filesystem type
-o : Specify mount options
-r : Mount read-only
-w : Mount read-write
-v : Verbose output

## Examples

lsblk
sudo mkdir -p /mnt/usb

sudo mount /dev/sdb1 /mnt/usb
sudo mount -t ext4 /dev/sdb1 /mnt/usb
sudo mount -o ro /dev/sdb1 /mnt/usb

findmnt
df -h

sudo umount /mnt/usb
sudo umount /dev/sdb1

## Common Umount Flags

-a : Unmount eligible filesystems
-l : Lazy unmount
-f : Force unmount, mainly for unreachable NFS
-v : Verbose output

## Persistent Mounting

Configuration file:

/etc/fstab

Example entry:

UUID=example-uuid /mnt/data ext4 defaults 0 2

Fields:

1. Device or UUID
2. Mount point
3. Filesystem type
4. Mount options
5. Dump backup setting
6. Filesystem check order

sudo blkid
sudo findmnt --verify
sudo mount -a

## Important Notes

- Mounting does not format storage.
- Unmounting does not delete data.
- The mount point must exist.
- Unmount before physically removing storage.
- Incorrect fstab entries can cause boot problems.
- Verify device names before mounting.
