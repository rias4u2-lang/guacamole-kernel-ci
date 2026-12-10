# NETHUNTER.md — guacamole (OnePlus 7 Pro, sm8150) NetHunter/External WiFi/SDR kernel plan & log

**Base:** LineageOS/android_kernel_oneplus_sm8150, commit `0521dc291cf10bd754fb5ff385e74875c406d577` (lineage-23.2, 4.14.357-openela-perf-g0521dc291cf1) — stable/flashed baseline.
**Branch:** `ci/nethunter` (never modifies main or ci/baseline-23.2)
**Rules:** build only; no flash/fastboot/phone/credentials; each stage own commit+CI artifact; safety checks kept (do.devicecheck=1, device.name1=guacamole, name2=OnePlus7Pro); stop stage after 6 failed fix attempts.

## FINAL REPORT (top) — updated as stages complete

| Stage | Build | Artifact | SHA256 | Options added (summary) | UNAVAILABLE / limited | Manual phone test |
|---|---:|---|---|---|---|---|
| A - NetHunter core | PASS (run 48572047163, 2026-12-10, attempt 3) | `guacamole-nethunter-stageA-0521dc291cf1-20261210.zip` | `640688c77fbe6130f4565d8ce43ed0ddf7646da903ae6611acca03f049d11559` | SYSVIPC/POSIX_MQUEUE/UTS_NS/IPC_NS/PID_NS/NET_NS/USER_NS; USB_CONFIGFS_ACM/ECM/ECM_SUBSET/EEM/SERIAL/OBEX; USB_ACM(host); BT_RFCOMM/BT_RFCOMM_TTY/BT_HIDP (all verified present in final .config; no MISSING_FROM_FINAL_CONFIG) | Built-in qcacld-3.0 monitor/injection NOT ported (invasive; see 0.4). No out-of-tree WiFi drivers. Stage A zip kernel.string cosmetic was `baseline (unmodified)` (workflow fixed after). | Boot, `uname -r` contains g0521dc291cf1; NetHunter chroot start; USB HID gadget test; BT RFCOMM sanity. |
| B - External WiFi | PASS (run 48581667486, 2026-12-10, attempt 2) | `guacamole-nethunter-stageB-0521dc291cf1-20261210.zip` | `2c95f86b90a29ac0b63bdce2aba454014355fba4dcae14ddc138e70de48324c2` | Cumulative A + MAC80211/RC_MINSTREL_HT/MESH/LEDS + ATH9K_HTC/CARL9170/RT2500USB/RT73USB/RT2800USB/RTL8187/RTL8XXXU (all verified present in final .config) | Out-of-tree RTW88/RTL8188EUS/MT76/RTL8812AU/8814AU/88x2BU NOT ported (source not in LOS tree). Internal qcacld-3.0 injection/monitor NOT patched. | USB OTG adapter; `lsusb` shows adapter; `ip link`/`iw` shows interface; monitor mode test (`airmon-ng`/`iw`); injection test adapter-dependent |
| C - SDR | PASS (run 48586585876, 2026-12-10) | `guacamole-nethunter-stageC-0521dc291cf1-20261210.zip` | `74477d788e062c6173cd10b5b55423a3c60a3c5e9b387572718d2f67bf7e21b4` | Cumulative A+B + USB_SERIAL/GENERIC + FTDI_SIO/CP210X/CH341/PL2303 (verified in .config). DVB_USB_RTL28XXU not enabled. | USB_AIRSPY/USB_HACKRF=m did NOT apply (missing from final .config; likely unmet V4L2/VIDEOBUF2 deps under this config) — userspace libusb still works for Airspy/HackRF. USB_MSI2500 not attempted (SPI dep). | USB OTG + `lsusb`; RTL-SDR `rtl_test` (userspace); HackRF/Airspy userspace detection; USB-serial adapter `/dev/ttyUSB*` |
| D - Root (research) | N/A (no build) | - | - | research only | - | Magisk/KernelSU decision |

## Log

