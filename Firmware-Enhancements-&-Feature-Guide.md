# 🔧 Firmware Enhancements & Feature Guide

This page documents new features, improvements, and behavioral changes introduced in the **custom beta firmware** compared to the official Radtel firmware. Use this as a reference to understand how to access or benefit from the latest capabilities.

**🚨 IMPORTANT BETA 34 UPDATE NOTICE (Based on Official v3.16): 🚨**

*   **PRIOR UPDATE RECOMMENDED:** Beta 34 assumes you have previously upgraded to either a custom beta firmware version Beta 32 or newer, OR official Radtel firmware v3.15 or newer. If you are coming from a firmware version *before* official Radtel v3.15 (and have not used Radtel CPS v1.22+), please refer to the Beta 32 update notice regarding initial codeplug backup and migration to the v3.15+ structure (details typically found with previous beta release notes).
*   **v3.16 Base:** Beta 34 uses the official Radtel v3.16 firmware as its base. This means it inherits changes from v3.15 (e.g., RX Group Lists expanded to 128 contacts) and v3.16. **Failure to follow Radtel's recommended codeplug update procedure when moving to a v3.15+ base (official or beta) can lead to data corruption, especially in RX groups.** Consult Radtel's instructions for migrating your codeplug.
*   **Direct Flash from Beta 32+/Official 3.15+:** If you have already successfully updated to *official* Radtel v3.15/v3.16 or a custom beta firmware (Beta 32 or newer) and are using it without issues, you can flash Beta 34 directly.
*   **Excluded Official v3.16 Features:** Beta 34 selectively incorporates features from the official v3.16 base. The following official v3.16 features are **intentionally excluded** from this beta due to issues or undesirable behavior in their official implementation:
    *   The "Carrier LED" feature (reported as buggy, e.g., latches on Tier 3 data transmissions).
    *   Certain DMR logic changes introduced in official v3.16 (these were found to make DMR scanning significantly less effective and increase latency for receiving calls).
*   **Features from v3.15:** If you are tracking features from official v3.15, note that their inclusion in Beta 34 depends on their status in the v3.16 base and whether they were part of the excluded logic above. See "Notes & Known Limitations" for any carried-over missing features from previous official versions.

---

## 🆕 New Features

### 📁 1. Extra 10 Menu

**Access:**
`Menu` → `Extra 10`

**Purpose:**
A central location for advanced and experimental settings not found in the original firmware.

**Key Options:**
- **TX Backlight:** Turns off the screen backlight automatically after 5 seconds of transmitting.
- **Voltage Show:** Displays battery voltage numerically instead of using a graphical meter.
- **Pre-TOT Warning:** Audible alert before TOT (Time-Out Timer) expiration.
- **Live CTCSS Scanner:** Scans live CTCSS tones on a signal.
- **DMR Scan Speed 06 (Beta 34+):** Reintroduces configurable DMR scan speed. The official firmware often defaults to 400ms; this setting allows adjustment, potentially for faster DMR scanning if desired.

---

### 🗂️ 2. Promiscuous Mode Indicator

**Improved UI Behavior:**
When promiscuous mode is enabled in DMR:
- A small `P` icon appears at the bottom of the screen.
- Toggling promiscuous mode updates the display immediately.

**Original Firmware:**
No visible indication; changes did not reflect reliably on the UI.

---

### 📡 3. Frequency/VFO Mode Enhancements

**New Behaviors:**
- Frequency offset is now preserved when tuning by keys or scanning.
- Modulation type (FM/AM) is retained.
- You can now enter a full frequency or channel number by key input (e.g., typing `33` jumps to `0033`).
- Red key deletes the last entered digit while editing frequency.

**DMR Defaults:**
- Switching to DMR in VFO mode now enables Promiscuous mode automatically.

---

### 📶 4. Spectrum Scanner Improvements

**Navigation Tips:**
- **PTT:** Exits spectrum mode and sets frequency to the one under the cursor.
- **Up/Down:** Skips “stuck” RX frequencies.
- **Long Up/Down:** Moves the cursor faster.
- **Side Key 1:** Long press to completely clear the blacklist.
- **Exit Spectrum:** Clears the blacklist automatically.

**Thresholds:**
- You can fine-tune the RSSI trigger threshold (e.g., set to 25 and adjust). Thresholds affect squelch behavior and may vary by level.

---

### ⚡ 5. New Programmable Key Functions (Beta 32+)

**Purpose:**
Assign new functions to programmable keys via the radio menu (`Settings` -> `Key Function`) or CPS.

