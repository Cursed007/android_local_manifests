# crDroid for POCO X8 Pro Max (dash)

## Android 17 · HyperOS 4 source preview

The public source manifest targets Global OS4.0.2.0.XPLMIXM and the Dash OSS 6.6.163 kernel. It uses the December crDroid 13.2 platform as a baseline. This is a development snapshot. It has no January security update or installable release.

| Android project | Source revision |
| --- | --- |
| `device/xiaomi/dash` | [fb2321006291](https://github.com/Cursed007/android_device_xiaomi_dash/commit/fb2321006291d7efe575b7600ffe42cc27131f82) |
| `device/xiaomi/dash-miuicamera` | [b576846d93d9](https://github.com/Cursed007/android_device_xiaomi_dash-miuicamera/commit/b576846d93d97be468cf60fd85e3714b71012862) |
| `kernel/platform/kernel-6.6/kernel_device_modules-6.6` | [d2fb95645a25](https://github.com/Cursed007/android_kernel_device_modules/commit/d2fb95645a25d9498d4634a9e44cb3dd24691144) |
| `system/memory/libdmabufheap` | [df56adf5e967](https://github.com/Cursed007/android_system_memory_libdmabufheap/commit/df56adf5e967d21592e308082a0aa132642a8f29) |
| `vendor/xiaomi/dash-config` | [a1934a845df1](https://github.com/Cursed007/android_vendor_xiaomi_dash_config/commit/a1934a845df15a8146943b5dbe500fa351cf2aae) |

To inspect the pinned source in an empty directory, use Android repo and Git LFS.

```sh
repo init -u https://github.com/Cursed007/android_local_manifests.git -b crdroid-android-17 -m development/hos4-global-source/pinned.xml --git-lfs
repo sync -c
```

The 1,294-project snapshot excludes the proprietary device and camera vendor directories. A build requires matching vendor inputs extracted separately from the same Global OS4 base. Follow the [device extraction guide](https://github.com/Cursed007/android_device_xiaomi_dash/blob/crdroid-android-17/HYPEROS4.md) and [camera source](https://github.com/Cursed007/android_device_xiaomi_dash-miuicamera/tree/crdroid-android-17). Keep the 19 firmware images together. Do not mix the older R16 vendor files with this manifest. The HOS4 configuration avoids the two former WLAN and display copyfile overrides.

The source changes cover radio defaults, FrameMaster registration, touch behavior in sleep, MT6991 DSP and capture routing, camera integration and legacy allocator compatibility. Hardware validation and release upgrade testing remain open.

## Published builds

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