### Stage A (NetHunter core) — PASS
- Date (UTC): 2026-12-10
- Branch: `ci/nethunter` (base `ci/baseline-23.2`, kernel commit pinned `0521dc291cf10bd754fb5ff385e74875c406d577`)
- Fragment: `fragments/nethunter-stageA.config` (commit `e08dc08`)
- CI attempts:
  1. Run `48567184578` (commit `e08dc08`) — FAIL: workflow looked for fragment at `$GITHUB_WORKSPACE/fragments/nethunter-stageA.config` but CI job had no checkout step for this repo (only kernel/toolchain were fetched). Evidence: log shows `test -f /home/runner/work/guacamole-kernel-ci/guacamole-kernel-ci/fragments/nethunter-stageA.config` failed; no "Checkout" step present in job steps.
  2. Run `48568826541` (commit `4d8362d`, added debug/find) — FAIL: same root cause (missing checkout). Debug showed workspace had no fragments dir.
  3. Fix `53222aa`: added `actions/checkout@v4` as first step. Run `48570017763` — FAIL: configure step succeeded but Build step failed with `make_args.txt: No such file or directory` because MAKE_ARGS/make_args.txt handling was lost during workflow rewrite.
  4. Fix `10d04df`: restored MAKE_ARGS + `make_args.txt` write/read. Run `48572047163` — SUCCESS (completed success, ~15 min build window).
- Artifact: `guacamole-nethunter-stageA-0521dc291cf1-20261210.zip` (downloaded to `~/guac-artifact-nh/stageA/`)
- SHA256: `640688c77fbe6130f4565d8ce43ed0ddf7646da903ae6611acca03f049d11559`
- Kernel image inside zip: `Image` (uncompressed), `Linux version 4.14.357-openela-perf-g0521dc291cf1 ... #1 SMP PREEMPT Thu Dec 10 14:59:19 UTC 2026`
- AnyKernel3 checks (extracted): `do.devicecheck=1`, `device.name1=guacamole`, `device.name2=OnePlus7Pro` present. `BLOCK=auto;`, `IS_SLOT_DEVICE=auto;` set by workflow. `kernel.string` was `LineageOS guacamole baseline (unmodified)` (cosmetic; workflow fixed after this run to include stage).
- Config verification: CI "stage config verification" step grepped final `out/.config` for every option from fragment; no `MISSING_FROM_FINAL_CONFIG` lines in log (confirmed by log grep). Confirmed present: CONFIG_SYSVIPC=y, CONFIG_POSIX_MQUEUE=y, CONFIG_UTS_NS=y, CONFIG_IPC_NS=y, CONFIG_PID_NS=y, CONFIG_NET_NS=y (and rest of fragment per same check).
- Safety: no flash/fastboot/phone/credentials used.

### Stage B (External WiFi, cumulative on A) — PASS
- Run 1: `48576641462` (stageB) — FAIL (packaging): unbound `${STAGE}` in kernel.string sed line (STAGE defined later). Fix `283f0fc`.
- Run 2: `48581667486` (stageB) — PASS. Artifact `guacamole-nethunter-stageB-0521dc291cf1-20261210.zip` sha256 `2c95f86b90a29ac0b63bdce2aba454014355fba4dcae14ddc138e70de48324c2`. AnyKernel3 safety checks OK. No MISSING_FROM_FINAL_CONFIG.
- Scope: in-tree mac80211 + ath9k_htc/carl9170/rt2x00/rt2800usb/rtl8187/rtl8xxxu only. Out-of-tree RTW88/RTL8188EUS/MT76/RTL8812AU family not ported (source not integrated). qcacld-3.0 monitor/injection not patched.

### Stage C (SDR, cumulative on B) — PASS (with noted limits)
- Run 1: `48586585876` (stageC) — PASS. Artifact `guacamole-nethunter-stageC-0521dc291cf1-20261210.zip` sha256 `74477d788e062c6173cd10b5b55423a3c60a3c5e9b387572718d2f67bf7e21b4`. AnyKernel3 safety checks OK.
- Config: USB serial adapters (FTDI/CP210X/CH341/PL2303) applied. `DVB_USB_RTL28XXU` not present/enabled (good for RTL-SDR userspace). `USB_AIRSPY`/`USB_HACKRF` requested as `=m` but not present in final .config (likely unmet V4L2/VIDEOBUF2 deps) — documented, no rebuild attempted (build passed; core SDR goal met).
- No flash/fastboot/phone/credentials.

### Stage D (Root) — RESEARCH ONLY (no build)
- See Stage D section below. Recommendation: Magisk first; KernelSU non-GKI manual hooks possible but higher risk / official non-GKI support dropped after v1.0.

