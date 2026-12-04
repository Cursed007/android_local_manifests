# crDroid Android 17 for Dash

Use the crDroid manifest at `868b783bf2cc15f57a540104d3b436cc3fc36796` and the `crdroid-android-17` branch of these local manifests. Start in an empty Android source directory on Linux with Git LFS and the current Android repo launcher installed.

```sh
repo init -u https://github.com/crdroidandroid/android.git \
    -b 868b783bf2cc15f57a540104d3b436cc3fc36796 --git-lfs
git clone --branch crdroid-android-17 --single-branch \
    https://github.com/Cursed007/android_local_manifests.git .repo/local_manifests
repo sync -c
python3 device/xiaomi/dash/rom-integration/select_components.py \
    --build . --state ../dash-user-components --variant user --in-place --verify-only
```

Remove `--verify-only` to build. The in-place selector uses Python 3.11 or newer and Git. It runs on ServerHive without mount namespaces. For a clean build, set OUT_DIR to an empty directory. The device tree supplies the crDroid component revisions and the three text changes for the pinned vendor tree. See `device/xiaomi/dash/rom-integration/README.md` for details.
