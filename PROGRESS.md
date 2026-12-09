# PROGRESS.md — guacamole (OnePlus 7 Pro, sm8150) kernel CI

## Summary (top)
- **Status:** LOCAL PREP COMPLETE / CI RUN BLOCKED (no gh auth, no git remote)
- **Goal:** Reproducible baseline Android kernel for OnePlus 7 Pro (guacamole, sm8150) built by GitHub Actions, packaged as flashable AnyKernel3 zip.
- **What works (locally):** Kernel source/branch/defconfig/toolchain verified (LineageOS wiki + git ls-remote + raw device/kernel files). Workflow updated for **lineage-24.0** (current guacamole release): fragment defconfig (`vendor/sm8150-perf_defconfig vendor/oplus.config vendor/oplus_non_dynamic.config`), `Image` target, clang-r383902, no `LLVM_IAS`, conditional COMPAT_VDSO ARM32 toolchain, AnyKernel3 block/slot logging + explicit `BLOCK=auto;`/`IS_SLOT_DEVICE=auto;` + devicecheck/name verification. YAML validated (`yaml.safe_load`) and shellcheck passed on run blocks. Local branch `ci/baseline` committed.
- **What does not / blocked:** No GitHub Actions run was triggered (gh not authenticated, no remote configured). No built artifact downloaded/verified. Real-runner build success, AnyKernel3 runtime behavior, and bootability are unverified.
- **Artifact location:** None locally. After CI success: GitHub Actions artifacts `guacamole-kernel-zip` (`guacamole-lineage-baseline-<YYYYMMDD>.zip`) and `build-log` (`build.log`).
- **Manual steps required in morning:** See "Manual steps required in morning (exact)" below (authenticate gh, add remote, push `ci/baseline`, trigger workflow, watch, download/verify zip).

## Log

### 2026-12-10 — Step 0: Initial state / constraints check
- Working dir: `~/guacamole-kernel-ci` (local git repo, branch `main`, 1 commit `6c3fb93`).
- Uncommitted local change present: `.github/workflows/build-kernel.yml` (previous edits).
- `git remote -v`: none configured.
- `gh auth status`: NOT authenticated.
- `shellcheck`: not installed.
- `./_ak_inspect` leftover: not present (verified). Will ensure not committed.
- Constraint noted: cannot push (no remote, no gh auth) and cannot trigger `gh workflow run` without auth. Will complete everything locally, prepare `ci/baseline` branch, and write exact manual push/trigger steps in this file.


### 2026-12-10 — Step 1: Research (verified)

**Authoritative source (LineageOS wiki, verified via web fetch):**
- Device page: https://wiki.lineageos.org/devices/guacamole/variant1/
- Current version: **24.0 (Android 17)**
- Kernel version: 4.14
- Kernel source (wiki): https://github.com/LineageOS/android_kernel_oneplus_sm8150
- Maintainers: LuK1337, elginsk8r

**Kernel repo verification (`git ls-remote --heads`):**
- Repo: `https://github.com/LineageOS/android_kernel_oneplus_sm8150.git`
- Relevant branches present: `lineage-22.1` (f192c5f0...), `lineage-22.2` (32f26bf3...), `lineage-23.0` (51997397...), `lineage-23.1` (same as 23.0), `lineage-23.2` (0521dc29...), `lineage-24.0` (8921b8bd4d7486255327d139eb9949ddb78430d5)

**Device tree verification (`git ls-remote --heads`):**
- `LineageOS/android_device_oneplus_sm8150-common`: lineage-24.0 = 4e24f54dba481671e18323b20ade88daa2b09e34
- `LineageOS/android_device_oneplus_guacamole`: lineage-24.0 = 4e24f54dba481671e18323b20ade88daa2b09e34