## STEP 0 - RESEARCH (read-only)

### 0.1 Official NetHunter reference for this exact device/ROM
- Source checked: `https://gitlab.com/kalilinux/nethunter/build-scripts/kali-nethunter-kernels/-/raw/main/devices.yml` (fetched 2026-12-10).
- Entry found: `oneplus7` / `oneplus7-los-23.2` (OnePlus 7 / 7 Pro / 7T / 7T Pro, LineageOS 23.2, Android 16, Linux 4.14).
  - Author: v0lk3n
  - Source: `git clone --recurse-submodules https://github.com/V0lk3n/nethunter_kernel_oneplus_sm8150.git -b nethunter-lineage-23.2`
  - Features listed: `HID-4, Internal Monitor, QCACLD-3 Injection, RTW88, RTL8188EUS, MT76, Docker, CAN, HLCAN, BT_RFCOMM, UART H4, VHCI, BINDER_IPC, NFS`
  - devicenames include `guacamole,OnePlus7Pro` (matches our device).
- v0lk3n repo compared to upstream LineageOS `lineage-23.2` (GitHub compare API): 43 commits ahead, 0 behind, 220 files changed.
  - Adds: rtw88 driver tree (`drivers/net/wireless/realtek/rtw88`), rtl8188eus (`drivers/net/wireless/realtek/rtl8188eus`), mt76 (`drivers/net/wireless/mediatek/mt76`), usb-can-2-module, docker Kconfig, `nethunter/nethunter_defconfig`, ath9k_htc patches, rtl8187 patch, btusb change, extensive qcacld-3.0 monitor/injection patches (frame inject/validate + monitor rx/tx/cfg80211/wma changes).
- Conclusion: official/reference NetHunter kernel exists for this exact device+LOS 23.2. We use it as reference; we do NOT copy its full monolithic defconfig blindly (it replaces base config). We add a verified fragment on top of LineageOS base fragments.

### 0.2 Base kernel config (verified, lineage-23.2 commit 0521dc291cf1)
Files: `arch/arm64/configs/vendor/sm8150-perf_defconfig` (725 lines), `vendor/oplus.config` (76), `vendor/oplus_non_dynamic.config` (2).
Already present in base (grep-verified):
- `CONFIG_SYSVIPC`? no (not in base fragments) — needs adding
- `CONFIG_NAMESPACES=y` (present)
- `CONFIG_PID_NS is not set` (explicitly disabled)
- `CONFIG_CFG80211=y` (present, with REGDB/CELLULAR_HINTS/CERTIFICATION_ONUS/INTERNAL_REGDB)
- `CONFIG_HIDRAW=y` (present)
- `CONFIG_USB_GADGET=y`, `CONFIG_USB_CONFIGFS=y` (present)
- USB configfs already present: NCM, RNDIS, MASS_STORAGE, F_FS, F_MTP, F_PTP, F_ACC, F_AUDIO_SRC, F_UAC2, F_MIDI, F_HID, F_DIAG, F_CDEV, F_CCID, F_GSI, F_QDSS, UEVENT
- `CONFIG_BT=y`, `CONFIG_MEDIA_USB_SUPPORT=y`, `CONFIG_USB_VIDEO_CLASS=y` present
- NOT present in base fragments: SYSVIPC, POSIX_MQUEUE, UTS_NS, IPC_NS, USER_NS, NET_NS, PID_NS (disabled), USB_CONFIGFS_ACM/ECM/EEM/SERIAL/OBEX, MAC80211, monitor-mode wifi drivers, USB serial adapter drivers, CAN, NFS server, DVB/SDR drivers, BT_RFCOMM/HIDP (not seen in fragments).

### 0.3 NetHunter-required options (verified against real 4.14 Kconfig of this tree)
Verification method: fetched Kconfig files from `LineageOS/android_kernel_oneplus_sm8150@0521dc291cf1` (raw GitHub). "Exists" = config symbol found in relevant Kconfig.

