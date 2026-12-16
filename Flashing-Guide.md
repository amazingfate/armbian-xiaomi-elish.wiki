This is the guide for Armbian on Xiaomi Mi Pad 5 Pro (`xiaomi-elish`) with U-Boot as the boot firmware. If you want the guide for the previous version with the Linux kernel flashed directly to the Android boot partition, see [Flashing-Guide-for-kernel-flashed-to-boot-partition](https://github.com/amazingfate/armbian-xiaomi-elish/wiki/Flashing-Guide-for-kernel-flashed-to-boot-partition).

Boot chain of the UEFI/U-Boot installation:

```text
ABL
 └─ Android boot_a/boot_b: U-Boot (+ built-in recovery in its ramdisk)
     └─ ESP: EFI/BOOT/BOOTAA64.EFI (GRUB)
         └─ rootfs /boot: Stubble kernel + initramfs (matching BOE/CSOT DTB embedded)
```

The unified image supports both BOE and CSOT panels. The panel is detected automatically from the ABL bootargs; no separate panel-specific kernel image is needed.

## Pre-installation

**Partitioning will wipe existing Android data.** Back up anything important first.

This version installs a new UEFI rootfs. Migration from an existing ABL-kernel rootfs is not supported. If your tablet already has `esp` and `linux` partitions from a previous installation, you may reuse them as long as the ESP is large enough for the EFI image (at least 257 MiB by default) and the Linux partition is large enough for the rootfs image.

### Partition the UFS

The built-in recovery ships in `<version>.u-boot.img`, so Orange Fox Recovery and the old separate `boot_recovery.img` are no longer required. Partitioning is still a manual operation in the recovery shell.

1. Boot into fastboot mode and start U-Boot temporarily with the bundled recovery:

   ```sh
   fastboot boot <version>.u-boot.img
   ```

   If the device has no bootable EFI system yet, U-Boot will try USB EFI and the EFI boot manager first, then start the built-in recovery from RAM. U-Boot does not provide a menu entry to select recovery; recovery is the final fallback after the earlier boot attempts fail or return.

2. Connect the USB-C port to the host. The recovery exposes a USB NCM network interface; the host gets address `172.16.42.2` by DHCP (or configure it statically). Log in over SSH:

   ```sh
   ssh root@172.16.42.1
   ```

   The recovery password is `1234`. Recovery SSH listens only on the USB gadget interface and does not touch the rootfs. The password is public, so only connect it to a trusted host.

3. Check the existing UFS layout before changing anything:

   ```sh
   lsblk -o NAME,SIZE,TYPE,PARTLABEL
   parted /dev/sda print
   ```

   Use the actual UFS block device shown by `lsblk` (usually `/dev/sda`). Elish uses 4096-byte logical sectors. Do not assume partition numbers; inspect your device's GPT first.

4. Resize Android `userdata` and create the ESP and Linux partitions, for example:

   ```sh
   parted /dev/sda
   ```

   ```text
   (parted) print
   (parted) resizepart 34
   End? [122GB]? 32GB
   (parted) mkpart esp fat32 32GB 32.5GB
   (parted) set 35 esp on
   (parted) mkpart linux ext4 32.5GB 100%
   (parted) quit
   ```

   Adapt the partition numbers and sizes to your device. `userdata` is used for the example above; choose its new end so the remaining space is large enough for the Linux rootfs. Create an ESP of at least 257 MiB; the 512 MiB example is also fine. Name the partitions `esp` and `linux` if you want to use the exact fastboot commands below.

   The `.efi.img` and `.rootfs.img` files are complete FAT and ext4 filesystem images, so you do not need to format the new partitions before flashing. The recovery includes `parted`, `sfdisk`, `blkid`, `lsblk`, `mkfs.fat`/`fsck.fat` and `mkfs.ext4`/`e2fsck`, but it never mounts the rootfs or runs `switch_root` automatically.

5. Reboot back to fastboot mode.

## Installation

### Download images

Download three files with the same version prefix, for example:

```text
Armbian-..._Xiaomi-elish_..._gnome_desktop.u-boot.img
Armbian-..._Xiaomi-elish_..._gnome_desktop.efi.img
Armbian-..._Xiaomi-elish_..._gnome_desktop.rootfs.img
```

| File | Destination |
| --- | --- |
| `<version>.u-boot.img` | Android `boot_a` or `boot_b` (unified U-Boot with built-in recovery) |
| `<version>.efi.img` | Existing EFI system partition (`esp`), mounted at `/boot/efi` |
| `<version>.rootfs.img` | Existing Linux root partition (`linux`), mounted at `/` |

Check the `.sha` files if provided. If the downloaded images are compressed (`.xz`, `.zst`, etc.), decompress them first. The build publishes only these three partition images, not a complete disk image; do not flash a full GPT disk image over the tablet's UFS.

### Flash images

Enter fastboot mode. Use the original bootloader fastboot (hold Volume Down while powering on) for flashing and slot changes. U-Boot's own fastboot mode only acknowledges `set_active` without changing the slot, and is not a replacement for the bootloader's flashing interface.

```sh
fastboot devices
```

Confirm the partition labels and sizes first. The default EFI image is a 257 MiB FAT32 filesystem with 4096-byte sectors; it must fit completely in the ESP. Fastboot does not resize the FAT filesystem:

```sh
fastboot getvar partition-size:esp
```

If your ESP is smaller than the default image, rebuild the image with `UEFISIZE=<MiB>` (no larger than the partition size). Do not truncate a FAT image to make it fit. If the ESP is larger, flashing the image leaves unused space at the end; the device's GPT is unchanged.

Flash the three images:

```sh
fastboot flash esp <version>.efi.img
fastboot flash linux <version>.rootfs.img
fastboot flash boot_b <version>.u-boot.img
fastboot set_active b
fastboot reboot
```

To use slot A instead, flash `boot_a` and run `fastboot set_active a`. If your partition labels differ from `esp` and `linux`, substitute the labels shown by your GPT.

Notes:

- `fastboot erase dtbo_b` is not required in the new flow. The unified U-Boot detects the panel from ABL bootargs and Stubble selects the matching BOE/CSOT DTB embedded in the kernel.
- Flash only the three individual partition images above. Keeping the existing GPT avoids overwriting unrelated Android partitions.
- Kernel and device-tree updates later do not rewrite the boot partition.

## Post-installation

### First login

The image supports GUI first login. After the first boot, you can complete the initial setup directly on the tablet's touchscreen: follow the on-screen wizard to create your user and set the password.

If you prefer to initialize over SSH, connect the USB-C port to a computer. The USB gadget network provides:

ssh root@172.16.42.1

The default user and password are `root`/`1234`; you will create a new user and set a new password at first login.

Changing the rootfs password does not change the recovery password, which is always `1234`.

### Check the A/B slot

The current slot is passed dynamically on every boot:

```text
ABL current slot → U-Boot SMBIOS type 128 → GRUB → slot_suffix → qbootctl
```

There is no `abl_boot_partition_label` setting in `/boot/armbianEnv.txt` and no `dpkg-reconfigure linux-image-...` step. Do not add a static `slot_suffix` to the kernel command line.

Check that the kernel received exactly one matching slot suffix:

```sh
cat /proc/cmdline
sudo qbootctl
systemctl status qbootctl.service
```

`qbootctl.service` runs `qbootctl -m` and marks the currently booted slot successful. `sudo qbootctl` should show both slots and their flags; the active slot should have `Active`, `Successful` and `Bootable` set to 1.

If the slot suffix is wrong, check the U-Boot startup log for the detected ABL slot and make sure the tablet actually booted through the U-Boot flow. To switch the next active slot, use the original bootloader's fastboot (`fastboot set_active a` or `b`), or `qbootctl` from Linux. U-Boot's inherited fastboot `set_active` only acknowledges the request and does not switch the slot.

Kernel and initramfs files stay in the rootfs `/boot`. Each Stubble kernel embeds matching BOE and CSOT device trees; GRUB keeps versioned kernel/initramfs pairs for rollback. Updating a kernel or DTB does not write to `boot_a` or `boot_b`.

### Built-in recovery

U-Boot tries in order:

1. USB EFI.
2. EFI boot manager (GRUB on the UFS ESP).
3. If those attempts return, the built-in recovery from the ABL ramdisk (when started with `fastboot boot`) or from the booted slot's bundled recovery ramdisk.

Recovery is not a menu entry; it is the last fallback in the boot order, started only after the earlier boot attempts fail or return.

The recovery is an independent initramfs snapshot. It never mounts the rootfs or runs `switch_root` automatically. Kernel upgrades and rootfs password changes do not update the recovery snapshot; rebuild the full image and reinstall U-Boot to refresh it.

Connect over USB and log in:

```sh
ssh root@172.16.42.1
```

Password: `1234`. The host receives `172.16.42.2` via DHCP on the USB NCM interface. Recovery includes `parted`, `sfdisk`, `blkid`, `lsblk`, FAT/ext4 formatting and filesystem checking tools. Partitioning and formatting remain manual.

### Updating U-Boot

Kernel and userspace upgrades only update the rootfs. U-Boot in the Android boot partition stays fixed until you update it explicitly.

On the running tablet, preview and install the installed unified U-Boot image (with the installed recovery payload bundled in):

```sh
sudo elish-install-uboot --dry-run
sudo elish-install-uboot
```

The installer validates the Android boot image, payload checksum and Elish device tree, reads exactly one `slot_suffix=_a` or `slot_suffix=_b` from `/proc/cmdline`, writes only the matching UFS `boot_a` or `boot_b` partition, and verifies the written bytes. Back up the selected boot partition before flashing. You can also flash a new `<version>.u-boot.img` directly with the bootloader fastboot.

The `armbian-elish-recovery` package installed by the image build provides the recovery UKI. The build option `FORCE_UBOOT_UPDATE=yes` enables flashing during U-Boot package upgrades; by default package installation only installs files. A failed flash fails package configuration. Building only `./compile.sh uboot BOARD=xiaomi-elish BRANCH=edge` produces just the loader; use a full image build to generate the recovery snapshot.

### Chromium hardware accelerated video decoding

Use the distribution's Chromium package. No manual udev rules and no old Ubuntu jammy/noble Chromium PPA are needed.

New Chromium defaults to VAAPI decoding. Add the flag below to switch to the V4L2 decoder:

```sh
chromium --enable-features=PreferV4L2VideoAcceleration
```

Open `chrome://gpu` and check **Video Acceleration Information**: h264, vp8, vp9 and hevc should be listed as supported.

## Notes

- Supported full-image releases are Debian trixie, forky or sid, or Ubuntu resolute. The previous Ubuntu noble PPA and `hexagonrpc` package are gone; the image uses the distribution's `hexagonrpcd`. `unudhcpd` still comes from the Armbian repository.
- Elish has no serial console. Use the USB gadget network, SSH and the built-in recovery for debugging.
- USB host/device role switching is automatic. No manual `usbgadget-rndis.service` stop or debugfs role write is needed, and USB flash drives are recognized after plugging in.
- The unified U-Boot image supports both BOE and CSOT panels. The boot log should print `ELISH panel: source=ABL-bootargs; detected=BOE` or `detected=CSOT`. Unknown detection falls back to the CSOT default, so verify panel detection on BOE tablets.
- The EFI image uses 4096-byte FAT sectors and the rootfs image uses 4096-byte ext4 blocks, matching the UFS logical sector size. Exporting preserves the filesystem UUIDs, and GRUB locates `/boot/grub` by the rootfs filesystem UUID.
- Building a complete image yourself uses `./compile.sh build BOARD=xiaomi-elish BRANCH=edge` with a supported release such as `RELEASE=trixie`; the build produces the three partition images in `output/images`.
