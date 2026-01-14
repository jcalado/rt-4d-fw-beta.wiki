# 🔧 Firmware Enhancements & Feature Guide

This page documents new features, improvements, and behavioral changes introduced in the **custom beta firmware** compared to the official Radtel firmware. Use this as a reference to understand how to access or benefit from the latest capabilities.

**This guide has been updated to include features and fixes up to Beta 40.**

**🚨 IMPORTANT BETA 34 UPDATE NOTICE (Based on Official v3.16): 🚨**

*   **PRIOR UPDATE RECOMMENDED:** Beta 34 assumes you have previously upgraded to either a custom beta firmware version Beta 32 or newer, OR official Radtel firmware v3.15 or newer. If you are coming from a firmware version *before* official Radtel v3.15 (and have not used Radtel CPS v1.22+), please refer to the Beta 32 update notice regarding initial codeplug backup and migration to the v3.15+ structure (details typically found with previous beta release notes).
*   **v3.16 Base:** Beta 34 uses the official Radtel v3.16 firmware as its base. **Failure to follow Radtel's recommended codeplug update procedure when moving to a v3.15+ base (official or beta) can lead to data corruption, especially in RX groups.** Consult Radtel's instructions for migrating your codeplug.
*   **RX Group List Limit (Beta 40):** RX Group Lists now support a maximum of **32 IDs** per group. If a group contains more than 32 IDs, only the first 32 will be used.
*   **Direct Flash from Beta 32+/Official 3.15+:** If you have already successfully updated to *official* Radtel v3.15/v3.16 or a custom beta firmware (Beta 32 or newer) and are using it without issues, you can flash Beta 34 directly.
*   **Excluded Official v3.16 Features:** Beta 34 selectively incorporates features from the official v3.16 base. The following official v3.16 features are **intentionally excluded** from this beta due to issues or undesirable behavior in their official implementation:
    *   The "Carrier LED" feature (reported as buggy, e.g., latches on Tier 3 data transmissions).
    *   Certain DMR logic changes introduced in official v3.16 (these were found to make DMR scanning significantly less effective and increase latency for receiving calls).
*   **Features from v3.15:** If you are tracking features from official v3.15, note that their inclusion in Beta 34 depends on their status in the v3.16 base and whether they were part of the excluded logic above. See "Notes & Known Limitations" for any carried-over missing features from previous official versions.

**🚨 IMPORTANT BETA 38+ DMR FIRMWARE REQUIREMENT: 🚨**

*   **Minimum DMR Firmware Version:** From Beta 38 onwards, the minimum supported DMR firmware version is **1.2.0.16**. Bug reports submitted for Beta 38 or newer that use older DMR firmware versions will not be addressed.

---

## 🆕 New Features

### 📁 1. Extra Menus

**Purpose:**
Central locations for advanced and experimental settings not found in the original firmware.

#### Extra 06 Menu
**Access:** `Menu` → `Extra 06`

**Key Options:**
- **Show Zone Ch (Beta 36+):** Select whether the bottom left channel number on the main screen reflects the global channel number or the channel number within the current zone.

#### Extra 10 Menu
**Access:** `Menu` → `Extra 10`

**Key Options:**
- **TX Backlight:** Turns off the screen backlight automatically after 5 seconds of transmitting.
- **Voltage Show:** Displays battery voltage numerically instead of using a graphical meter.
- **Pre-TOT Warning:** Audible alert before TOT (Time-Out Timer) expiration.
- **Live CTCSS Scanner:** Scans live CTCSS tones on a signal.
- **DMR Scan Speed 06 (Beta 34+):** Reintroduces configurable DMR scan speed. The official firmware often defaults to 400ms; this setting allows adjustment, potentially for faster DMR scanning if desired.
- **PTT Lock (Beta 35+):** Allows disabling the PTT key. Options typically include:
    - **Off:** PTT operates normally.
    - **Key Lock:** PTT is disabled when the keypad is locked.
    - **Always:** PTT is always disabled.