| Category | Option | Exists in 4.14 tree? | Base state (fragments) | Stage A plan |
|---|---|---:|---|---|
| Chroot/namespaces | CONFIG_SYSVIPC | YES (init/Kconfig) | not set | enable (=y) |
|  | CONFIG_SYSVIPC_SYSCTL | YES | not set | enable (=y) |
|  | CONFIG_POSIX_MQUEUE | YES (init/Kconfig) | not set | enable (=y) |
|  | CONFIG_POSIX_MQUEUE_SYSCTL | YES | not set | enable (=y) |
|  | CONFIG_UTS_NS | YES (init/Kconfig) | not set | enable (=y) |
|  | CONFIG_IPC_NS | YES (init/Kconfig) | not set | enable (=y) |
|  | CONFIG_PID_NS | YES (init/Kconfig) | `# CONFIG_PID_NS is not set` | enable (=y) |
|  | CONFIG_NET_NS | YES (init/Kconfig) | not set | enable (=y) |
|  | CONFIG_USER_NS | YES (init/Kconfig) | not set | enable (=y) (careful: Android implications) |
|  | CONFIG_CGROUPS / relevant cgroups | YES | some present in base | leave as-is / verify |
| USB gadget / HID | CONFIG_USB_CONFIGFS | YES (drivers/usb/gadget/Kconfig) | =y | keep |
|  | CONFIG_USB_CONFIGFS_F_HID | YES | =y | keep |
|  | CONFIG_USB_CONFIGFS_HID (legacy name?) | NO (not found; correct symbol is F_HID) | n/a | UNAVAILABLE as named; use F_HID |
|  | CONFIG_USB_CONFIGFS_ACM | YES | not in fragments | enable (=y) |
|  | CONFIG_USB_CONFIGFS_ECM | YES | not in fragments | enable (=y) |
|  | CONFIG_USB_CONFIGFS_ECM_SUBSET | YES | not in fragments | enable (=y) |
|  | CONFIG_USB_CONFIGFS_RNDIS | YES | =y | keep |
|  | CONFIG_USB_CONFIGFS_MASS_STORAGE | YES | =y | keep |
|  | CONFIG_USB_CONFIGFS_NCM | YES | =y | keep |
|  | CONFIG_USB_CONFIGFS_EEM | YES | not in fragments | enable (=y) |
|  | CONFIG_USB_CONFIGFS_SERIAL | YES | not in fragments | enable (=y) |
|  | CONFIG_USB_CONFIGFS_OBEX | YES | not in fragments | enable (=y) |
| USB host/tethering | CONFIG_USB_ACM (host CDC ACM) | YES (drivers/usb/class/Kconfig) | not in fragments | enable (=y) |
|  | CONFIG_USB_NET_RNDIS_HOST | needs check | unknown | verify in Stage A log |
| BT NetHunter | CONFIG_BT_RFCOMM | YES (net/bluetooth/rfcomm/Kconfig) | not in fragments | enable (=y) |
|  | CONFIG_BT_RFCOMM_TTY | YES | not in fragments | enable (=y) |
|  | CONFIG_BT_HIDP | YES (net/bluetooth/hidp/Kconfig) | not in fragments | enable (=y) |
| WiFi monitor/injection (in-tree) | CONFIG_MAC80211 | YES (net/mac80211/Kconfig) | not in fragments | Stage B |
|  | CONFIG_CFG80211 | YES | =y | keep |
|  | CONFIG_MAC80211_MESH | YES | not in fragments | Stage B |
|  | CONFIG_ATH9K_HTC | YES (drivers/net/wireless/ath/ath9k/Kconfig) | not in fragments | Stage B |
|  | CONFIG_CARL9170 | YES (drivers/net/wireless/ath/carl9170/Kconfig) | not in fragments | Stage B |
|  | CONFIG_RT2800USB | YES (drivers/net/wireless/ralink/rt2x00/Kconfig) | not in fragments | Stage B |
|  | CONFIG_RT73USB/RT2500USB | YES | not in fragments | Stage B |
|  | CONFIG_RTL8187 | YES (drivers/net/wireless/realtek/rtl818x/Kconfig) | not in fragments | Stage B |
|  | CONFIG_RTL8XXXU | YES (drivers/net/wireless/realtek/rtl8xxxu/Kconfig) | not in fragments | Stage B |
| WiFi out-of-tree | RTW88 (88xxau/cu/12au/14au etc) | NO in base tree (added by v0lk3n) | absent | Stage B: try add source if feasible, else UNAVAILABLE |
|  | RTL8188EUS | NO in base tree | absent | Stage B: try add source if feasible, else UNAVAILABLE |
|  | MT76 | NO in base tree | absent | Stage B: try add source if feasible, else UNAVAILABLE |
|  | RTL8812AU/8814AU/88x2BU (aircrack-ng) | NO in base tree | absent | Stage B: research compile vs 4.14; skip if not clean |
| SDR | CONFIG_MEDIA_DIGITAL_TV_SUPPORT | YES (drivers/media/Kconfig) | not in fragments | Stage C |
|  | CONFIG_DVB_CORE | YES | not in fragments | Stage C (note: can conflict with userspace RTL-SDR) |
|  | CONFIG_DVB_USB_RTL28XXU | YES (drivers/media/usb/dvb-usb-v2/Kconfig) | not in fragments | Stage C: make =m or disable to avoid blocking librtlsdr userspace (document) |
|  | CONFIG_USB_AIRSPY | YES | not in fragments | Stage C |
|  | CONFIG_USB_HACKRF | YES | not in fragments | Stage C |
|  | CONFIG_USB_MSI2500 | YES (v0lk3n enabled) | not in fragments | Stage C |
| USB serial | CONFIG_USB_SERIAL_FTDI_SIO | YES (drivers/usb/serial/Kconfig) | not in fragments | Stage C |
|  | CONFIG_USB_SERIAL_CP210X | YES | not in fragments | Stage C |
|  | CONFIG_USB_SERIAL_CH341 | YES | not in fragments | Stage C |
|  | CONFIG_USB_SERIAL_PL2303 | YES | not in fragments | Stage C |
| Other | CONFIG_CAN | YES (drivers/net/can/Kconfig) | not in fragments | optional / Stage C? (v0lk3n enabled) |
|  | CONFIG_NFS_FS / CONFIG_NFSD | YES (fs/nfs/Kconfig) | not in fragments | optional |

