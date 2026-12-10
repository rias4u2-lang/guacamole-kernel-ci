# NETHUNTER.md — guacamole (OnePlus 7 Pro, sm8150) NetHunter/External WiFi/SDR kernel plan & log

**Base:** LineageOS/android_kernel_oneplus_sm8150, commit `0521dc291cf10bd754fb5ff385e74875c406d577` (lineage-23.2, 4.14.357-openela-perf-g0521dc291cf1) — stable/flashed baseline.
**Branch:** `ci/nethunter` (never modifies main or ci/baseline-23.2)
**Rules:** build only; no flash/fastboot/phone/credentials; each stage own commit+CI artifact; safety checks kept (do.devicecheck=1, device.name1=guacamole, name2=OnePlus7Pro); stop stage after 6 failed fix attempts.

## FINAL REPORT (top) — updated as stages complete

| Stage | Build | Artifact | SHA256 | Options added (summary) | UNAVAILABLE / limited | Manual phone test |
|---|---:|---|---|---|---|---|
| A - NetHunter core | PASS (run 48572047163, 2026-12-10, attempt 3) | `guacamole-nethunter-stageA-0521dc291cf1-20261210.zip` | `640688c77fbe6130f4565d8ce43ed0ddf7646da903ae6611acca03f049d11559` | SYSVIPC/POSIX_MQUEUE/UTS_NS/IPC_NS/PID_NS/NET_NS/USER_NS; USB_CONFIGFS_ACM/ECM/ECM_SUBSET/EEM/SERIAL/OBEX; USB_ACM(host); BT_RFCOMM/BT_RFCOMM_TTY/BT_HIDP (all verified present in final .config; no MISSING_FROM_FINAL_CONFIG) | Built-in qcacld-3.0 monitor/injection NOT ported (invasive; see 0.4). No out-of-tree WiFi drivers. Stage A zip kernel.string cosmetic was `baseline (unmodified)` (workflow fixed after). | Boot, `uname -r` contains g0521dc291cf1; NetHunter chroot start; USB HID gadget test; BT RFCOMM sanity. |
| B - External WiFi | PENDING | - | - | planned: MAC80211+in-tree ath9k_htc/carl9170/rt2x00/rt2800usb/rtl8187/rtl8xxxu | RTW88/RTL8188EUS/MT76/RTL8812AU etc out-of-tree not in LOS 4.14 tree (see 0.1/Stage B notes) | external adapter lsusb, monitor mode/injection |
| C - SDR | PENDING | - | - | planned: USB serial (FTDI/CP210X/CH341/PL2303), optional airspy/hackrf/msi2500 modules | DVB_USB_RTL28XXU must not block RTL-SDR userspace (blacklist if enabled) | RTL-SDR/HackRF detection, lsusb, rtl_test |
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