**lineage-24.0 kernel/device facts (verified via raw.githubusercontent.com):**
- Kernel Makefile: VERSION=4 PATCHLEVEL=14 SUBLEVEL=357 EXTRAVERSION=-openela (4.14.357-openela)
- build.config.common: `CC=clang`, `LD=ld.lld`, `CLANG_PREBUILT_BIN=prebuilts-master/clang/host/linux-x86/clang-r383902/bin` (AOSP clang r383902, x86_64), `BRANCH=android-4.14`
- build.config.aarch64: `ARCH=arm64`, `CROSS_COMPILE=aarch64-linux-gnu-`, `LINUX_GCC_CROSS_COMPILE_PREBUILTS_BIN=.../aarch64-linux-android-4.9/bin`, `FILES` includes `arch/arm64/boot/Image`
- sm8150-common BoardConfigCommon.mk (lineage-24.0): `BOARD_KERNEL_IMAGE_NAME := Image`; `TARGET_KERNEL_CONFIG := vendor/sm8150-perf_defconfig vendor/oplus.config`; `TARGET_KERNEL_SOURCE := kernel/oneplus/sm8150`
- guacamole BoardConfig.mk (lineage-24.0): `TARGET_KERNEL_CONFIG += vendor/oplus_non_dynamic.config`; cmdline adds `androidboot.boot_devices=soc/1d84000.ufshc`; **no explicit CONFIG_* extra flags in BoardConfig (they are in the vendor fragment)**
- Vendor config fragments verified present in kernel tree (lineage-24.0 `arch/arm64/configs/vendor/`): `sm8150-perf_defconfig`, `oplus.config`, `oplus_non_dynamic.config`, `sm8150_defconfig`
- `vendor/oplus_non_dynamic.config` contents (verified): `CONFIG_INITRAMFS_IGNORE_SKIP_FLAG=y` and `CONFIG_PROC_CMDLINE_APPEND_ANDROID_FORCE_NORMAL_BOOT=y` (same two flags previously hardcoded for 22.1; now carried by fragment).

**Alternatives considered (brief):**
- crDroid android_kernel_oneplus_sm8150 (branches up to 14.0 observed) — active fork, but not the LineageOS stock source requested by "current LineageOS release for guacamole" and adds patches/changes.
- Nameless-AOSP-OSS kernel_oneplus_sm8150 — could not verify public branch list via unauthenticated ls-remote in this environment.
- Decision: **Use LineageOS/android_kernel_oneplus_sm8150, branch `lineage-24.0`** (matches current LineageOS 24.0 release for guacamole per wiki). This is the baseline/stock source. Record rationale: authoritative, matches current release, unmodified baseline.

**Chosen build parameters (verified):**
- Repo: `https://github.com/LineageOS/android_kernel_oneplus_sm8150.git`
- Branch: `lineage-24.0`
- Defconfig (fragment list, per device trees): `vendor/sm8150-perf_defconfig vendor/oplus.config vendor/oplus_non_dynamic.config`
- Kernel image: `Image` (BOARD_KERNEL_IMAGE_NAME=Image on lineage-24.0; fallback to Image.gz-dtb/Image.gz/Image-dtb in workflow)
- Toolchain: AOSP clang-r383902 (x86_64) from `https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86`, commit `fcce3268397ce68ee36f9c52f3a55630897328b3` (matches build.config.common)
- CROSS_COMPILE: `aarch64-linux-gnu-` (build.config.aarch64); GCC aarch64 binutils via `gcc-aarch64-linux-gnu`
- Required extra packages: bc bison flex libssl-dev libelf-dev dwarves cpio lz4 python3 (plus standard build deps)
- LLVM_IAS: **NOT set** in build.config (stock). Remove from workflow.
- CONFIG_COMPAT_VDSO: to be checked after defconfig; add `CROSS_COMPILE_ARM32=arm-linux-gnueabi-` + `gcc-arm-linux-gnueabi` only if `=y`.

### 2026-12-10 — Step 2: Workflow fixes applied

Changes made to `.github/workflows/build-kernel.yml`:
- Default branch changed to `lineage-24.0` (current guacamole release per LineageOS wiki; was 22.1).
- `KERNEL_IMAGE_NAME` changed to `Image` (matches lineage-24.0 sm8150-common BoardConfigCommon.mk; was `Image-dtb` for 22.1). Fallbacks kept: Image.gz-dtb, Image.gz.
- `DEFCONFIG` changed to fragment list: `vendor/sm8150-perf_defconfig vendor/oplus.config vendor/oplus_non_dynamic.config` (matches lineage-24.0 device trees; was `lineage_sm8150_defconfig`).
- Defconfig step now handles multi-fragment configs via `scripts/kconfig/merge_config.sh -O out -m ...` then `olddefconfig`; single defconfig still uses `make <defconfig>`.
- `LLVM_IAS=1` removed from MAKE_ARGS (stock build.config does not set it). Comment added.
- COMPAT_VDSO check kept/confirmed: after olddefconfig, greps `CONFIG_COMPAT_VDSO|CONFIG_VDSO`; if `CONFIG_COMPAT_VDSO=y` installs `gcc-arm-linux-gnueabi` and adds `CROSS_COMPILE_ARM32=arm-linux-gnueabi-` (conditional, no guess).
- Extra config flags (`CONFIG_INITRAMFS_IGNORE_SKIP_FLAG=y`, `CONFIG_PROC_CMDLINE_APPEND_ANDROID_FORCE_NORMAL_BOOT=y`) kept as safety check/verify (on 24.0 they come from `vendor/oplus_non_dynamic.config`; harmless to ensure).
- Zip artifact upload uses `if: always()` + glob path + `if-no-files-found: warn` (build.log already `if: always()`).

