# Pong vendor blobs: where they come from and how to update them

## 1. Where everything comes from

The starting point is **redducc's 6.12 vendor tree**,
[redducc-stuff/android_vendor_nothing_phone2](https://github.com/redducc-stuff/android_vendor_nothing_phone2)
(branch `waipio66`, commit `e4e51f8`). It boots his CLO-based 6.12 ROM
(PenguinOS). We used his blob list, re-extracted it with the LineageOS tools, and
then changed parts of it so it works on LineageOS.

The table below is the full map. In `proprietary-files.txt` in the device tree,
every section that doesn't come from Pong stock says where it comes from in its
`#` header line.

| Source | Version / build | What is taken from it |
|---|---|---|
| **Nothing Phone (2), Pong** (stock) | `V4.1-260818-1726` (B4.1) | **Default for everything** not listed below: camera, audio configs and ACDB, fingerprint, vibrator, NFC, charger, thermal, Dirac, EVA, Glyph/NTF, Keymint/QSEECOM, firmware, and so on |
| **Nothing Phone (3), Metroid** | `C5.0-260819-1642` | Modem and telephony: **RIL, IMS, Data, CNE, QMI, DPM, eMBMS, GNSS**, plus Diag, Gatekeeper, QSEECOM/SMC Invoke, Configstore, Powerstats, QCC, QESDK, Snapdragon services, Time Services, Widevine, WiFi Display, Bluetooth and CA Cert pieces |
| **Nothing Phone (3), Metroid** stock vendor image (from [spike0en/nothing_archive](https://github.com/spike0en/nothing_archive)) | `C5.0-260819-1642` | **Location core libraries** (`libgps.utils`, `libloc_core`, `liblocation_api`, ...), the same build as the GNSS blobs above |
| **Nothing Phone (3), Metroid** | `C5.0-260819-1642` | **IMS / QTI telephony system_ext apps**: `ims.apk`, `QtiTelephony.apk`, `qcrilmsgtunnel.apk`, `qcrilhook.jar` and their permission files (needed for VoLTE) |
| **Sony Xperia 10 VII, PDX257 "ELBE"** | `ELBE-1.1.0-REL-260522-1202` | **Adreno GPU**, ADSP/CDSP/SDSP and DSP service, audio libraries and models, Bluetooth, camera provider, display configs/HDR/postprocessing, c2audio seccomp |
| **Sony Xperia 10 VII, ELBE** (LineageOS 24.0 blobs, TheMuppets) | `lineage-24.0` | **Display SDM extension, colour and QoS libraries** (`libsdmextension`, `libqseed3`, `libsnapdragoncolor-*`, `libqdcm-*`, ...), `snapdragon_color_libs_config.xml`, plus `libpowercore`, `libqspm-mem-utils-vendor`, `vendor.qti.qspmhal-V1-ndk`, `vendor.qti.hardware.fm-V1-ndk` |
| **OSOM Ingot** | `UKQ1.240227.165` | **Sensors**: `sensors.qti`, `libssc`, `libsnsapi` (renamed `libsnsapi_v2`), `libsnsdiaglog`, `libsns_direct_channel_stub` |
| **PenguinOS** (redducc's ROM) | `celerity 20261025` | **Codec2 video HAL** (`vendor.qti.media.c2@1.0-service`, `libqcodec2_*`, `libvideotxr`, `qti.video.utils.videobufferlayout`), made for the 6.12 `msm_vidc` driver |
| Qualcomm CLO | `LA.VENDOR.13.2.6.r1-02200-KAILUA.0` | `msm_irqbalance` |

### Why each part comes from where it does

- **Modem, IMS, RIL, data (Nothing Phone (3)):** these are what redducc's tree
  uses on 6.12. The Pong's own stack is built for 5.10 and older interfaces.
- **IMS system_ext apps (Nothing Phone (3)):** the vendor IMS stack came from
  Metroid, but its system_ext half was missing. Without it no IMS service
  registered, so VoLTE-only SIMs (for example Jio) could not make or receive
  calls.
- **GNSS and location core (Nothing Phone (3)):** the Metroid GNSS blobs need
  the location core libraries they were built with. Pong's are too old, missing
  21 symbols. On AOSPA these are built from source, but LineageOS doesn't have
  that source. Both GNSS and location core must come from the **same** Metroid
  build.
- **Display (ELBE):** LineageOS' `hardware/qcom-caf/sm8450-6.6` display HAL is
  compatible with the ELBE blobs. The Pong stock SDM extension was built
  against the old HAL and crashes the display composer with
  `std::length_error`. Without the SDM extension, the composer rejects every
  frame and the phone sticks on the boot logo.
- **Display memory and QRTR clients (Pong stock):** `libmemutils`, `libvmmem`
  and `libqrtrclient` stay Pong stock. The ELBE `libmemutils` needs a newer
  `libvmmem` that ELBE doesn't ship.
- **Adreno, DSP, audio, Bluetooth, camera provider (ELBE):** these are what
  redducc's tree uses on 6.12.
- **Sensors (OSOM Ingot):** these work with the 6.12 sensor stack. The Pong
  stock sensors HAL (`sensors.ssc.so`) is still shipped for **tilt to wake**.
  Its libraries are renamed `-pong` (`libssc-pong.so` and so on) so they can
  sit beside Ingot's.
- **Codec2 video HAL (PenguinOS):** the only build made for the 6.12 kernel's
  unified `msm_vidc` driver. It gives hardware video (YouTube 4K, camera
  recording).
- **Kernel module loader (Pong stock):** `init.qti.kernel.rc`,
  `vendor_modprobe.sh` and `init.qti.kernel.sh` load the second-stage
  `vendor_dlkm` modules. Without them, QSEECOM, KeyMint and Wi-Fi never come
  up and the first boot hangs on the logo.
- **Libraries AOSPA builds from source (Pong stock or ELBE):** redducc's tree
  is AOSPA-based, and AOSPA builds some libraries itself
  (`hardware/qcom/gps`, `vendor/qcom/common`). LineageOS doesn't, so those
  libraries are taken as prebuilts here: `libmmosal_vendor`, `libsdm-color`,
  `libtinyxml2_1`, `vendor.qti.hardware.fm@1.0` from Pong, and the
  `vendor/qcom/common` ones from ELBE.

---

## 2. How this repo is generated

Never edit `Android.bp`, `Pong-vendor.mk` or `BoardConfigVendor.mk` by hand.
They are generated by the scripts in the device tree:

- `device/nothing/Pong/proprietary-files.txt` lists every file and says where
  it comes from.
- `device/nothing/Pong/extract-files.py` copies the files into
  `vendor/nothing/Pong/proprietary/`. It also applies the **fixups**: renaming
  needed libraries, adding shims, and `_vendor` suffixes for HIDL libraries.
- `device/nothing/Pong/setup-makefiles.py` regenerates the makefiles.

### Reading `proprietary-files.txt`

| Line | Meaning |
|---|---|
| `vendor/lib64/libfoo.so` | Take this file from the dump you extract from. |
| `vendor/lib64/libfoo.so:vendor/lib64/libfoo-pong.so` | Take `libfoo.so` and install it as `libfoo-pong.so`. |
| `vendor/lib64/libfoo.so;MODULE_SUFFIX=_vendor` | Build module name gets a suffix, so it doesn't clash with a LineageOS module. |
| `...;SYMLINK=path` | Also create a symlink at `path`. |
| `vendor/lib64/libfoo.so\|<sha1>` | **Pinned**: if the file already in this repo has this SHA-1, it is **kept** and not replaced by the dump. |
| `vendor/lib64/libfoo.so\|<sha1>\|<sha1 after fixup>` | Pinned, and a fixup is applied: the second hash is the file after the fixup. |

Pinning is what makes the mix of devices work. Almost all files from **other
devices** (Metroid, ELBE, Ingot, PenguinOS, CLO) are pinned. So when you
re-extract from a **Pong stock** dump, those files stay as they are, and only
the Pong stock files get updated.

---

## 3. How to update

### A. Update the Pong stock files (new Nothing OS release)

1. Dump the new Pong stock firmware (`vendor`, `odm`, `system`, `system_ext`,
   `product` images) to a folder, for example `~/dumps/pong-new`.
2. In the ROM tree, run:
   ```
   cd device/nothing/Pong
   ./extract-files.py ~/dumps/pong-new
   ```
   The pinned files from other devices are kept. Every unpinned line is
   copied from the new dump.
3. **Check the unpinned non-Pong sections** (see the warning below) and
   restore them from their own source.
4. **Redo the hand patches** from section 4.
5. Update the version in the header of `proprietary-files.txt`
   (`V4.1-260818-1726`).
6. Build, boot and test. Commit the device tree and this repo together.

> **Warning: unpinned non-Pong sections.** These sections come from another
> device but are **not pinned**, so a Pong stock extraction would overwrite
> them with Pong files, or fail because the file isn't in the dump:
>
> - `Location core` (Nothing Phone (3) Metroid)
> - `Display (SDM extension, color and QoS)` (ELBE)
> - `Libraries AOSPA ships (vendor/qcom/common)` (ELBE)
> - `IMS / QTI telephony (system_ext)` (Nothing Phone (3) Metroid)
>
> Either extract those from their own dump, as in B below, or `git restore` them
> in this repo after the Pong extraction.

### B. Update one component from another device

Example: a newer Nothing Phone (3) build for the RIL/IMS stack.

1. Dump that device's firmware to its own folder.
2. Edit `proprietary-files.txt`: in the section you're updating, remove the old
   `|sha1` pins of the files you want to replace, and change the version in the
   section's `#` header.
3. Run `./extract-files.py ~/dumps/<that-device>`. Pinned files are skipped. The
   unpinned ones are copied from this dump.
4. Pin the new files again, using `sha1sum` on the files in
   `vendor/nothing/Pong/proprietary/...`, so the next Pong extraction keeps
   them.
5. **Update the whole component together.** Libraries from one build expect
   each other. For example, the GNSS blobs and the location core libraries
   must come from the **same** Metroid build.

### C. Check before you build

- Check the libraries a blob needs:
  `readelf -d <blob> | grep NEEDED`
  Every needed library must be in this repo, in the ROM, or covered by a fixup
  in `extract-files.py`.
- Check for missing symbols: `nm -D --undefined-only <blob>`. Compare with the
  libraries that provide them. Missing symbols break at runtime, not at build
  time.
- If a blob was built for AOSPA, it may need a library LineageOS doesn't build.
  Add that library as a prebuilt, as with the AOSPA libraries in section 1.

---

## 4. Hand-patched files (redo these after re-extracting)

These files were patched in place after extraction. `extract-files.py`
**doesn't** redo these changes, so re-extracting them brings the broken
originals back.

| File | Change | Why |
|---|---|---|
| `vendor/lib64/vendor.qti.hardware.vibrator.impl.so` (Pong stock) | The string `/sys/devices/platform/soc/88c000.i2c/i2c-3/3-005a/leds/aw_vibrator` is replaced with `/sys/class/leds/aw_vibrator`, padded with NUL bytes to the same length. | On 6.12 the old 5.10 sysfs path no longer exists, so nothing vibrated. The class path works on both kernels. |
| `system_ext/priv-app/ims/ims.apk`, `QtiTelephony/QtiTelephony.apk`, `qcrilmsgtunnel/qcrilmsgtunnel.apk` (Metroid) | In the binary `AndroidManifest.xml`, the `overlay` element (with `requiredSystemPropertyName="ro.boot.vendor.qspa.modem"`) is renamed `xverlay` (same length). Then the apk is re-zipped with `resources.arsc` stored and 4-byte aligned. | Android 17 refuses to install these apks when that property doesn't match. Without them there is no IMS service and no VoLTE calls. The apks are re-signed with the platform key at build time. |

---

## 5. Files left out on purpose

| File | Why it's not here |
|---|---|
| `vendor/lib64/liboemcrypto.so` (Nothing Phone (3)) | Doesn't match the Pong Widevine TA, so L1 provisioning fails and Netflix stops with error 15001. Without it Widevine runs at L3, as on the 5.10 builds, and Netflix plays. |
| `com.nxp.nfc.xml` permission | LineageOS builds it from `hardware/nxp/nfc`. The jar `com.nxp.nfc.jar` is still shipped prebuilt, because LineageOS disables that library. |
| `wpa_supplicant.conf` | Comes from LineageOS' `hardware/qcom-caf/wlan`. |
| `libbacklight-calib`, `libgame_enhance`, `libhdr_backlight_adapter`, `libmm-hdcpmgr` | Pong-only display libraries that the ELBE display set doesn't use. |

---

## 6. History of this branch

The commit messages explain each change in detail. In short:

| Commit | Change |
|---|---|
| `7724eb8` | Import redducc's 6.12 vendor tree (Pong V4.1 + Metroid modem/IMS/RIL + ELBE Adreno/display/DSP/audio + Ingot sensors), re-extracted with LineageOS tools |
| `ede17bd`, `097a026`, `8e74536`, `bd89d30` | Add the libraries AOSPA builds itself and LineageOS doesn't (location, WiFi Display, colour, FM) |
| `9b62e59` | Regenerate the makefiles with explicit `_vendor` suffixes for the HIDL libraries |
| `767ea55`, `c0d3982` | `com.nxp.nfc`: permission from source, jar prebuilt |
| `e800c45`, `2b81d8b`, `53e5123` | GNSS: tried ELBE, then settled on GNSS **and** location core from the same Nothing Phone (3) Metroid build |
| `e947254` | Kernel module loader from Pong stock (fixes the first boot hang) |
| `43f4b22`, `7b231ad`, `b84ccaf`, `74a8313`, `2d54489` | Display: composer memory/QRTR libraries, then the SDM extension and colour set from ELBE (fixes the boot logo hang and Night Light) |
| `ea81181`, `04a9e2e`, `62014c6`, `e52f6ed` | VoLTE: Metroid IMS system_ext apps, patched manifests, alignment, `libSurfaceUtil_jni` |
| `845fc85` | Vibrator: sysfs path patched for 6.12 |
| `8cda438` | Codec2 video HAL from PenguinOS (hardware video decode and encode) |
| `80d2eb2` | Drop `liboemcrypto.so` (Netflix works at Widevine L3) |
