# crDroid 13.2 for dash · 18 December 2026

POCO X8 Pro Max India · Android 17 · Vanilla · Unofficial · signed user build `1797491623` · 1 December security update

[ROM and matching images](https://dashrom.dessertpalette.com/crdroid/2026-12-18/) · [SHA-256 checksums](SHA256SUMS) · [Pinned manifest](pinned.xml) · [Build instructions](../../../README.md)

## Changes

- Face unlock, fingerprint retries, auto brightness and shade blur
- Smart charging, wired power sharing and charging mode handling
- Microphone, speaker and call controls in Dash Parts
- Bluetooth audio, Wi-Fi coexistence and hotspot band selection

## Source layout

The crDroid base was `83460f112e25eb982e39b69898d0b3c8ba49b708`. The pinned manifest preserves the 1,295 original projects and adds a small configuration repository. Eight custom source heads match the build directly. The six shared forks use the `crdroid-android-17-13.2` branch to preserve earlier histories.

| Checkout | Source |
| --- | --- |
| `build/soong` | [58bc9e3b86fd](https://github.com/Cursed007/android_build_soong/tree/58bc9e3b86fdc149449b42c129115bbd8634fde7) |
| `frameworks/av` | [ed3905a8ac8f](https://github.com/Cursed007/android_frameworks_av/tree/ed3905a8ac8f0bdb0dd6f2f9a01588a160dffbff) |
| `lineage-sdk` | [d5f358aafec5](https://github.com/Cursed007/android_lineage-sdk/tree/d5f358aafec5d1ef86d94f741fab50e3e72d7eab) |
| `packages/apps/Settings` | [d394f7ce015e](https://github.com/Cursed007/android_packages_apps_Settings/tree/d394f7ce015e04e586fc90d6eea6d26935d447dc) |
| `packages/modules/Bluetooth` | [646868162d53](https://github.com/Cursed007/android_packages_modules_Bluetooth/tree/646868162d53ae30e39fa20fb402465c70cbb447) |
| `packages/modules/Wifi` | [f33b09007e5f](https://github.com/Cursed007/android_packages_modules_Wifi/tree/f33b09007e5f4369a6046e652485bb9bae9c4a28) |
| `device/xiaomi/dash` | [d8abf3e00edb](https://github.com/Cursed007/android_device_xiaomi_dash/tree/d8abf3e00edb4a3e99c48fd5ea2f36039502818d) |
| `kernel/platform/kernel-6.6/kernel_device_modules-6.6` | [3ebb8a2ca1aa](https://github.com/Cursed007/android_kernel_device_modules/tree/3ebb8a2ca1aa44f140d55c8485d92258b6f7ba12) |
| `vendor/xiaomi/dash` | [oss-dash base](https://gitlab.com/oss-dash/proprietary_vendor_xiaomi_dash/-/tree/40baa7101d3b48911574c59c495fc5065f2b98d6) |
| `vendor/xiaomi/dash-config` | [Display and WLAN configs](https://github.com/Cursed007/android_vendor_xiaomi_dash_config/tree/ef47ef694c4b449a5d99568fed7406995b87002e) |

The original vendor commit `93dca63099c7eac23aee57c221253c652236ae83` was local to the build. Two copyfile entries in the public manifest reproduce its tracked contents. Expect only the display XML and wifi.cfg to differ in the vendor checkout. From the build root, check both files with

```sh
cmp vendor/xiaomi/dash-config/proprietary/vendor/etc/displayconfig/display_id_4627039422300187648.xml vendor/xiaomi/dash/proprietary/vendor/etc/displayconfig/display_id_4627039422300187648.xml
cmp vendor/xiaomi/dash-config/proprietary/vendor/firmware/wifi.cfg vendor/xiaomi/dash/proprietary/vendor/firmware/wifi.cfg
```

The expected vendor Git tree is `eae23f0161bd1caaaef7d22edcc8f83a754457f5`. The bootloader firmware base is Global OS3.0.304.0.WPLMIXM. The ZIP contains a preloader. Keep the bootloader unlocked, back up your data and NV/IMEI partitions, and use only matching images. China HyperOS 4 compatibility remains unverified.

Release signing keys and build-host configuration stay private. Independent builds require your own keys. Thanks to oss-dash, oss-dash-kernel, crDroid, LineageOS and the contributors credited in the individual commits.