### 2026-12-10 — Step 3: AnyKernel3 packaging fixes

- After clone, workflow prints original `BLOCK/IS_SLOT_DEVICE/RAMDISK_COMPRESSION/PATCH_VBMETA_FLAG` lines from `anykernel.sh`.
- Sets `BLOCK=auto;` and `IS_SLOT_DEVICE=auto;` using exact upstream syntax (uppercase, semicolons) verified by inspecting current `osm0sis/AnyKernel3` template.
- Prints patched lines.
- Added verification step that FAILS build if `device.name1=guacamole` or `do.devicecheck=1` is not present in final `anykernel.sh`.

### 2026-12-10 — Step 4: Validation

- YAML: `python3 yaml.safe_load` => YAML_OK.
- shellcheck: installed (`pkg install -y shellcheck`, v0.10.0/0.12.0 package) and run on extracted run blocks (GHA templates stripped for analysis) => all 8 run blocks OK.
- `git diff` reviewed (see commit/working tree).
- No leftover junk (`./_ak_inspect` not present). No tokens/credentials stored.

### 2026-12-10 — Step 5: Build trigger attempt

- `gh auth status`: not authenticated. `git remote -v`: none. Per rules, cannot push or trigger GitHub Actions.
- Did NOT attempt to authenticate or handle credentials.
- Local preparation completed; manual push/trigger steps written below.

### 2026-12-10 — Step 6/7 status

- Step 5 (CI trigger/poll/fix loop): **BLOCKED** — no `gh` auth and no git remote configured. Cannot trigger workflow or download artifacts. No credentials handled.
- Step 6 (download/verify artifact): **BLOCKED** by Step 5 (no successful CI run/artifact available).
- Step 7 (NEXT.md KernelSU/NetHunter research): completed as `NEXT.md` (research/plan only, no implementation).

## Manual steps required in morning (exact)

1. Push branch and trigger CI (from this repo):
   ```sh
   cd ~/guacamole-kernel-ci
   gh auth login
   git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/guacamole-kernel-ci.git
   git push -u origin ci/baseline
   gh workflow run "Build LineageOS guacamole kernel (baseline)" --ref ci/baseline -f branch=lineage-24.0
   gh run watch --exit-status
   ```
   (If remote already exists, skip `remote add`. If you want repo creation: `gh repo create guacamole-kernel-ci --private --source=. --push` but note that pushes current branch; safer to push `ci/baseline` explicitly.)

2. If the run fails, inspect logs:
   ```sh
   gh run list --branch ci/baseline --limit 5
   gh run view <RUN_ID> --log-failed
   gh run download <RUN_ID> -n build-log -D /tmp/guac-build-log
   ```

3. When it succeeds, download and verify artifact:
   ```sh
   gh run download <RUN_ID> -n guacamole-kernel-zip -D /tmp/guac-artifact
   cd /tmp/guac-artifact
   ls -lh *.zip
   unzip -l *.zip | egrep 'Image|anykernel.sh'
   sha256sum *.zip
   ```
   Expected: zip contains kernel image (`Image` for lineage-24.0, or fallback name) and `anykernel.sh`.

4. Flashing (manual, on device, NOT done by this repo): back up stock boot image first, confirm fastboot/recovery access, flash via AnyKernel3-compatible recovery, keep rollback boot image.

## What works / does not (final local state)
- **Works (locally prepared):** workflow YAML validated; shellcheck passed on run blocks; repo/branch/defconfig/toolchain verified from LineageOS wiki + git remotes + raw device/kernel files; workflow updated for lineage-24.0 baseline; AnyKernel3 syntax/verification added; local `ci/baseline` commit ready.
- **Does not / blocked:** no CI run executed (no gh auth/remote); no built artifact; no runtime build verification on GitHub runner. AnyKernel3 `BLOCK/IS_SLOT_DEVICE=auto` and 24.0 fragment merge need real-runner confirmation.
- **Artifact location:** none locally. After CI success it will be in GitHub Actions artifact `guacamole-kernel-zip` (and `build-log`).

