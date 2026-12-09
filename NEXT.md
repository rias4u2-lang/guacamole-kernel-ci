# NEXT.md — Phase 2 research (do only after successful baseline)

Status: **RESEARCH/PLAN ONLY. No implementation.** Baseline CI build has not been run/succeeded in this environment (no gh auth/remote).

## Baseline context (verified)
- Device: OnePlus 7 Pro (guacamole, sm8150)
- Current LineageOS release (wiki): 24.0 (Android 17), kernel 4.14
- Kernel source: `https://github.com/LineageOS/android_kernel_oneplus_sm8150`, branch `lineage-24.0`
- Kernel version: 4.14.357-openela
- Defconfig fragments (device tree): `vendor/sm8150-perf_defconfig vendor/oplus.config vendor/oplus_non_dynamic.config`
- Build toolchain: AOSP clang-r383902 (as per build.config.common)

## 1) KernelSU (for non-GKI / 4.14)

### What it is
KernelSU is a kernel-based root solution. For this device, kernel is 4.14 (non-GKI / older than GKI 5.10+), so the GKI LKM/image method does **not** apply directly; use the "Integrate for non-GKI devices" / manual kernel integration path.

### Official references (to verify at implementation time)
- https://kernelsu.org/guide/how-to-build.html (notes GKI focus; warns non-GKI should use non-GKI integration guide)
- https://kernelsu.org/guide/how-to-integrate-for-non-gki.html
- https://kernelsu.org/guide/unofficially-support-devices.html
- KernelSU repo: https://github.com/tiann/KernelSU

### Integration plan (research-level)
1. Confirm baseline builds and boots (required before Phase 2).
2. Check KernelSU non-GKI compatibility for 4.14.357 (sm8150). KernelSU docs list supported/non-GKI conditions; verify against this exact kernel version and Android/SELinux setup.
3. In workflow, add an optional step (disabled by default) to fetch KernelSU into kernel tree (pinned tag/commit, not floating `main`) and apply the documented non-GKI patches/hooks. **Do not use unpinned scripts in CI without review.**
4. Enable required KernelSU config symbols (verify actual symbol names in KernelSU version chosen; commonly `CONFIG_KSU*` / `CONFIG_KPROBES` related depending on method). Verify with `scripts/config --state` after defconfig.
5. Build with same toolchain/flags as baseline; compare artifact naming (`guacamole-kernelsu-...`).
6. Boot test is manual (user/device) — never automated here.

### Risks / decisions to make later
- KernelSU version/mode (kprobes vs manual hooks) depends on 4.14 kernel; must follow KernelSU non-GKI guide for this kernel type.
- SELinux / OPLUS modifications in sm8150 kernel may require patch adjustments.
- Keep baseline workflow working; add KernelSU as separate workflow or a `workflow_dispatch` input toggle (default off).

## 2) NetHunter-related kernel options (guacamole, 4.14.357)

### Goal (typical)
- USB gadget support for HID/Ethernet/Mass storage/ADB composite (NetHunter BadUSB/USB arsenal use cases).
- WiFi monitor mode/injection (depends on chipset/driver; sm8150 uses qca_cld3_wlan on this device tree — injection support is driver/firmware-limited, not just config).
- HID support.

### What to verify in this kernel (before changing anything)
Run after defconfig on the target branch:
```sh
grep -E "CONFIG_USB_CONFIGFS|CONFIG_USB_GADGET|CONFIG_USB_F_|CONFIG_HID|CONFIG_CFG80211|CONFIG_MAC80211|CONFIG_WLAN|CONFIG_WIREGUARD|CONFIG_NETFILTER" out/.config
```
Also inspect `arch/arm64/configs/vendor/oplus.config` and `vendor/sm8150-perf_defconfig` for existing USB/HID/wifi settings.

### Candidate config areas (names must be verified against 4.14.357 config symbols)
- **USB gadget/configfs (likely needed):** `CONFIG_USB_CONFIGFS_*` functions (HID, MASS_STORAGE, RNDIS, ACM, ECM, NCM, etc.), `CONFIG_USB_CONFIGFS_F_HID`, `CONFIG_USB_CONFIGFS_F_FS`, `CONFIG_USB_G_HID` or configfs HID gadget. Exact available symbols depend on this 4.14 kernel.
- **HID:** `CONFIG_HID`, `CONFIG_HID_GENERIC`, `CONFIG_USB_HID` (check existing; oplus.config already has some HID entries like `CONFIG_HID_BETOP_FF=y`).
- **WiFi monitor mode:** mostly driver/firmware dependent (qca_cld3). Config toggles alone may be insufficient; may require driver patches. Do not claim monitor/injection works from config alone.
- **Netfilter/iptables extras** (optional, NetHunter convenience): verify existing defaults before adding.

### Safe implementation plan (after baseline success)
1. Start from known-good baseline artifact (same branch/defconfig/toolchain).
2. Create a new workflow (e.g. `build-kernel-nethunter.yml`) or add a toggle input `variant=baseline|nethunter|kernelsu` (default baseline). Keep baseline unchanged.
3. Add a config-fragment file in-repo (e.g. `ci/nethunter.fragment`) with only verified symbol changes; apply via `scripts/config` after defconfig+olddefconfig and re-run `olddefconfig`.
4. For each symbol, log before/after value with `scripts/config --state`.
5. Build; if `-Werror`/missing deps appear, fix minimally and record.
6. Package as separate zip name (`guacamole-lineage24.0-nethunter-<date>.zip`).
7. Manual boot/feature test required on device (USB gadget, HID, monitor mode) — outside CI.

### What not to do
- Do not enable random configs without checking dependencies/symbol existence on 4.14.357.
- Do not claim WiFi injection support without driver/firmware evidence for qca_cld3.
- Do not combine KernelSU + NetHunter changes until each works separately.

## Suggested next execution order
1. Get baseline lineage-24.0 build green in Actions.
2. Verify zip contents and boot manually.
3. Add NetHunter config-fragment variant (config-only first).
4. Add KernelSU variant (separate).
5. Only then consider combined variant.
