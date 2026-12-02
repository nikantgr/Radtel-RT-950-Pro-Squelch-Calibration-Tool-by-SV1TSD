# **⚠️ IMPORTANT WARNINGS — READ BEFORE PROCEEDING**

**⚠️ This tool writes to the radio's internal flash, where factory calibration is stored. A failed or interrupted write can corrupt calibration or other factory settings. The radio could malfunction or become unusable.**

**⚠️ Check your radio model and installed firmware against the supported list below before clicking FLASH or Restore. Compatibility is never guaranteed, even when the model and firmware version appear to match.**

**⚠️ Make an original backup before your first write. Keep the BIN and its ZIP somewhere safe. Use only a backup from that same radio when restoring. A backup can help you recover your settings, but recovery is never guaranteed.**

**⚠️ Charge the radio first. Keep it powered on and the USB cable connected until writing and verification finish.**

**⚠️ This is an unofficial tool and comes with no warranty. You use it at your own risk. I accept no liability for damage, malfunction, lost settings or calibration, or a radio that becomes unusable. Radtel and Bajeton do not support this tool.**

---

# Radtel RT-950 Pro Squelch Calibration Tool by SV1TSD

Use this Windows app to adjust how strong a signal needs to be before your radio lets you hear it. It supports the **Radtel RT-950 Pro** and **Bajeton BJ9000** running stock **V0.30**, **RedOctober**, or **RedOctober Stealth**. Check your radio's firmware version before writing.

## 1. Connect the radio and make a backup

1. Turn the radio on normally and connect it with its USB programming cable. Close CHIRP or any other programming app.
2. Open [rt950-squelch-gui.exe](rt950-squelch-gui.exe). Select the radio's **COM port**. If you are unsure which one it is, unplug and reconnect the cable, then click **Refresh** to see which port appears.
3. Click the green **Backup** button and choose a folder. The app reads the radio twice and fills in the table when the reads match.
4. Keep the **BIN** and its matching **ZIP** somewhere safe. The name looks like `Squelch-backup-spi-01122026-143507.bin`, meaning 1 December 2026 at 14:35:07 local time. Keep a separate original backup for each radio.

Use the BIN when opening or restoring a backup. If you only have the ZIP, extract the BIN first. You can use **Open backup** to look at the saved values without connecting a radio.

## 2. Adjust SQL 1

**Open** is how strong the signal needs to be before the speaker turns on. **Close** is how weak the signal needs to get before the speaker turns off again. Keep **Open higher than Close** so a fading signal doesn't make the speaker cut in and out.

Start with **SQL 1**. Leave **Unlock** checked for automatic Close. When you edit Open, the app sets Close to **Open minus 4** for that row. Rows you leave alone keep their existing values. SQL 0 is displayed for reference.

For example, if your radio shows **Open 72 / Close 68**, try setting **Open to 70**. Close becomes **66**. This makes SQL 1 easier to open for a weak station. Test on a single frequency with scanning stopped. If background noise starts opening the speaker, raise Open slightly.

To set Close yourself, **uncheck Unlock** and read the explanation that appears. **Revert edits** puts the last loaded values back in the table.

### Recommended starting values

The **Current Open / Close** column shows the values we used as a reference. Your radio may show different numbers after you click **Backup**. Use that backup to see exactly what your radio started with.

| SQL | Current Open / Close | Suggested Open / Close |
| ---: | ---: | ---: |
| 0 | 0 / 0 | 0 / 0 | Fully open |
| 1 | 89 / 85 | **50 / 46** |
| 2 | 91 / 87 | **87 / 83** |
| 3 | 93 / 89 | **90 / 86** |
| 4 | 95 / 91 | **92 / 88** |
| 5 | 97 / 93 | **95 / 91** |
| 6 | 99 / 95 | **97 / 93** |
| 7 | 101 / 97 | **100 / 96** |
| 8 | 103 / 99 | **102 / 98** |
| 9 | 105 / 101 | **105 / 101** |

- **Try SQL 1 first.** Leave **Unlock** checked and enter **50** in the Open cell. Close will become **46** automatically. After writing, select **SQL 1** on the radio and listen to a weak station on one frequency with scanning stopped.
- **To try the full table**, enter the first number from each **Suggested Open / Close** pair in the Open column for SQL 1–9. The app fills in the second number when you edit a row. Check both numbers in the preview before clicking **FLASH**.
- **SQL 0 stays fully open.** Use it when you want to hear everything, including background hiss.
- **If the speaker opens on noise**, raise Open by one or two points on the level you tested and let the app update Close. These values are a starting point for the shared squelch table. The right setting depends on your radio and local noise.

## 3. Write the new values

1. Click the red **Apply changes** button and read the preview.
2. Choose **Backup** if you want to save the current settings first. The preview stays open afterward. **Cancel** returns to the table.
3. Click **FLASH** when you are ready. It writes directly, without making another backup. Keep the radio powered and the cable connected while the app writes and verifies the result.
4. When the app reports success, turn the radio off and back on. On the radio, select the SQL level you changed and try the same weak station again.

An interrupted write can affect other factory settings stored in the same part of flash. If a write fails, keep the original backup and check what the app reports before attempting another write.

## How to undo your changes

1. Click **Open backup** and select the original BIN from this radio, or click **Restore** to choose a file if none is open.
2. Click **Restore** if you opened the backup first. The app uses that file and shows which SQL values will change.
3. Follow the prompts to save the current settings and restore the old squelch values. Turn the radio off and back on after verification.

Restore replaces the saved SQL 1–9 values and checks that the rest of the factory data matches the radio.

## Copyright and Licensing

Copyright © 2026 Nikos Kantarakias.

Unless explicitly stated otherwise, all original contributions, modifications, documentation, and other materials created by me in this repository are reserved by their respective copyright holder(s).

No permission is granted to redistribute, modify, commercially exploit, or create derivative works from my original materials without prior written permission.

This repository may contain original firmware components, manufacturer-provided firmware, or other third-party materials. Such materials remain the property of their respective copyright holders and are not relicensed by this project.

This is an unofficial, independent project. It is not affiliated with, endorsed by, or supported by any manufacturer or other third-party rights holder whose products or materials may be referenced here.
