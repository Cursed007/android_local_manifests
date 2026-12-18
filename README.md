# crDroid for POCO X8 Pro Max (dash)

Android 17 · Vanilla · Unofficial

[13.2 · 18 December 2026](releases/crdroid/2026-12-18/README.md) · [13.1 · 5 December 2026](releases/crdroid/2026-12-05/README.md)

## Build the December 18 source

Start in an empty Android build directory on Linux with Git LFS and Android repo. Use the pinned manifest for the release. It includes the Dash projects.

```sh
repo init -u https://github.com/Cursed007/android_local_manifests.git \
    -b refs/tags/crdroid-13.2-dash-20261218 -m releases/crdroid/2026-12-18/pinned.xml --git-lfs
repo sync -c
source build/envsetup.sh
breakfast dash user
m bacon
```

The vendor project comes from oss-dash. Android repo copies [two tracked configuration files](https://github.com/Cursed007/android_vendor_xiaomi_dash_config/tree/ef47ef694c4b449a5d99568fed7406995b87002e) into it. Check the vendor files after syncing. See the [release record](releases/crdroid/2026-12-18/README.md) for the expected tree and signing scope.

## Follow the Android 17 development line

Use this in a separate empty directory to follow the base ROM and our local manifest. Branches can move.

```sh
repo init -u https://github.com/crdroidandroid/android.git -b 17.0 --git-lfs
git clone --branch crdroid-android-17 --single-branch \
    https://github.com/Cursed007/android_local_manifests.git .repo/local_manifests
repo sync -c
```

Keep the pinned and development checkouts separate. Use only one manifest method in each directory.