#### Extra Menu - DMR Group Name Resolution (Beta 39+)
**Access:** `Menu` → `Extra`

**Features:**
- **Group Name Display:** If a group ID exists in your contacts list, the group name will be displayed instead of "GID:xxxx".
- **Unknown Caller Indication:** When a caller ID is not found in the address book, "ID not found" will be displayed.

---

### 🗂️ 2. Promiscuous Mode Indicator

**Improved UI Behavior:**
When promiscuous mode is enabled in DMR:
- A small `P` icon appears at the bottom of the screen.
- Toggling promiscuous mode updates the display immediately.

**Original Firmware:**
No visible indication; changes did not reflect reliably on the UI.

![prom_indicator](https://github.com/user-attachments/assets/2c59cdcf-8929-4f7f-9376-c67196fa7696)



---

### 📡 3. Frequency/VFO Mode Enhancements

**New Behaviors:**
- Frequency offset is now preserved when tuning by keys or scanning.
- Modulation type (FM/AM) is retained.
- You can now enter a full frequency or channel number by key input (e.g., typing `33` jumps to `0033`).
- Red key deletes the last entered digit while editing frequency. (See also "Key Behavior Changes" for Beta 35+ enhancements).

**DMR Defaults:**
- Switching to DMR in VFO mode now enables Promiscuous mode automatically.

---

### 📞 4. DMR Dial Screen Enhancements (Beta 38+)

**Access:**
Press the **Green Key** to open the DMR dial screen for manual TG/PC entry.

**New Features:**

#### STICKY Mode
Allows you to temporarily set a dialed ID as the default contact for PTT transmissions without permanently changing your channel configuration.

**Usage:**
1. Enter a TG or PC ID on the dial screen.
2. Press `*` to activate STICKY mode.
3. A small inverted **S** will appear on the bottom right of the screen.
4. The entered ID will now be used as the default contact when pressing PTT on the main screen.
5. Press `*` again to deactivate STICKY mode and restore the original default contact functionality.

#### Save Contact
While on the DMR dial screen, press **Side Key 2** to save the currently entered ID as a new contact in your address book.

---

### 📶 5. Spectrum Scanner Revamp (Beta 36+)

**The spectrum analyzer has undergone a significant overhaul in Beta 36, introducing a multi-screen interface and new scanning capabilities.**

**Purpose:**
A visual tool for scanning a frequency range and identifying active signals.

#### Multi-Screen Navigation (Beta 36+)

The spectrum analyzer now features multiple screens accessible via the **Menu** key. Press Menu to cycle through:

1. **Spectrum Display** - The main scanning view with visual spectrum
2. **Scan Settings** - Configuration options for range scanning and capture
3. **Capture List** - List of detected frequencies (up to 256 entries, shared with Frequency Monitor)
4. **Blocked List** - List of blocked frequencies

#### Squelch Controls

Noise suppression logic has been refactored with three controls for finer squelch adjustment:
- **Noise Suppression Threshold (Nxx):** Sets the signal strength required to open squelch. Represented by sliders on each side of the spectrum display.
- **Noise Floor (Fxx):** Allows raising or lowering the baseline noise floor, which in turn affects the effective Noise Suppression Threshold.
- **Noise Register Check (#):** When enabled, the BK4819 chip's internal noise quality check is used in addition to the Nxx threshold before opening squelch. Toggle with **Long Press Side Key 2**.

#### Display Layout

![spectrum_scanner](https://github.com/user-attachments/assets/ae632686-b6de-4863-88b4-90e7a7ff8f58)

- **Top of Screen:**
    - **Step:** Current frequency step size (1.0, 2.5, 5.0, 6.25, 8.33, 10.0, 12.5, 25.0, 50.0, 100.0 kHz).
    - **Nxx:** Noise suppression threshold value.
    - **Fxx:** Noise floor adjustment value.
    - **Bandwidth:** Narrow (NFM) or Wide (WFM).
    - **Modulation:** FM, AM, SSB.
    - **`#` Icon:** Indicates if BK4819 Noise Register check is active.
    - **`J` Icon:** Indicates if "Jump Mode" for frequency band movement is active.
- **Sides of Spectrum:** Small sliders visually represent the Noise Suppression Threshold (Nxx).
- **Under Spectrum:**
    - An arrow points to the last frequency where a signal was detected.
    - Detected subtone (CTCSS/DCS) is displayed if available.
- **Bottom of Screen:**
    - **Left Value:** Starting frequency of the current scan band.
    - **Middle Value:** Frequency of the last signal detected.
    - **Right Value:** Ending frequency of the current scan band.

#### Scan Settings Screen (Beta 36+)

Press **Up/Down** to select options, **Green** to activate:

| Option | Description |
|--------|-------------|
| **Start range scan** | Enables scanning a wider frequency range than fits on the screen. Configure the range using the "From:" and "To:" options below. |
| **From:** | Starting frequency for range scan. Enter digits 0-9, press Menu to auto-complete (e.g., `144` → `144.000`). |
| **To:** | Ending frequency for range scan. Enter digits 0-9, press Menu to auto-complete. |
| **Capture** | When ON, detected frequencies are added to the Capture List. |
| **Replay** | When OFF, detected frequencies are skipped (provides an audible cue when a range has been "fully" scanned). Only meaningful when Capture is ON; when Capture is OFF, Replay is always ON. |
| **Max dwell** | Sets maximum time squelch remains open on a signal. Set to INF for no limit. |
| **Min dwell** | Sets minimum time a signal must play before it is captured. Set to NONE to capture immediately. |

#### Capture List & Blocked List (Beta 36+)

Both lists share similar key usage:

| Key | Function |
|-----|----------|
| **Green** | Toggle display between frequency and subtone details (Capture List only; Blocked List has no subtone info) |
| **Long Menu** | Go to VFO mode at the selected frequency |
| **Long Side 1** | Delete the selected frequency |
| **Long Side 2** | Delete all frequencies (requires longer press than normal) |
| **Red** | Exit back to the main spectrum screen |

**Note:** The Capture List storage has been increased to 256 entries and is shared with the Frequency Monitor feature.

#### Key Usage - Spectrum Display

| Key | Usage |
|-----|-------|
| `*` (Star) | Cycles through editable fields (Step, Nxx, Fxx, Bandwidth, **Modulation**). |
| Up/Down Arrows | Modifies the selected field's value. When Start Frequency is selected, moves the band up/down. |
| Green | Toggles "Jump Mode" on/off. When active (J icon), Up/Down moves the band by **60** steps. |
| `0`–`9` | Directly enter digits for the Start Frequency. |
| Menu | Cycles between screens (Spectrum, Scan Settings, Capture List, Blocked List). During frequency entry, auto-completes the frequency. |
| `#` (Hash) | Toggles Monitor Mode / Scan Mode. |
| Side Key 1 | **Short press:** Block current signal. **Long press:** Clear block list. |
| Side Key 2 | **Short press (in Scan Mode):** Open squelch on selected frequency. **Long press:** Toggle Noise Register check. |
| Red (in Range Scan) | Exit Range Scan mode and return to traditional monitor mode. |
| PTT | Exit spectrum mode and tune to the last detected frequency. |

#### Beta 37 Spectrum Improvements

- Spectrum no longer renders columns for non-existing frequencies when the scan range doesn't align to the screen width (121 steps).
- DCS subtones are now correctly displayed when captured with the spectrum or frequency monitor.

---

### ⚡ 6. New Programmable Key Functions (Beta 32+)

**Purpose:**
Assign new functions to programmable keys via the radio menu (`Settings` -> `Key Function`) or CPS.

**New Options:**
- **Next Zone:** Activates the next programmed zone that contains channels. Useful for quickly cycling through zones.
- **Send DTMF:** Opens the "DTMF Select" menu, allowing you to choose one of the 16 pre-programmed DTMF strings for transmission.
    - **Quick Transmit:** While in the "DTMF Select" menu, press the **Green Key** to immediately transmit the highlighted DTMF string.

---

### 📡 7. Frequency Monitor (Beta 34+)

**Purpose:**
A powerful, autonomous frequency capture tool, building upon the concept of "Frequency Detect." Assign "Frequency Monitor" to a programmable key to use it.

**Access:**
Assign "Frequency Monitor" to a programmable key via `Settings` -> `Key Function`.

**Operation:**

| Category                | Key / Shortcut                    | Function                                                                      |
|-------------------------|-----------------------------------|-------------------------------------------------------------------------------|
| Assignment              | –                                 | Settings → Key Function → assign “Frequency Monitor” to your programmable key |
| Exiting & Tuning        | `Menu` Key                        | Exit monitor & tune VFO to last detected frequency                            |
|                         | `Red` Key                         | Exit monitor                                                                  |
|                         | Long-press `Red` Key              | Force-exit monitor from any screen or mode                                    |
| Scanning Control        | `*` Key                           | Cycle dwell time (time spent on each frequency)                               |
|                         | `#` Key                           | Toggle broad-band scan (136–174 MHz ↔ 400–480 MHz)                            |
|                         | Long-press `#` Key                | Select narrower band segments for focused scanning                            |
| Captured Frequency List | `Green` Key                       | Open list of captured frequencies (shows count per entry)                     |
|                         | In List – `Green` Key             | Toggle display of selected entry between frequency & subtone (CTCSS/DCS)      |
|                         | In List – `Menu` Key              | Select highlighted frequency, exit monitor & tune VFO to it                   |
|                         | In List – `Red` Key               | Exit captured-frequency list                                                  |
|                         | In List – `*` Key                 | Refresh list with any newly captured frequencies                              |
|                         | In List – Long-press `Side Key 1` | Delete highlighted frequency from the list                                    |
|                         | In List – Long-press `Side Key 2` | Delete all frequencies from the list                                          |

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
- The red key erases the last digit entered. (See also "Key Behavior Changes" for Beta 35+ enhancements).

---

### 📨 SMS Improvements

- Several fixes for SMS sending and receiving bugs.
- Call logs now show both `From` and `To` IDs (useful for promiscuous mode).
- Promiscuous DMR IDs now properly appear in the call log.
- **Call Log Display Toggle (Beta 34+):** While viewing the Call Log, press the **`*` Key** to switch the display for the selected entry between its DMR ID and the associated Callsign (if found in your contacts).
- **Send Failure Behavior (Beta 35+):** If sending an SMS fails, the radio no longer exits to the main screen.
- **Valid ID Check (Beta 35+):** The firmware now checks if the sending ID is valid before attempting to send an SMS.
- **Save Bug Fix (Beta 35+):** Resolved an issue related to saving SMS messages.
- **Group SMS Fix (Beta 40):** Fixed a bug with receiving group SMS messages.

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
-   **Key Lock Fix (Beta 40):** Fixed a bug where the scanner could be interrupted by pressing a key when the key lock was in effect.

---

### ⌨️ Key Behavior Changes (Beta 32+)

-   **Green Key Long Press:** The Green Key Long Press function now inherits all assignable actions available to other programmable keys (Side Keys, P1/P2 if applicable).
    -   **⚠️ ACTION REQUIRED (If upgrading from pre-Beta 32):** You **MUST REBIND** the Green Key Long Press function via the radio menu (`Settings` -> `Key Function`) after installing Beta 32 or newer for the first time. The previous setting value will now correspond to a *different* function, so reset it to your desired action.
-   **Menu Key in DMR Dial:** When on the DMR Dial screen (manual TG/PC entry), pressing the **Menu key** now acts as a quick confirmation/initiation key, similar to pressing PTT, without needing to reach for the PTT button.
-   **PTT Behavior Outside Main Screen (Beta 34+):** Improved handling of the PTT key when used outside the main operating screen (e.g., in menus). It now more consistently respects the "Main PTT TX" and "Secondary PTT" settings configured in the CPS/radio menu for transmit VFO selection.
-   **Red Key Long Press (Dial/DTMF Screens) (Beta 35+):** In the manual frequency dial screen or the DTMF entry screen, a long press of the **Red Key** will now erase the entire input field, rather than just the last digit (which is the behavior of a short press).
-   **Red Key Long Press (Any Menu) (Beta 37+):** Long press the **Red Key** to exit directly to the main screen from any menu, regardless of depth.
-   **Red LED DMR TX Indicator (Beta 37+):** The red LED now provides visual feedback during DMR transmissions:
    -   **Blinks** when attempting to contact a DMR repeater.
    -   **Stays solid** if a connection is made while PTT is still held.
    -   **Turns off** when PTT is released or if the connection to the repeater failed.

---

### 🔆 LCD Contrast (Beta 37+)

-   **Real-time Preview:** The LCD contrast now updates in real-time when scrolling through values in `Basic Set` → `LCD Contrast`.
-   **Automatic Restore:** Cancelling the change, pressing PTT, or allowing the exit timer to expire will restore the contrast to its original setting.
-   **No Reboot Required:** A reboot is no longer required for contrast changes to take effect.

---

### Zone Editing Improvements (Beta 32+)

-   When editing channels within a zone using the radio menu:
    -   Empty channel slots will now display `Empty-XXXX` (where XXXX is the channel number).
    -   Channels that have been programmed but lack a name (Alias) will now display `No Alias`. This helps distinguish empty slots from programmed-but-unnamed channels.

---

## 🛠️ Fixes and Compatibility

-   Fixed bugs in contact saving, call logs, address book lookups, zone editing, and SMS behavior (various beta versions, including Beta 35 fixes for SMS saving and sending).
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
    -   **(Beta 34.1 Fix):** The screen is now properly cleared after entering the boot password.
    -   **(Beta 34.1 Fix):** Corrected an original Radtel firmware bug where the scanner, when initiated in VFO mode, might not correctly adhere to the selected scan range (e.g., scanning outside `Settings` -> `Scan Range`).
    -   **(Beta 36):** Fixed a clear screen bug when changing SMS format.
    -   **(Beta 36):** Fixed a bug with analogue scrambling.
    -   **(Beta 37):** Fixed incorrect display of DCS subtones when captured with the spectrum or frequency monitor.
    -   **(Beta 40):** Fixed a bug where the TX LED could stay on after a very short transmission.
    -   **(Beta 40):** Fixed a bug with receiving group SMS messages.

-   **Removed Features:**
    -   **(Beta 38):** The "Instructions" option in `Basic Set` has been removed.

---

## ⚠️ Notes & Known Limitations

-   Scan speeds below 200ms may reduce detection sensitivity due to RFI from screen redraws.
-   If using Radtel CPS software, switching zones may reset channel B's state (behavior might vary depending on CPS version and firmware interaction).
-   **Excluded/Missing Official Features:** The custom beta firmware is based on official Radtel v3.16 but intentionally excludes certain v3.16 features like the "Carrier LED" and some specific DMR logic changes due to issues found in their official implementation (see the `🚨 IMPORTANT BETA 34 UPDATE NOTICE` at the top for details). Additionally, features noted as missing in previous custom beta versions based on official v3.15 (e.g., official v3.15 spectrum updates, "green LED on DMR activity") may still not be present if they were not integrated into the v3.16 base or if they were part of the intentionally excluded logic. Always refer to specific beta release notes for the most current details.
-   **Beta 34.1 Version Identification:** There is no visual indicator in the radio's UI to distinguish between Beta 34 and Beta 34.1. Functionality and fixes are the primary differentiators.
-   **RX Group List Limit (Beta 40):** Due to the group SMS bug fix in Beta 40, RX Group Lists are now limited to 32 IDs per group. If your groups contain more than 32 IDs, only the first 32 will be active.

---