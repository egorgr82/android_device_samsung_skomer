
# LineageOS 14.1 (Android 7.1.2) for Samsung Galaxy Xcover 2 (GT-S7710, skomer)

Unofficial device tree for the Galaxy Xcover 2 (ST-Ericsson U8500 / montblanc, kernel 3.0.31).
Based on the Galaxy S3 Mini (GT-I8190, golden) (and Galaxy Ace 2 / codina) tree. The whole system runs with SELinux in permissive mode.

## Status
Tested on two GT-S7710 units.

Working: display, brightness, sensors, Wi-Fi, Wi-Fi hotspot, Bluetooth, audio, camera,
video recording, mobile data, adoptable storage on the SD card, sleep/wake,
hardware H.264 decoding (works, but with issues, see below).

Known issues:
- Hardware H.264 decoding: 720p in NewPipe flickers green and shows jerky/repeated
  frames. 480p and lower play fine.
- Telegram video messages recording (round videos) do not work.
- Screen recording does not work (this includes scrcpy). SurfaceFlinger stalls
  when the recorder starts; most likely a problem with the closed-source
  gralloc/hwcomposer blobs. Not solved.
- Miracast does not work.
- LiveDisplay is off by default. If you turn it on and the color temperature is
  not 6500K (night mode, or auto mode in the evening), the UI gets janky.
- Mobile network: one tested unit registers on no network ("emergency calls only")
  although it works on stock. Another unit had no network/IMEI until stock
  firmware S7710XXAMB6 was flashed first.

## Repositories
Add this to `.repo/local_manifests/skomer.xml` and run `repo sync`:

    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>
      <project name="LineageOS/android_external_stlport" path="external/stlport" remote="github" revision="cm-14.1" />
      <project name="3liteking148/android_hardware_u8500" path="hardware/u8500" remote="github" revision="cm-14.1" />
      <project name="egorgr82/android_device_samsung_skomer" path="device/samsung/skomer" remote="github" revision="lineage-14.1" />
      <project name="egorgr82/kernel_samsung_skomer" path="kernel/samsung/skomer" remote="github" revision="lineage-14.1" />
      <project name="egorgr82/android_vendor_samsung_skomer" path="vendor/samsung/skomer" remote="github" revision="lineage-14.1" />
    </manifest>

## Building
Apply the platform patches once on a clean, freshly synced tree:

    cd device/samsung/skomer/patches
    ./patch.sh      # choose "a" (Lineage)

Then: `source build/envsetup.sh && lunch lineage_skomer-userdebug && make bacon`

## Installation
1. If your modem/IMEI do not work, flash stock firmware first (e.g. S7710XXAMB6).
2. Back up efs and modemfs.
3. In TWRP: wipe data/cache, install the zip (about 3-4 minutes), reboot.
Custom TWRP 3.1.1 build can read an adopted SD card, but keep backups on internal storage.

## Notable workarounds (kernel 3.0.31 vs Android 7.1)
Kernel (branch `lineage-14.1`): SELinux enabled (policy version 26 is the maximum), `xt_owner`, `IDLETIMER`, UID range support in `fib_rules` (needed by netd 7.1).
- `system/sepolicy`: `allowxperm`/`neverallowxperm` rules removed (policy v26 cannot contain ioctl xperms).
- `system/core/init`: permissive by default (the Samsung bootloader drops the boot.img cmdline), `restorecon("/init")` failure is not fatal (ramfs without xattr), default `ro.hardware=samsungskomer`.
- `vendor/cm` `kernel.mk`: kernel modules are installed from a flat modules directory.
- `system/netd`: the kernel has no `ip6t_rpfilter` (added in 3.3). Android 7.1 netd treats a failed rpfilter rule as fatal, so hotspot NAT fails. The patch makes that failure non-fatal; IPv6 reverse-path filtering for tethered clients is not applied.
- `system/vold`: e2fsck exit code 8 ("device busy") is treated as a pass for adoptable storage and the volume is mounted without fsck. Temporary workaround.
- `frameworks/av` `OMXNodeInstance`: the `b/62948670` check in `useGraphicBuffer` is skipped. It is needed for the ST hardware H.264 decoder, but it disables that part of an Android security fix.
- RIL: `libril.so` is built from `hardware/ril` instead of using the old blob.
- Wi-Fi: the `bcmdhd_*.bin_b2` firmware files are also copied to the unsuffixed names.
- `system/core` patch `system-core_W4` is disabled (does not apply on cm-14.1).

## Credits
Meticulus (golden/codina device, kernel and vendor trees), 3liteking148 (LineageOS 14.1 for golden/janice),
flxo, VanirAOSP, Epirex, LineageOS / CyanogenMod. 