**New Options:**
- **Next Zone:** Activates the next programmed zone that contains channels. Useful for quickly cycling through zones.
- **Send DTMF:** Opens the "DTMF Select" menu, allowing you to choose one of the 16 pre-programmed DTMF strings for transmission.
    - **Quick Transmit:** While in the "DTMF Select" menu, press the **Green Key** to immediately transmit the highlighted DTMF string.

---

### 📡 6. Frequency Monitor (Beta 34+)

**Purpose:**
A powerful, autonomous frequency capture tool, building upon the concept of "Frequency Detect." Assign "Frequency Monitor" to a programmable key to use it.

**Access:**
Assign "Frequency Monitor" to a programmable key via `Settings` -> `Key Function`.

**Operation:**
- **Exiting & Tuning:**
    - **Menu Key:** Exits the monitor and tunes the VFO to the *last detected* frequency.
    - **Red Key:** Exits the monitor.
    - **Long Press Red Key:** Force exits the monitor from any screen/mode within this feature.
- **Scanning Control:**
    - **`*` Key:** Changes the time spent on each frequency before moving to the next (dwell time).
    - **`#` Key:** Toggles between broad band scans: 136-174 MHz and 400-480 MHz.
    - **Long Press `#` Key:** Selects narrower band segments for more focused scanning.
- **Captured Frequency List:**
    - **Green Key:** Opens the list of captured frequencies, showing a count of occurrences for each.
        - **In List - Green Key:** Toggles the display for selected entry between frequency and detected subtone (CTCSS/DCS).
        - **In List - Menu Key:** Selects the highlighted frequency, exits the monitor, and tunes the VFO to it.
        - **In List - Red Key:** Exits the captured frequency list (may return to monitor or main screen depending on prior state).
        - **In List - `*` Key:** Refreshes the list with any newly captured frequencies since it was last opened.
        - **In List - Long Press Side Key 1:** Deletes the highlighted frequency from the captured list.
        - **In List - Long Press Side Key 2:** Deletes *all* frequencies from the captured list.
- **Safeguards:**
    - **PTT Button:** Transmitting is prevented while the Frequency Monitor is active to avoid accidental cancellation.
    - **Long Press `*` Key:** Enables the key lock to prevent accidental key presses from interrupting the monitor.
- **Data Saving:** The list of captured frequencies is saved to persistent memory (SPI flash) only when you exit the Frequency Monitor feature normally (e.g., via Menu key or Red key, not via a force exit or power cycle during operation).

---

## 🔄 Behavioral Changes

### 📍 Dual VFO Enhancements

- Dual Standby icon changed from `D` to `DW` for clarity.
- Channel memory is now separated per VFO area (A/B), even within the same zone.
- Setting both VFOs to the same zone no longer syncs channel numbers.
- Area indicators now show when in Single VFO display.

---

### 🔢 Numeric Navigation

**Improved Usability:**
- In most screens, you can jump by typing a number and pressing `Menu`.
- The red key erases the last digit entered.

---

### 📨 SMS Improvements

- Several fixes for SMS sending and receiving bugs.
- Call logs now show both `From` and `To` IDs (useful for promiscuous mode).
- Promiscuous DMR IDs now properly appear in the call log.
- **Call Log Display Toggle (Beta 34+):** While viewing the Call Log, press the **`*` Key** to switch the display for the selected entry between its DMR ID and the associated Callsign (if found in your contacts).

---

### 🔍 Scanner Enhancements

-   **New "Scan Continue" behavior:** Sets how long the scanner waits after signal loss before continuing. `0` for infinite. Never resume after signal loss.
-   **"Scan Dwell":** Controls how long RX stays on an active frequency before continuing scan.
    -   `0` dwell = RX continues until signal loss.
    -   Key press (Up/Down) skips.
-   **Scan End:** Moved to its own menu; no longer tied to TO/CO scan modes.
-   **"Last CH" on Scan Return:** Resumes on the last found frequency/channel after scan ends. **(Note Beta 32+):** This setting is now configured **only via the radio menu**. The setting in CPS versions 1.22 and earlier is ignored by this firmware. Please update your preference directly on the radio if you previously used this feature.
-   **Scanner now checks both DMR Time Slots (TS)** during scan (Promiscuous mode still single TS due to firmware limits).
-   Improved UI responsiveness and accuracy.
-   **Scanner Block List (Beta 32+):**
    -   **Block:** Short press **Side Key 1** while scanning to temporarily block the current frequency/channel. Up to 256 entries supported per scan session.
    -   **Clear Block List:** Long press **Side Key 1** while scanning to clear all blocked entries.
    -   **Auto Clear:** The block list is automatically cleared when you exit the scanner.
