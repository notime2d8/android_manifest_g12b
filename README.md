# Android 17 (LineageOS 24) for Amlogic G12B handhelds: manifest

Downloads everything needed to build for the Powkiddy RGB10 Max 3 Pro and the
Hardkernel ODROID-GO Ultra (not tested on hardware). Every LineageOS project is
pinned to the revision the patches were made for.

## You need

- The usual LineageOS build packages, `repo` and `git-lfs`
- An aarch64 GCC for U-Boot. On Ubuntu or Debian:
  `sudo apt install gcc-aarch64-linux-gnu`
- About 48 GB of RAM and swap together
- Several hundred GB of free disk space

## Download and build

```bash
mkdir g12b && cd g12b
repo init -u https://github.com/notime2d8/android_manifest_g12b -b lineage-24.0 --git-lfs
repo sync -c -j8
./build.sh                 # RGB10 Max 3 Pro
./build.sh -d goultra      # ODROID-GO Ultra
```

`build.sh` also downloads the kernel and U-Boot, applies all patches and makes
the eMMC image. The results are in `Image/`, with install notes in
`build_info.txt`.

No apps are included. To preinstall your own, see
`device/amlogic/common/preinstall/README.md`.

Don't use `./build.sh -L` unless you want to move to a newer kernel: it leaves
the pinned kernel commit, and patches may stop applying.