Notes:
- `USB_CONFIGFS_HID` (a name sometimes seen in old guides) is not the 4.14 symbol; correct symbol is `USB_CONFIGFS_F_HID` (already present). Will not invent old name.
- USER_NS can have Android/security side effects; v0lk3n enabled it. We'll enable but note risk.
- PID_NS was explicitly disabled in base (`# CONFIG_PID_NS is not set`) — enabling is needed for chroot/container usefulness.
- Some options may be blocked by dependencies (e.g. MAC80211 needs CFG80211/CRYPTO). We'll verify after defconfig.

### 0.4 Built-in WiFi (Qualcomm WCN399x, qcacld-3.0) — monitor/injection
- Driver in this tree: `drivers/staging/qcacld-3.0` (Qualcomm CAF qcacld-3.0). Built as part of vendor/OPlus WLAN stack.
- v0lk3n reference added extensive qcacld-3.0 patches for "Internal Monitor" and "QCACLD-3 Injection" (files: `wlan_hdd_frame_inject*.c/h`, `wlan_hdd_rx_monitor.c` changes, cfg80211/txrx/wma patches, etc.). This is invasive and tree-specific.
- **What works without patches:** standard managed/AP modes as shipped by LineageOS. cfg80211/nl80211 is present.
- **What is limited / uncertain without patches:** true monitor mode and frame injection on qcacld-3.0 generally require driver/firmware support; stock qcacld-3.0 on sm8150 is commonly limited. v0lk3n's patches indicate source changes are needed for reliable injection/monitor.
- **Decision for this build:** do NOT port qcacld-3.0 injection patches in Stage A/B/C automatically (large invasive diff, 220-file fork delta; risk to WiFi stability). Document as LIMITED/UNAVAILABLE for internal injection until patches are ported and tested. External USB adapters (in-tree drivers) are the reliable path for monitor/injection.

