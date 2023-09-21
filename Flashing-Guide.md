# Pre-installation
## Check which panel you are using
You have to check kernel cmdline of your device.

You can see it from adb root shell or recovery shell by command `cat /proc/cmdline`.

`msm_drm.dsi_display0=qcom,mdss_dsi_k81_42_02_0a_dual_cphy_video` is CSOT panel.

`msm_drm.dsi_display0=qcom,mdss_dsi_k81_35_02_0b_dual_cphy_video` is BOE panel.
## Partition the UFS
**This procedure will wipe all your Android data!!!**

We are going to resize `userdata` partition of android and create two partitions for our armbian installation.

You need to boot into a recovery, I recommend [Orange Fox Recovery Project](https://github.com/ymdzq/OFRP-device_xiaomi_elish/releases). You will also need [parted](https://renegade-project.tech/tools/parted.7z).

You need to decompress the 7z archive to get the files, like parted.7z -> parted.

Then push the tools to your device and enter ADB shell:
```
adb push parted /cache/
adb shell "chmod 755 /cache/parted /cache/gdisk"
adb shell
```

After entering ADB shell:
```
cd /cache
./parted /dev/block/sda
```

Print the current partition table:
```
(parted) print
```

Then you will see your current partition table with userdata being the last partition.

Below is an example of output:
```
.........
Number  Start    End      Size     File system   Name       Flags
.........
34      2048MB   122GB    120GB    ext4          userdata
```

Now let’s continue partitioning:

Here the size of `userdata` can be decided by yourself. In this guide we take 30G as the example.
```
(parted) resizepart 34
# 34 is the partition number for userdata
End? [122GB]? 32GB
```
32GB is the End value for the new userdata partition.

Since the starting point for userdata is 2048MB = 2GB, the new size would be 32G - 2G = 30G.

Then create the linux and esp partitions:
```
# esp partition for booting
(parted) mkpart esp fat32 32GB 32.5GB
# set the esp partition as `EFI system partition type`
(parted) set 35 esp on
# partition for installing Linux
(parted) mkpart linux ext4 32.5GB 100%
```

Exit the parted tool finally.
```
(parted) quit
```

Now `userdata` resizing is done. After reboot to android you will get into a emergency mode, you will have to wipe the data to boot into android with resized `userdata` partition.
# Installation
## Flash images
Get into fastboot mode.

First erase `dtbo_b`:
```
fastboot erase dtbo_b
```

Then flash esp and rootfs partition:
```
fastboot flash esp Armbian_23.08.0-trunk_Xiaomi-elish_jammy_sm8250_6.4.0-rc2_gnome_desktop-esp.img
fastboot flash linux Armbian_23.08.0-trunk_Xiaomi-elish_jammy_sm8250_6.4.0-rc2_gnome_desktop-rootfs.img
```

Flash boe kernel image if you have `BOE` panel:
```
fastboot flash boot_b armbian-kernel-boe.img
```

Flash boe kernel image if you have `CSOT` panel:
```
fastboot flash boot_b armbian-kernel-csot.img
```

Set B slot active to boot linux:
```
fastboot set_active b
```
# Post-installation
## First login
After booting into armbian, you can ssh into the system from usb gadget network:
```
ssh root@172.16.41.1
```

Default user and password is `root/1234`, you will set new user and password at first login.

## LightDM autologin
Create file `/etc/lightdm/lightdm.conf.d/12-autologin.conf` with the following lines:
```
[Seat:*]
autologin-user=your_username
user-session=gnome-wayland
```
`your_username` is the name of user you created.