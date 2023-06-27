## Preparation
- Need to download gcc-arm-8.3-2019.03-x86_64-aarch64-linux-gnu, or different platform target of yours.
    - https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-a/downloads/8-3-2019-03
- Extract gcc-arm-8.3 to somewhere like `/opt/crossplatform`.
- Appends where your gcc-arm-8.3 extracted on `.zshrc`, or `.bashrc`.
    - `export PATH=$(PATH):$(PATH_WHERE_YOUR_EXTRACTED_GCC_ARM83)`.
- Reload config,
    - `source $(ZSHRC or BASHRC or ..)`.

## Ubuntu 22 don't need prebuilt ubuntu live build packages
- rock960linux repository has out-of-date packages.
- Recommend to use latest tools for build u-boot, kernel, and rootfs.
- Install these deb packages through apt or apt-get if you don't have yet.
    - dtc = `device-tree-compiler`.
    - python = `python3 or 2`, `python-is-python3`.
    - ssl = `libdev-ssl`.
    - ncurses = `libncurses-dev`.
    - elf = `libelf-dev`.
    - mmd = `mtools` of `floppyd`.
    - livebuild = `live-build` (Ubuntu live build service)
    - sha1sum = `sha1cssum`
    - root permissions = `fakeroot`

## Error case

### live-build failure
- reasone is some latest live-build has excluded some parameters.
```
lb_config --apt-indices false --apt-recommends false --apt-secure false --architectures arm64 --archive-areas main contrib non-free --backports false --binary-filesystem ext4 --binary-images tar --bootappend-live hostname=linaro-alip username=linaro --bootstrap-qemu-arch arm64 --bootstrap-qemu-static /usr/bin/qemu-aarch64-static --cache false --chroot-filesystem none --compression gzip --debootstrap-options --variant=minbase --include=apt-transport-https,gnupg --distribution buster --gzip-options -9 --rsyncable --iso-publisher Linaro; http://www.linaro.org/; linaro-dev@lists.linaro.org --iso-volume Linaro Buster $(date +%Y%m%d-%H:%M) --linux-flavours none --linux-packages none --mode debian --security true --system normal --updates true
```
- Solve,
- remove these parameters in config.
    1. `--debootstrap-options`
    1. `--variant=minbase`
    1. `--include=apt-transport-https,gnupg`
    1. `--updates`

