# crDroid Android 17 for Dash

Use the crDroid manifest at `868b783bf2cc15f57a540104d3b436cc3fc36796` and the `crdroid-android-17` branch of these local manifests. Start in an empty Android source directory on Linux with Git LFS and the current Android repo launcher installed.

```sh
repo init -u https://github.com/crdroidandroid/android.git \
    -b 868b783bf2cc15f57a540104d3b436cc3fc36796 --git-lfs
git clone --branch crdroid-android-17 --single-branch \
    https://github.com/Cursed007/android_local_manifests.git .repo/local_manifests
repo sync -c
source build/envsetup.sh
breakfast dash user
m bacon
```

The device tree owns Dash overlays, hardware configuration, and recovery packaging. The manifest selects the Wi-Fi, Settings, Soong, Lineage SDK, Bluetooth, and media framework forks by commit. Each fork carries its changes as regular commits on `crdroid-android-17`.

[Initial release and checksums](releases/crdroid/2026-12-05/README.md)
