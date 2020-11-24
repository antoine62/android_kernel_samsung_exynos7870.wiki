**Do a nandroid backup and backup your data! I'n not responsable for bricked devices!!!**

Install valera [treble port](https://forum.xda-developers.com/galaxy-tab-a/development/project-treble-20190401-t3917465) (install the custom twrp and the zip).

Download [the lastest ubuntu touch gsi zip](https://build.lolinet.com/file/halium/GSI/), [the halium ramdisk](https://build.lolinet.com/file/halium/GSI/tools/halium-ramdisk.zip), [the apparmor enabler zip](https://build.lolinet.com/file/halium/GSI/tools/apparmor_enabler.zip), the udev rules and the boot image for your device from [the release section](https://github.com/antoine62/android_kernel_samsung_exynos7870/releases)

Then, do this (taken from the ubports gsi port guide)


    FORMAT data in custom recovery(TWRP recommended)
    Flash halium-boot.img of your device
    Flash GSI zip


If you only do this, it wont boot:


    Flash halium ramdisk zip
    Flash apparmor enabler (optional but recommended)




Copy the udev rules to /etc/udev/rules.d/ :

    Boot in twrp
    On your computer, do this:
    adb shell mkdir /a
    adb shell mount /data/rootfs.img /a
    adb push /path/to/ubports.rules /a/etc/udev/rules.d/

Or, open the twrp terminal, and run

    mkdir /a
    mount /data/rootfs.img /a
    cp /path/to/ubports.rules /a/etc    /udev/rules.d/

Or:
Wait for the zip that will do this for you.

Reboot, enjoy ubuntu touch!