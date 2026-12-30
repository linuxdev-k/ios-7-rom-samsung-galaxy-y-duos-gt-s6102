# ios-7-rom-for-samsung-gts-1602
iOS 7 (JoyOS V1.2.4 / CM7.2) custom ROM ported from GT-S5360 to Samsung Galaxy Y Duos (GT-S6102 / torino), bundled with an RFS-patched Compact2 kernel, symlink-free RFS binaries, and a CWM-compatible installer.


# iOS 7 Custom ROM (JoyOS V1.2.4 / CM7.2) for Samsung Galaxy Y Duos (`GT-S6102`)

An iOS 7-themed Android 2.3.7 (Gingerbread / CyanogenMod 7.2) custom ROM ported from the single-SIM Samsung Galaxy Y (`GT-S5360`) to the **Samsung Galaxy Y Duos (`GT-S6102` / `torino`)**, complete with a custom RFS-patched kernel + recovery package and an RFS-compatible ROM installer.

---

## 📦 Files Included
1. **`Compact2_RFS_Boot_v2.zip`** *(In Repository)* — Custom CM7 kernel + embedded Compact Recovery (CWM v5.0.2.8), repacked with an RFS-patched LZMA ramdisk.
2. **`iOS7_GTS6102_RFS_Complete.zip`** *(In [Releases](../../releases))* — The ported iOS 7 (JoyOS V1.2.4) ROM with all symlinks converted to physical files and an RFS-compatible Edify installer.

---

## 📲 Installation Process (Flashing on `GT-S6102`)

> ⚠️ **Disclaimer:** FLASHING CUSTOM ROMS CARRIRES RISK , VOIDS YOUR WARRENTY ,MAY BRICK YOUR DEVICE . I AM NOT REPONSIBLE TO ANY DAMAGE DONE TO YOUR DEVICE. FOLLOW THIS GUIDE IF UR ONLY CONFIDENT IN DOING THIS. 

### Prerequisites
* A **Samsung Galaxy Y Duos (`GT-S6102`)**
* A **microSD card** formatted as `FAT16` or `FAT32`
* *(Note: If your phone is still on Samsung's stock `<3e>` recovery, boot temporary CWM first before flashing the files below).*

### Step-by-Step Flashing Guide
1. **Download the two files:**
   * Download **`Compact2_RFS_Boot_v2.zip`** from the main repository files.
   * Download **`iOS7_GTS6102_RFS_Complete.zip`** from the **https://github.com/linuxdev-k/ios-7-rom-for-samsung-gts-1602/releases/tag/v1.0** page.(only the complete .zip is required)
    
2. **Copy both files to your SD card:**
   * Place **`Compact2_RFS_Boot_v2.zip`** and **`iOS7_GTS6102_RFS_Complete.zip`** onto the root of your microSD card.
     
3. **Boot into Recovery Mode:**
   * Power off the phone completely, then press and hold **`Volume Up + Home + Power`** together until Recovery loads.
     
4. **Flash the Kernel & Compact Recovery (`Compact2_RFS_Boot_v2.zip`):**

5.  * Select **install zip from sdcard** → **choose zip from sdcard** → **`Compact2_RFS_Boot_v2.zip`** → **Yes**.
   * Once complete, go to **advanced** → **Reboot Recovery** so the updated RFS kernel and Compact Recovery load.
     
6. **Flash the iOS 7 ROM (`iOS7_GTS6102_RFS_Complete.zip`):**
   * In Compact Recovery, select **install zip from sdcard** → **choose zip from sdcard** → **`iOS7_GTS6102_RFS_Complete.zip`** → **Yes**.
   * *(The installer automatically remounts `/system`, `/cache`, and `/data` as `rfs`, formats old files, extracts the ROM, creates executable binaries, and sets permissions).*
     
7. **Reboot & Initial Setup:**
   * Once it displays **`Done!`** and **`Install from sdcard complete`**, select **reboot system now**.
   * Wait **3–5 minutes** for the first boot to finish building the Dalvik cache.
   * When prompted on the home screen, choose **`iLauncher`** (check *Use by default*) for the iOS 7 interface.
   * *(Optional)* Open **Theme Chooser** from the app drawer, apply the included iOS/ICS theme, and reboot once to theme the status bar.

---
