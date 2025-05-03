# 🔧 Firmware Enhancements & Feature Guide

This page documents new features, improvements, and behavioral changes introduced in the **custom beta firmware** compared to the official Radtel firmware. Use this as a reference to understand how to access or benefit from the latest capabilities.

**🚨 IMPORTANT BETA 32 UPDATE NOTICE (Based on Official v3.15): 🚨**

*   **BACKUP REQUIRED:** If you are coming from a firmware version *before* official Radtel v3.15 **AND** you have **NOT** used Radtel CPS v1.22 or higher yet, **YOU MUST BACKUP YOUR SETTINGS (Codeplug) USING Radtel CPS v1.21 *BEFORE* FLASHING BETA 32.**
*   **v3.15 Base:** Beta 32 uses the official Radtel v3.15 firmware as its base. This introduces significant changes, notably the expansion of RX Group Lists from 16 contacts to 128. **Failure to follow Radtel's recommended codeplug update procedure when moving to a v3.15 base (official or beta) can lead to data corruption, especially in RX groups.** Consult Radtel's instructions for migrating your codeplug to the v3.15 structure using CPS v1.22+.
*   **Direct Flash from Official 3.15:** If you have already successfully updated to *official* Radtel v3.15 and are using it without issues, you can flash Beta 32 directly.
*   **Missing Official Features:** Note that Beta 32 does *not* yet include all features from the official v3.15 release. Specifically, the official v3.15 spectrum updates and the "green LED on DMR activity" feature are **not present** in this beta version.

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
- Modulation type (FM/AM) is retained unless switching to Airband, which forces AM.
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

### ⚡ 5. New Hotkey Options (Beta 32+)

**Purpose:**
Assign new functions to programmable keys via the radio menu (`Settings` -> `Key Function`) or CPS.

**New Options:**
- **Next Zone:** Activates the next programmed zone that contains channels. Useful for quickly cycling through zones.
- **Send DTMF:** Opens the "DTMF Select" menu, allowing you to choose one of the 16 pre-programmed DTMF strings for transmission.
    - **Quick Transmit:** While in the "DTMF Select" menu, press the **Green Key** to immediately transmit the highlighted DTMF string.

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

---

### 🔍 Scanner Enhancements

-   **New "Scan Continue" behavior:** Sets how long the scanner waits after signal loss before continuing. `0` for infinite.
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
    -   **⚠️ ACTION REQUIRED:** You **MUST REBIND** the Green Key Long Press function via the radio menu (`Settings` -> `Key Function`) after installing Beta 32. The previous setting value will now correspond to a *different* function, so reset it to your desired action.
-   **Menu Key in DMR Dial:** When on the DMR Dial screen (manual TG/PC entry), pressing the **Menu key** now acts as a quick confirmation/initiation key, similar to pressing PTT, without needing to reach for the PTT button.

---

###  ZONE Zone Editing Improvements (Beta 32+)

-   When editing channels within a zone using the radio menu:
    -   Empty channel slots will now display `Empty-XXXX` (where XXXX is the channel number).
    -   Channels that have been programmed but lack a name (Alias) will now display `No Alias`. This helps distinguish empty slots from programmed-but-unnamed channels.

---

## 🛠️ Fixes and Compatibility

-   **Fixed bugs in contact saving, call logs, address book lookups, zone editing, and SMS behavior.**
-   **No need to revert to official firmware for DMR updates anymore** (Beta 20+).
-   Visual bugs in character rendering (foreign characters, key symbols) have been fixed.
-   Spectrum calibration no longer wipes when using Radtel tuning tools.
-   **CPS Compatibility (Beta 32+):**
    -   As noted in Scanner Enhancements, the "Scan Return" setting in CPS 1.22 and earlier is ignored. Configure via radio.
    *   Reading from the radio using **CPS 1.22 or earlier** may generate an error if you have assigned any of the *new, non-official* custom beta functions (like "Next Zone", "Send DTMF") to programmable keys.
        *   **Workaround:** Temporarily unbind these custom functions from your keys before reading with older CPS versions. You can reassign them later. This limitation may be addressed in future beta releases.
-   **Radtel Bug Fixes (Beta 32+):**
    -   Fixed an issue where the incorrect DMR Color Code (CC) was sometimes displayed on incoming signals.
    -   Fixed an issue where the wrong DMR Color Code (CC) audio could sometimes be heard when *not* in promiscuous mode (i.e., when filtering by CC).
    -   Fixed issues in the radio's zone channel editing menu where toggling channels could affect the wrong entry or cause duplicate entries to appear.
    -   Fixed DMR alert tones sometimes not playing correctly when entering or exiting a call.

---

## ⚠️ Notes & Known Limitations

-   Some features like DMR dual TS in promiscuous scan are not available due to base firmware restrictions.
-   Scan speeds below 200ms may reduce detection sensitivity due to RFI from screen redraws.
-   If using Radtel CPS software, switching zones may reset channel B's state (behavior might vary depending on CPS version and firmware interaction).
-   Beta 32 does *not* include the official v3.15 spectrum updates or the green LED DMR activity indicator.

---

## List of Changed/Added Sections based on Beta 32 Update:

1.  **Added Top Warning:** A new prominent warning section (`🚨 IMPORTANT BETA 32 UPDATE NOTICE...`) was added at the beginning explaining the v3.15 base, backup requirements, RX group changes, and missing official features.
2.  **New Features - Section 5 Added:** A new section (`⚡ 5. New Hotkey Options (Beta 32+)`) was added to detail the "Next Zone" and "Send DTMF" hotkey functions, including the Green Key quick transmit for DTMF.
3.  **Behavioral Changes - Scanner Enhancements Modified:**
    *   Added a note clarifying that "Last CH on Scan Return" is now radio-only, ignoring CPS setting.
    *   Added details about the new "Scanner Block List" feature (Side Key 1 usage).
    *   Added the "Quick Exit to Last Found" feature using the Green Key.
4.  **Behavioral Changes - Key Behavior Changes Section Added:** A new section (`⌨️ Key Behavior Changes (Beta 32+)`) was added to cover:
    *   The change to the Green Key Long Press functionality and the requirement to rebind it.
    *   The new behavior of the Menu key in the DMR Dial screen.
5.  **Behavioral Changes - Zone Editing Improvements Section Added:** A new section (` ZONE Zone Editing Improvements (Beta 32+)`) was added describing the new placeholder text (`Empty-XXXX`, `No Alias`) in the zone channel editor.
6.  **Fixes and Compatibility Modified:**
    *   Added specific subsection `CPS Compatibility (Beta 32+)` detailing the Scan Return setting move and the key binding error/workaround with older CPS versions.
    *   Added specific subsection `Radtel Bug Fixes (Beta 32+)` listing the fixes for incorrect CC display/play, zone channel editing bugs, and DMR alert tones.
7.  **Notes & Known Limitations Modified:** Added a specific point reiterating that Beta 32 lacks certain official v3.15 features (spectrum, green LED).