# Lunaris 16.2 builder — Xiaomi Redmi Note 9 Pro Max (miatoll)

Builds **Lunaris 16.2 (Android 16)** for `miatoll` on GitHub Actions / Blacksmith.

## Repos used (`miatoll.xml`)

| Path | Repo | Branch |
|---|---|---|
| `device/xiaomi/miatoll` | Saamitk/android_device_xiaomi_miatoll | `16.2-lunaris` |
| `vendor/xiaomi/miatoll` | Saamitk/android_vendor_xiaomi_miatoll | `16.2` |
| `kernel/xiaomi/sm6250` | Saamitk/kernel_xiaomi_sm6250 | `16.2` |
| `device/xiaomi/miuicamera-miatoll` | Saamitk/android_device_xiaomi_miuicamera-miatoll | `16.2` |
| `vendor/xiaomi/miuicamera-miatoll` | Saamitk/android_vendor_xiaomi_miuicamera-miatoll | `17` (only branch) |
| `hardware/xiaomi` | LineageOS/android_hardware_xiaomi | `lineage-23.2` |
| `hardware/sony/timekeep` | LineageOS/android_hardware_sony_timekeep | `lineage-23.2` |
| `vendor/dolby` | AndroidOne-Experience/vendor_dolby | `v1.3` |

Base ROM source: `https://github.com/Lunaris-AOSP/android` branch `16.2`.

> Android 16 = LineageOS **23.2**. Do **not** use `lineage-24.0` (that is Android 17).

## Runner sizing (important)

Android 16 needs ~300-400 GB disk and 32-64 GB RAM. Free Blacksmith allowance is
3,000 2-vCPU-equivalent minutes/month (no card). Bigger runners burn it faster:

| Runner | RAM | Disk | Free allowance burn | Real minutes of free allowance |
|---|---|---|---|---|
| `blacksmith-16vcpu-ubuntu-2404` | 64 GB | 750 GB | 8x | ~375 min (default, recommended) |
| `blacksmith-8vcpu-ubuntu-2404` | 32 GB | 160 GB | 4x | ~750 min (disk is tight) |
| `blacksmith-4vcpu-ubuntu-2404` | 16 GB | 80 GB | 2x | ~1500 min (disk too small) |
| `ubuntu-latest` | 7-16 GB | 14-90 GB | GitHub free | debug only, will run out of disk |

The first cold build is expected to take ~1.5-3 h on 16 vCPU including sync.

## How to run

1. Install the Blacksmith GitHub App on the **Builderchatai** org
   (app.blacksmith.sh → connect GitHub org → select this repo). No card needed.
2. GitHub → Actions → **Build Lunaris 16.2 for miatoll** → **Run workflow**.
   Defaults: `blacksmith-16vcpu-ubuntu-2404`, `userdebug`, GMS on, ccache 9 GB.
3. Download the artifact `lunaris-16.2-miatoll-<variant>-<gms>-<run>`.

## Flashing (after unlocking bootloader)

Non-A/B device. From the artifact:

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash recovery recovery.img
# optional if included:
fastboot flash vbmeta vbmeta.img
```

Then boot to recovery → Factory reset → Apply update → Apply from ADB:

```bash
adb sideload <rom>.zip
```

## Notes

- ccache is persisted with `actions/cache` (GitHub limit ~10 GB/repo); first build is cold.
- Lunch target format for Lunaris 16.2 (Android 16): `lineage_miatoll-bp4a-<variant>` (from Lunaris README).
- `userdebug` uses test-keys; add your own signing keys later for release builds.
- To go vanilla (no GApps), uncheck `gms` when running the workflow.