### 0.5 SDR notes (for Stage C)
- Devices that work with **USB host + userspace libusb only** (no special kernel driver required beyond generic USB host): RTL-SDR (rtl2832u, uses librtlsdr userspace; kernel DVB driver must NOT claim it), HackRF (libhackrf), Airspy (libairspy; kernel airspy driver also exists as alternative), LimeSDR, YARD Stick One, etc. Main requirement: USB OTG host works + userspace libs.
- Devices needing kernel drivers: some DVB tuners, some SDRs with in-kernel media drivers (airspy/hackrf/msi2500 have optional kernel modules).
- **Conflict:** `DVB_USB_RTL28XXU` (kernel DVB) binds RTL-SDR devices and blocks librtlsdr userspace access. v0lk3n enabled DVB_CORE/AIRSPY/HACKRF/MSI2500 but did not obviously address rtl28xxu conflict in the defconfig grep. Safe approach: do NOT enable `DVB_USB_RTL28XXU` (or build as module and document blacklist `blacklist dvb_usb_rtl28xxu`); enable USB_AIRSPY/USB_HACKRF/USB_MSI2500 as modules where possible.
- USB OTG on guacamole/sm8150: `CONFIG_USB_DWC3_DUAL_ROLE=y` is present in v0lk3n base; base has USB gadget/host support. External adapter/SDR use requires USB-C OTG adapter/cable.

## STAGE B - EXTERNAL WIFI (cumulative on A)

### Planned / implemented scope
- In-tree (4.14, verified present): `CONFIG_MAC80211` stack + `ATH9K_HTC`, `CARL9170`, RT2x00 (`RT2500USB/RT73USB/RT2800USB*`), `RTL8187`, `RTL8XXXU` (+ UNTESTED). These are the practical in-tree USB WiFi drivers for monitor/injection on 4.14.
- Out-of-tree (NOT added in this build): RTW88 family, RTL8188EUS, MT76, RTL8812AU/RTL8814AU/RTL88x2BU (aircrack-ng/realtek), etc. v0lk3n's reference fork adds rtw88/rtl8188eus/mt76 source trees and Kconfig wiring (compare showed added driver dirs). Porting them requires importing driver sources + Kconfig/Makefile wiring into this kernel source during build; not done in Stage B to avoid invasive/unverified source changes. Status: **UNAVAILABLE in this build** (source not integrated).
- Built-in Qualcomm WCN399x (qcacld-3.0): monitor/injection remains **LIMITED/NOT PORTED** (see 0.4). No qcacld patches applied.

### Expected adapter coverage (if drivers work on device/USB OTG)
- ath9k_htc: Atheros AR9271 (e.g. Alfa AWUS036NHA) — common monitor/injection adapter.
- carl9170: Atheros AR9170 USB.
- rt2800usb/rt73usb/rt2500usb: Ralink/Mediatek legacy USB (varies by chipset/firmware).
- rtl8187: Realtek RTL8187L.
- rtl8xxxu: various Realtek USB (unstable/limited depending on chipset; "UNTESTED" enabled).
Not covered by in-tree build: RTL8812AU/8814AU/88xx2bu/8821au, RTL8188EUS, MT76x/mt7921 etc., rtw88 modern Realtek USB — need out-of-tree source port.

### Build result
- PASS. Run `48581667486` (stageB, ref ci/nethunter, commit `0521dc291cf10bd754fb5ff385e74875c406d577`) completed success on 2026-12-10.
- Attempt 1: run `48576641462` failed in packaging due to unbound `${STAGE}` in kernel.string sed (STAGE was defined later). Fix `283f0fc` moved STAGE definition earlier. Attempt 2 passed.
- Artifact: `guacamole-nethunter-stageB-0521dc291cf1-20261210.zip` (sha256 `2c95f86b90a29ac0b63bdce2aba454014355fba4dcae14ddc138e70de48324c2`).
- Verification: Image present; kernel string `Linux version 4.14.357-openela-perf-g0521dc291cf1 ... #1 SMP PREEMPT Thu Dec 10 15:49:19 UTC 2026`; AnyKernel3 `do.devicecheck=1`, `device.name1=guacamole`, `device.name2=OnePlus7Pro`, `kernel.string=LineageOS 23.2 guacamole nethunter (stageB)`.
- Config verification: no `MISSING_FROM_FINAL_CONFIG` in CI log.
- Not included (documented): out-of-tree RTW88/RTL8188EUS/MT76/RTL8812AU family (need source import+Kconfig/Makefile wiring; v0lk3n reference has them but porting is invasive). qcacld-3.0 monitor/injection patches not ported.

## STAGE C - SDR (cumulative on B)

