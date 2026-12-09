# guacamole-kernel-ci

Local-only GitHub Actions workflow to build a **baseline (unmodified)** LineageOS 22.1 kernel for the OnePlus 7 Pro (`guacamole`, sm8150) on an x86_64 GitHub runner. No kernel source/config is modified.

## What it does
- Clones `LineageOS/android_kernel_oneplus_sm8150` at the selected branch (`lineage-22.1` by default).
- Uses AOSP `clang-r383902` (x86_64) from the Android prebuilts repo (commit `fcce3268397ce68ee36f9c52f3a55630897328b3`).
- Builds out-of-tree (`O=out`, `ARCH=arm64`) with `lineage_sm8150_defconfig` plus the guacamole extra flags:
  - `CONFIG_INITRAMFS_IGNORE_SKIP_FLAG=y`
  - `CONFIG_PROC_CMDLINE_APPEND_ANDROID_FORCE_NORMAL_BOOT=y`
- Packages `Image-dtb` (fallback: `Image.gz-dtb`) into an AnyKernel3 flashable zip.
- Uploads `build.log` (always) and the zip as workflow artifacts.

## How to push this repo to GitHub (you do this manually)
1. Create a new **empty** GitHub repository (do not add a README/license from the web UI).
2. From this folder:
   ```sh
   cd ~/guacamole-kernel-ci
   git init
   git add .
   git commit -m "Add guacamole kernel CI workflow"
   git branch -M main
   git remote add origin <YOUR_GITHUB_REPO_URL>
   git push -u origin main
   ```
   (Use your own GitHub URL/credentials; this workspace does not push or authenticate.)

## How to run the workflow
1. On GitHub, open your repo → **Actions**.
2. Select **"Build LineageOS guacamole kernel (baseline)"**.
3. Click **Run workflow**, confirm the `branch` input (default `lineage-22.1`), then run.

## Where the zip appears
- In the workflow run page → **Artifacts**:
  - `guacamole-kernel-zip` → contains `guacamole-lineage-baseline-<YYYYMMDD>.zip`
  - `build-log` → contains `build.log` (uploaded even on failure)

## Notes / safety
- This only builds and packages; it does **not** flash anything.
- Before flashing on a device: back up stock `boot.img`, confirm fastboot/recovery access, and keep a rollback path.
- The workflow is intentionally baseline-only (no patches/config changes beyond the guacamole BoardConfig flags listed above).
