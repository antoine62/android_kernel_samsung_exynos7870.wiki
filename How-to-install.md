**Do a nandroid backup and backup your data! I'n not responsable for bricked devices!!!**

0. Install valera [treble port](https://forum.xda-developers.com/galaxy-tab-a/development/project-treble-20190401-t3917465) (install the custom twrp and the zip).

1. Download [the lastest ubuntu touch gsi zip](https://build.lolinet.com/file/halium/GSI/), [the halium ramdisk](https://build.lolinet.com/file/halium/GSI/tools/halium-ramdisk.zip), [the apparmor enabler zip](https://build.lolinet.com/file/halium/GSI/tools/apparmor_enabler.zip), the udev rules and the boot image for your device from [the release section](https://github.com/antoine62/android_kernel_samsung_exynos7870/releases)

Then, do this (taken from the ubports gsi port guide)


    2.FORMAT data in custom recovery(TWRP recommended)
    3. Flash halium-boot.img of your device
    4. Flash GSI zip



    5. Flash halium ramdisk zip
    6. Flash apparmor enabler (optional but recommended)




6. Copy the udev rules to /etc/udev/rules.d/ :

    6.1. Boot in twrp
    On your computer, do this:
    adb shell mkdir /a
    adb shell mount /data/rootfs.img /a
    adb push /path/to/ubports.rules /a/etc/udev/rules.d/

Or:
    6.1. Boot in twrp
    6.2. Open the terminal and run this:
    mkdir /a
    mount /data/rootfs.img /a
    cp /path/to/ubports.rules /a/etc/udev/rules.d/

Or:
Wait for the zip that will do this for you.

7. Reboot, enjoy ubuntu touch!