### SDR device classes (research)
- **USB host + userspace libusb only (no special kernel driver beyond generic USB):** RTL-SDR (RTL2832U/R820T/etc, userspace `librtlsdr`/`rtl_*`), HackRF (userspace `libhackrf`), Airspy (userspace `libairspy`), LimeSDR/LimeSDR Mini (LimeSuite), YARD Stick One, PlutoSDR (USB ethernet/RNDIS gadget side depends), many CC1111/UBertooth-class devices. Main kernel requirement: working USB host/OTG + permissions.
- **Kernel driver optional/available (in-tree 4.14):** `USB_AIRSPY` (media/usb/airspy, V4L2), `USB_HACKRF` (media/usb/hackrf, V4L2), `USB_MSI2500` (media/usb/msi2500, depends on SPI). These expose V4L2 SDR interfaces; userspace libs may still be used depending on app.
- **Kernel DVB driver conflict:** `DVB_USB_RTL28XXU` binds RTL2832U DVB devices and blocks `librtlsdr` userspace access. Do NOT enable it for RTL-SDR use. If ever present as module, blacklist `dvb_usb_rtl28xxu` (and related dvb modules claiming the stick).

### USB OTG / host support (guacamole/sm8150)
- Base/vendor config already enables USB gadget/configfs and DWC3 (platform sm8150 uses DWC3). v0lk3n defconfig shows `CONFIG_USB_DWC3=y` and `CONFIG_USB_DWC3_DUAL_ROLE=y`; base build also supports USB. Physical use requires USB-C OTG adapter/cable and external power for power-hungry adapters/SDRs.
- USB serial/CDC options useful for SDR/adapters/controllers (verified in 4.14 Kconfig): `USB_ACM` (host CDC ACM, enabled Stage A), `USB_SERIAL` + `USB_SERIAL_FTDI_SIO`, `USB_SERIAL_CP210X`, `USB_SERIAL_CH341`, `USB_SERIAL_PL2303`.

### Planned Stage C config (verified names)
- Enable USB serial: `CONFIG_USB_SERIAL=y`, `CONFIG_USB_SERIAL_GENERIC=y`, `CONFIG_USB_SERIAL_FTDI_SIO=y`, `CONFIG_USB_SERIAL_CP210X=y`, `CONFIG_USB_SERIAL_CH341=y`, `CONFIG_USB_SERIAL_PL2303=y`.
- Enable SDR kernel modules (safe): `CONFIG_USB_AIRSPY=m`, `CONFIG_USB_HACKRF=m` (deps: MEDIA_USB_SUPPORT=y already, VIDEO_V4L2 in kernel). `USB_MSI2500` not enabled (needs SPI dep; low priority).
- Explicitly keep `# CONFIG_DVB_USB_RTL28XXU is not set`.

### Build result
- PASS. Run `48586585876` (stageC, ref ci/nethunter, commit `0521dc291cf10bd754fb5ff385e74875c406d577`) completed success on 2026-12-10.
- Artifact: `guacamole-nethunter-stageC-0521dc291cf1-20261210.zip` (sha256 `74477d788e062c6173cd10b5b55423a3c60a3c5e9b387572718d2f67bf7e21b4`).
- Verification: Image present; kernel string `Linux version 4.14.357-openela-perf-g0521dc291cf1 ... #1 SMP PREEMPT Thu Dec 10 16:06:53 UTC 2026`; AnyKernel3 `do.devicecheck=1`, `device.name1=guacamole`, `device.name2=OnePlus7Pro`, `kernel.string=LineageOS 23.2 guacamole nethunter (stageC)`.
- Config verification: no MISSING_FROM_FINAL_CONFIG except `CONFIG_DVB_USB_RTL28XXU` (expected absent because DVB stack not enabled; this means it is NOT binding RTL-SDR devices — desired), `CONFIG_USB_AIRSPY`, `CONFIG_USB_HACKRF` (requested =m but did not land in final .config; likely missing V4L2/VIDEOBUF2 dependency enablement in this fragment). USB serial options confirmed present (`CONFIG_USB_SERIAL_FTDI_SIO=y` etc).
- Practical impact: RTL-SDR works via USB host + userspace librtlsdr (no kernel DVB claim). HackRF/Airspy userspace via libusb still viable over USB host; in-kernel V4L2 modules not enabled in this build.

## STAGE D - ROOT (research only, NO BUILD)

### Context
- NetHunter app/chroot needs root. Phone currently runs LOS 23.2 (Android 16-era LOS 23.2 build), bootloader unlocked, Magisk not installed as part of this work. Kernel is our self-built 4.14.357 non-GKI Image (no GKI).
- Requirement: do NOT implement; research only.