-   **Quick Exit to Last Found (Beta 32+):** Press the **Green Key** while scanning to immediately exit the scanner and tune to the last active frequency/channel found.

---

### ⌨️ Key Behavior Changes (Beta 32+)

-   **Green Key Long Press:** The Green Key Long Press function now inherits all assignable actions available to other programmable keys (Side Keys, P1/P2 if applicable).
    -   **⚠️ ACTION REQUIRED (If upgrading from pre-Beta 32):** You **MUST REBIND** the Green Key Long Press function via the radio menu (`Settings` -> `Key Function`) after installing Beta 32 or newer for the first time. The previous setting value will now correspond to a *different* function, so reset it to your desired action.
-   **Menu Key in DMR Dial:** When on the DMR Dial screen (manual TG/PC entry), pressing the **Menu key** now acts as a quick confirmation/initiation key, similar to pressing PTT, without needing to reach for the PTT button.
-   **PTT Behavior Outside Main Screen (Beta 34+):** Improved handling of the PTT key when used outside the main operating screen (e.g., in menus). It now more consistently respects the "Main PTT TX" and "Secondary PTT" settings configured in the CPS/radio menu for transmit VFO selection.

---

### Zone Editing Improvements (Beta 32+)

-   When editing channels within a zone using the radio menu:
    -   Empty channel slots will now display `Empty-XXXX` (where XXXX is the channel number).
    -   Channels that have been programmed but lack a name (Alias) will now display `No Alias`. This helps distinguish empty slots from programmed-but-unnamed channels.

---

## 🛠️ Fixes and Compatibility

-   Fixed bugs in contact saving, call logs, address book lookups, zone editing, and SMS behavior (various beta versions).
-   No need to revert to official firmware for DMR updates anymore (Beta 20+).
-   Visual bugs in character rendering (foreign characters, key symbols) have been fixed (various beta versions).
-   Spectrum calibration no longer wipes when using Radtel tuning tools.
-   **CPS Compatibility (Beta 32+):**
    -   As noted in Scanner Enhancements, the "Scan Return" setting in CPS 1.22 and earlier is ignored. Configure via radio.
    *   Reading from the radio using **CPS 1.22 or earlier** may generate an error if you have assigned any of the *new, non-official* custom beta functions (like "Next Zone", "Send DTMF", "Frequency Monitor") to programmable keys.
        *   **Workaround:** Temporarily unbind these custom functions from your keys before reading with older CPS versions. You can reassign them later.
-   **Radtel & Firmware Bug Fixes:**
    -   Fixed an issue where the incorrect DMR Color Code (CC) was sometimes displayed on incoming signals (Pre-Beta 34).
    -   Fixed an issue where the wrong DMR Color Code (CC) audio could sometimes be heard when *not* in promiscuous mode (i.e., when filtering by CC) (Pre-Beta 34).
    -   Fixed issues in the radio's zone channel editing menu where toggling channels could affect the wrong entry or cause duplicate entries to appear (Pre-Beta 34).
    -   Fixed DMR alert tones sometimes not playing correctly when entering or exiting a call (Pre-Beta 34).
    -   **(Beta 34+):** Added mitigations to reduce/prevent the Radtel "silent RX" DMR bug, where the radio might be in a call but no audio is played.
    -   **(Beta 34+):** Fixed an issue where an invalid DMR ID (sometimes returned by the DMR firmware) could cause garbled text on the DMR screen. An `INVALID!` message is now displayed instead.

---

## ⚠️ Notes & Known Limitations

-   Scan speeds below 200ms may reduce detection sensitivity due to RFI from screen redraws.
-   If using Radtel CPS software, switching zones may reset channel B's state (behavior might vary depending on CPS version and firmware interaction).
-   **Excluded/Missing Official Features:** Beta 34 is based on official Radtel v3.16 but intentionally excludes certain v3.16 features like the "Carrier LED" and some specific DMR logic changes due to issues found in their official implementation (see the `🚨 IMPORTANT BETA 34 UPDATE NOTICE` at the top for details). Additionally, features noted as missing in previous custom beta versions based on official v3.15 (e.g., official v3.15 spectrum updates, "green LED on DMR activity") may still not be present in Beta 34 if they were not integrated into the v3.16 base used by this beta or if they were part of the intentionally excluded logic. Always refer to specific beta release notes for the most current details.