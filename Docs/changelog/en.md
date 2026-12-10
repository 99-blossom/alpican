## 5.0 (Latest)

* **Docs**:
  - Moved **GPU** from **Broken** to **Experimental**

* **Installation**:
  - Added `dandelion`, `angelica`, `angelicain`, `cattail` to **`TARGETS=`**
  - Added an `install.bat` script for Windows
  - You now **need** to place the **stock** `boot.img` as `boot-stock.img`

* **Kernel**:
  - Fixed **UAF** in `l2cap_sock_cleanup_listen()` vs `l2cap_conn_del()` ([8db5bd1](https://github.com/99-blossom/kernel_xiaomi_blossom_gnulinux/commit/8db5bd1aefe627cc50b95135dec2be0d029e82fd))
  - Fixed fanout **UAF** in `packet_release()` via `NETDEV_UP` race ([ea503a2](https://github.com/99-blossom/kernel_xiaomi_blossom_gnulinux/commit/ea503a222a3d7da656983d912796844301706e67))
  - Fixed the **GhostLock** ([CVE-2026-43499](https://nvd.nist.gov/vuln/detail/cve-2026-43499)) vulnerability ([e596b1b](https://github.com/99-blossom/kernel_xiaomi_blossom_linux/commit/e596b1b0c09b425a45bd403088a5e0039b2e05ef))
  - Fixed high load average (~10)
  - Disabled unused `LOGO_LINUX_MONO` and `LOGO_LINUX_VGA16` in `defconfig` (however, `LOGO_LINUX_CLUT224` is still on)
  - Changed cmdline (`loglevel=0` **→** `loglevel=2`)
  - Changed localversion (`-gnulinux-unified` **→** `-linux-unified`)
  - Added and enabled **SGM41513** charger support

* **rootfs**:
  - Upgraded to **Alpine 3.25.0**
  - `curl`, `e2fsprogs` and `e2fsprogs-extra` are now bundled by default
  - Added `/etc/alpican-release` to make it easier to identify the version running on the device
  - Added the `alpican-check-updates` script for checking the latest and installed versions
  - Removed `/agetty.ttyGS0`, which was created by accident
  - `loopback` starts at boot ([#5](https://github.com/99-blossom/alpican/issues/5))

* **initramfs**:
  - Fixed the serial shell

## 4.1
* **initramfs**:
  - Fixed a typo in stream redirection (`2>&0` replaced with `2>&1`) for proper error logging in the emergency shell over ACM,
  - Dynamic device parsing from `androidboot.hwname=`, replacing the hardcoded **Redmi 9C NFC**,
* **install.sh**: 
  - Added an option to skip flashing `logo.bin`,
* **rootfs**: 
  - Fixed `sshd` status display overlapping `agetty`,
* **Misc**:
  - Switched from Google Drive to [GitHub Releases](https://github.com/99-blossom/alpican/releases) for hosting release files

## 4.0
* **Kernel**:
  - Added `systemd` support (enabled `FHANDLE`, `AUTOFS`, `AUDIT`, `CRYPTO_USER_API_HASH`, `CRYPTO_HMAC`),
  - Stripped unused initramfs decompressors (`LZ4`, `LZO`, `bzip2`, `LZMA`, `XZ`, `zstd`),
  - Disabled `CONFIG_DEBUG_INFO`,
  - Removed the `-st8` version suffix,
  - Removed the `logo.nologo` parameter from **cmdline**,
  - Removed the `buildvariant=userdebug` parameter from cmdline,
  - Removed a duplicate call to `info->fbops->fb_imageblit(info, image);` in `bitblit.c`,
  - Replaced `dbg_fb_*` **debug** functions with `cfb_fillrect` and `cfb_imageblit`
* **rootfs**:
  - Fixed a WiFi startup race condition (merged `mtk-wifi` and `wmt-pyloader` services),
  - Added the **`vibro`** command to `twc`,
* **USB Gadget**: Device serial number is now written to the configuration,
* **initramfs**:
  - Added ACM serial console initialization status output during boot,
  - Added dynamic parsing of the root partition from `cmdline` parameters (selecting the last `root=` parameter specified, ignoring `root=/dev/ram*` parameters and displaying a warning) instead of hardcoding `/dev/mmcblk0p41`,
  - Increased root device timeout (`root_timeout`) from 15 to 25 seconds.
* **install.sh**:
  - Refactored user interaction (UX improvements),
  - Added `--skip-device-verification` flag,
  - `fastboot reboot bootloader` is now executed before `oem cdms`, without which `oem cdms` would not work.

## 3.0
* **install.sh**: 
  - Added LK image selection (`lk_blossom_R.img` / `oem-cdms-logo-lk.img`),
  - Refactored user interaction (UX improvements),
* **initramfs**:
  - Improved error handling,
  - Fixed a root device race condition,
  - Upgraded BusyBox to v1.36.1 (static aarch64),
* **USB Gadget**: Configured USB `ConfigFS` with ACM serial console function in initramfs and rootfs for emergency debugging, etc. (115200),
* **Battery**: Fixed charging status and battery level percentage display (switched to kernel-side hardware Coulomb counter and corrected voltage scaling),
* **fbcon**: Fixed cursor visibility (`cur 2`),
* **Dynamic AIK build**: `boot.img` size now scales with kernel and initramfs, making `fastboot flash` up to 4× faster,
* **Utility rename**: `tc` **→** `twc` to avoid a conflict with Linux Traffic Control,
* **vbmeta**: Switched to an empty `vbmeta.img` instead of stock MIUI 12.5 `vbmeta.img`,

## 2.0
* Kernel upgrade (`4.19.275-angentoo-kyae` **→** `4.19.325-st8-gnulinux-unified`),
* Touchscreen fixes (integrated firmware binaries into `initramfs /lib/firmware`),
* New `tc` utility (flashlight control, LCD brightness control, etc.),
* `btop` is now bundled by default,
* `ssh` (`openssh`) is now bundled by default (PermitRootLogin yes),
* Fixed a typo in `initramfs`,

## 1.0
* Initial build.