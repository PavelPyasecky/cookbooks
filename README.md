# Root filesystem inconsistency recovery

This runbook covers the boot-time error:

```
/dev/mapper/vgmint-root: UNEXPECTED INCONSISTENCY; RUN fsck MANUALLY.
(i.e., without -a or -p options)
fsck exited with status code 4
Failure: File system check of the root filesystem failed
```

Status code 4 means filesystem errors were found and not fully fixed.

## Recovery steps from the initramfs prompt

1. Identify the correct root device (the message may show `vgmint-root`
   or similar).

   ```
   ls /dev/mapper
   ls /dev/disk/by-uuid
   ```

2. If the volume group is not active, activate it:

   ```
   lvm vgchange -ay
   ```

3. Run a manual filesystem check on the root device.
   Avoid `-a` or `-p`; `-y` is acceptable for auto-answering "yes".

   ```
   fsck -f /dev/mapper/vgmint-root
   # or, to auto-fix without prompts:
   fsck -fy /dev/mapper/vgmint-root
   ```

4. Reboot after repairs:

   ```
   reboot
   ```

   If `reboot` is unavailable, run `exit` to continue the boot.

## If fsck cannot run or keeps failing

- Boot from a live USB and run `fsck` with the root filesystem unmounted.
- Verify the device name with `lsblk -f` or `blkid` in the live environment.