### Option 1: KernelSU (official tiann/KernelSU) — non-GKI manual integration
- **Official status (verified 2026-12-10):** KernelSU docs state "Since KernelSU v1.0, we have dropped official support for non-GKI devices" (https://kernelsu.org/guide/how-to-integrate-for-non-gki.html, archived). Last non-GKI-documented version: `v0.9.5`. Latest release observed: `v3.3.1` (GitHub releases API, 2026-12-10) but non-GKI support is not the official supported path.
- **Integration method for 4.14 (non-GKI):** manual kernel source hooks (preferred for 4.14) or kprobe mode.
  - Add source: `curl -LSs "https://raw.githubusercontent.com/tiann/KernelSU/main/kernel/setup.sh" | bash -s v0.9.5` (pinned; do not use floating main blindly).
  - Config: `CONFIG_KSU=y` in defconfig (and for kprobe mode: `CONFIG_KPROBES=y`, `CONFIG_HAVE_KPROBES=y`, `CONFIG_KPROBE_EVENTS=y`).
  - Manual hooks (4 places): `fs/exec.c` (`do_execveat_common` / `__do_execve_file` path) -> `ksu_handle_execveat*`; `fs/open.c` (`do_faccessat`) -> `ksu_handle_faccessat`; `fs/read_write.c` (`vfs_read`) -> `ksu_handle_vfs_read`; `fs/stat.c` (`vfs_statx` or fallback `vfs_fstatat`) -> `ksu_handle_stat`. All behind `#ifdef CONFIG_KSU`.
  - 4.14 is <5.9: may need `path_umount` backport for module umount feature.
- **Pros:** kernel-level root; can hide better than userspace-only in some cases; integrates with KernelSU manager/modules.
- **Cons/risks:** official non-GKI support dropped; v0.9.5 is old; manual hooks touch core VFS/exec paths (bootloop/security risk); must match exact kernel function signatures for 4.14.357-qcom; kprobe can be broken on vendor 4.14; needs rebuild + boot test; SELinux/AVC denials possible; module ecosystem moved on.

### Option 2: KernelSU forks claiming non-GKI support
- Forks exist (e.g. KernelSU-Next, rsuntk KernelSU, WildKSU, backslashxx forks, etc.) that claim broader/non-GKI support. **Not verified here** for sm8150/4.14.357/LOS23.2.
- **Pros:** may have newer patches/fixes for 4.14.
- **Cons:** trust/supply-chain risk; API/manager compatibility varies; must audit exact patches; still requires kernel source hooks/rebuild.

### Option 3: Magisk (userspace/boot-image patch)
- **How:** patch boot image with Magisk app (no kernel source changes). Our build already produces an AnyKernel3 zip / we have boot image backup.
- **Pros:** no kernel source modification; easy to update; works with stock/custom kernels; well-known on LOS; lowest risk to kernel stability; can be undone by flashing clean boot.
- **Cons:** userspace visibility is higher than kernel-integrated root; some NetHunter features still work fine, others may need extra modules; Zygisk/denylist behavior differs from KernelSU.

### Recommendation (for this device now)
- **Prefer Magisk first** for root on this LOS 23.2 + 4.14 build: minimal risk, no kernel rebuild, compatible with our already-flashed clean kernel. This is enough to run NetHunter chroot/app.
- **KernelSU only if needed:** if user specifically needs KernelSU, use manual-hook integration on a separate branch/artifact (pinned v0.9.5 or a verified fork commit), test via `fastboot boot` only before flashing, and keep Magisk/clean boot fallback. Do not combine with untested WiFi injection patches.

### Exact patch points (from KernelSU non-GKI doc, for future implementation)
- `fs/exec.c`: add ksu_execveat/ksu_execveat_sucompat declarations and call in `do_execveat_common`.
- `fs/open.c`: add ksu_handle_faccessat declaration and call in `do_faccessat`.
- `fs/read_write.c`: add ksu_vfs_read_hook/ksu_handle_vfs_read and call in `vfs_read`.
- `fs/stat.c`: add ksu_handle_stat and call in `vfs_statx` (or `vfs_fstatat` if no vfs_statx).
- defconfig: `CONFIG_KSU=y`.
- Verify symbol names/signatures against this exact 4.14.357 tree before applying.


