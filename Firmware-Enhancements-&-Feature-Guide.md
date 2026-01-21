# Firmware Enhancements & Feature Guide

This page documents new features, improvements, and behavioral changes introduced in the **custom beta firmware** compared to the official Radtel firmware.

---

## Current Version: Beta 40

**Minimum DMR Firmware:** 1.2.0.16 (required for Beta 38+)

**RX Group List Limit:** 32 IDs per group maximum

### What's New in Beta 40
- Fixed bug with receiving group SMS
- RX Group List reduced to 32 IDs (due to group SMS fix)
- Fixed scanner being interrupted by key press when key lock active
- Fixed TX LED staying on after very short transmission

### What's New in Beta 39
- DMR group name resolution: group names display instead of "GID:xxxx"
- "ID not found" displayed when caller ID not in address book

### What's New in Beta 38
- STICKY mode for DMR dial screen (temporary TG/PC override)
- Save contact directly from DMR dial screen
- "Instructions" option removed from Basic Set

### What's New in Beta 37
- Long press Red key exits to main screen from any menu
- Red LED blinks during DMR TX to indicate repeater contact progress
- LCD contrast updates in real-time (no reboot required)
- Fixed DCS subtones display in spectrum/frequency monitor
- Spectrum no longer renders non-existing frequency columns

### What's New in Beta 36
- Spectrum scanner multi-screen interface (Scan Settings, Capture List, Blocked List)
- Range scan mode for scanning wider frequency ranges
- Capture list expanded to 256 entries
- Show Zone Ch option in Extra 06 menu
- Fixed SMS format screen clear bug
- Fixed analogue scrambling bug

---

## Table of Contents

- [Glossary](#glossary)
- [Quick Key Reference](#quick-key-reference)
- [New Features](#new-features)
  - [Extra Menus](#1-extra-menus)
  - [Promiscuous Mode Indicator](#2-promiscuous-mode-indicator)
  - [Frequency/VFO Mode Enhancements](#3-frequencyvfo-mode-enhancements)
  - [DMR Dial Screen Enhancements](#4-dmr-dial-screen-enhancements-beta-38)
  - [Spectrum Scanner](#5-spectrum-scanner-revamp-beta-36)
  - [Programmable Key Functions](#6-new-programmable-key-functions-beta-32)
  - [Frequency Monitor](#7-frequency-monitor-beta-34)
- [Behavioral Changes](#behavioral-changes)
  - [Dual VFO Enhancements](#dual-vfo-enhancements)
  - [Numeric Navigation](#numeric-navigation)
  - [SMS Improvements](#sms-improvements)
  - [Scanner Enhancements](#scanner-enhancements)
  - [Key Behavior Changes](#key-behavior-changes-beta-32)
  - [LCD Contrast](#lcd-contrast-beta-37)
  - [Zone Editing Improvements](#zone-editing-improvements-beta-32)
- [Fixes and Compatibility](#fixes-and-compatibility)
- [Notes & Known Limitations](#notes--known-limitations)
- [Migration Notes](#migration-notes)

---

## Glossary

| Term | Definition |
|------|------------|
| CC | Color Code - DMR repeater identifier |
| CPS | Customer Programming Software |
| CTCSS | Continuous Tone-Coded Squelch System (subtones) |
| DCS | Digital-Coded Squelch |
| DMR | Digital Mobile Radio |
| PC | Private Call |
| TG | Talk Group |
| TOT | Time-Out Timer |
| TS | Time Slot |
| VFO | Variable Frequency Oscillator (manual frequency mode) |

---

## Quick Key Reference

### Main Screen

| Key | Short Press | Long Press |
|-----|-------------|------------|
| Green | Open DMR dial screen | Programmable function |
| Red | Back / Cancel | Exit to main screen from any menu (Beta 37+) |
| Menu | Enter menu | Goes to the DMR call log |
| `*` | Changes channel display in Channel and Frequency mode | Key lock |
| `#` | Changes channel mode | Change TX frequency of the current area |
| Side 1 | Programmable function | Programmable function |
| Side 2 | Programmable function | Programmable function |

### DMR Dial Screen (Beta 38+)

| Key | Short Press | Long Press |
|-----|-------------|------------|
| `0`-`9` | Enter TG/PC ID | - |
| `*` | Toggle STICKY mode | - |
| `#` | When Private ID, toggles remote action | - |
| Menu | Confirm/initiate quick call | - |
| Side 2 | Save entered ID as contact | - |
| Red | Exit | Clear all digits | - |
| Green | Selected Private/Group/All call | Invokes remote action to private ID |

### Spectrum Scanner

#### Spectrum screen
| Key | Short Press | Long Press |
|-----|-------------|------------|
| `*` | Cycle editable fields (Step, Nxx, Fxx, Bandwidth, Modulation) | - |
| Up/Down | Modify selected field value | Scroll the arrow under the spectrum |
| `0`-`9` | Enter start frequency | - |
| Menu | Cycle screens (Spectrum → Scan Settings → Capture List → Blocked List) | - |
| Green | Toggle Jump Mode (60-step band movement) | - |
| `#` | Toggle Monitor/Scan mode | - |
| Side 1 | Block signal | Clear all blocks |
| Side 2 | Open squelch on selected frequency | Toggle noise register |
| Red | Stop Range Scan when active, otherwise exit spectrum | - |
| PTT | Exit and tune to detected frequency | - |

#### Scan settings screen
| Key | Short press |
|-----|-------------|
| Menu | Go to capture list |
| Green | Activate / cycle through options |
| Up/Dn | Select setting |
| Red | Return to spectrum / Cancel during frequency edit |
| `0`-`9` | Edit start/end frequencies in respective setting |

#### Capture list screen
| Key | Short press | Long Press |
|-----|-------------|------------|
| Menu | Go to block list | - |
| Green | Toggle display of frequency vs CTCSS/DCS | - |
| Up/Dn | Navigate list | Scroll list |
| Red | Return to spectrum | - |
| `*` | Refresh list | - |
| Side 1 | - | Delete current entry |
| Side 2 | - | Delete all entries |

#### Block list screen
| Key | Short press | Long Press |
|-----|-------------|------------|
| Menu | Return to spectrum | - |
| Up/Dn | Navigate list | Scroll list |
| Red | Return to spectrum | - |
| `*` | Refresh list | - |
| Side 1 | - | Delete current entry |
| Side 2 | - | Delete all entries |

### Frequency Monitor

| Key | Short press | Long Press |
|-----|-------------|------------|
| `*` | Cycle dwell time | Key lock |
| `#` | Toggle broad-band scan (long: select band segments) | - |
| Green | Open capture list | - |
| Menu | Exit and tune to last frequency | - |
| Red | Exit | Force exit |

#### Capture list screen
| Key | Short press | Long Press |
|-----|-------------|------------|
| Menu | Go to block list | - |
| Green | Toggle display of frequency vs CTCSS/DCS | - |
| Up/Dn | Navigate list | Scroll list |
| Red | Return to spectrum | - |
| `*` | Refresh list | - |
| Side 1 | - | Delete current entry |
| Side 2 | - | Delete all entries |

### Scanner

| Key | Short press | Long Press |
|-----|-------------|------------|
| Side 1 | Block channel | Clear blocks |
| Green | Exit and tune to last found |
| Up/Down | Skip current |

---

## New Features

### 📁 1. Extra Menu

**Purpose:**
Central locations for advanced and experimental settings.

#### Extra 06 Menu
**Access:** `Menu` → `Extra 09`

**Key Options:**
- **TX Backlight:** Turns off the screen backlight automatically after 5 seconds of transmitting.
- **Voltage Show:** Displays battery voltage numerically instead of using a graphical meter.
- **Live CTCSS Scanner:** Scans live CTCSS and DCS tones on a received signal.
- **Sub Tone PTT:** Pressing the Green key in the "DTMF Select" will transmit the highlighted DTMF string.
- **Pre-TOT Warning:** Audible alert before TOT (Time-Out Timer) expiration.
- **DMR Scan Speed:** Selectable DMR scan speed from 500ms to 1000ms. The lower the speed, the higher chances signals are missed.
- **PTT Lock:** Allows disabling the PTT key. Options typically include:
    - **Off:** PTT operates normally.
    - **Key Lock:** PTT is disabled when the keypad is locked.
    - **Always:** PTT is always disabled.
- **Show Zone Ch:** Select whether the bottom left channel number on the main screen reflects the global channel number or the channel number within the current zone.
- **Talker Alias:** DMR FW 1.2.0.27 introduced Talker Alias support. Enable this to see incoming Talker Alias during an RX call.
#### Extra 10 Menu
**Access:** `Menu` → `Extra 10`

---

### 🗂️ 2. Promiscuous Mode Indicator

**Improved UI Behavior:**
When promiscuous mode is enabled in DMR:
- A small `P` icon appears at the bottom of the screen.
- Toggling promiscuous mode updates the display immediately.

![prom_indicator](https://github.com/user-attachments/assets/2c59cdcf-8929-4f7f-9376-c67196fa7696)

---

### 📡 3. Frequency/VFO Mode Enhancements

**New Behaviors:**
- TX frequency offset is now preserved when tuning by keys or scanning.
- Modulation type (FM/AM/SSB) is retained.
- You can now enter a full frequency or channel number by key input (e.g., typing `33` jumps to `0033`).
- Red key deletes the last entered digit while editing frequency. (See also "Key Behavior Changes" for Beta 35+ enhancements).

**DMR Defaults:**
- Switching to DMR in VFO mode now enables Promiscuous mode automatically.

---

### 📞 4. DMR Dial Screen Enhancements

**Access:**
Press the **Green Key** to open the DMR dial screen for manual TG/PC entry.

**Features:**

#### Quick dial
Pressing the Green key will dial the entered ID briefly without the need to press and hold PTT. This allows for a quick and easy key-up of a new TG, without worrying to fat-finger hold PTT for too long.

#### Remote features
When the ID type is Private, you can use several remote features on that ID. Press the **# key** to select the desired remote feature. Then long press the **Green Key** to activate it.

#### STICKY Mode
Allows you to temporarily set the dial ID as the default contact for PTT transmissions without permanently changing your channel configuration.

**Usage:**
1. Enter a TG or PC ID on the dial screen.
2. Press `*` to activate STICKY mode.
3. A small inverted **S** will appear on the bottom right of the screen.
4. The entered ID will now be used as the default contact when transmitting DMR.
5. Press `*` again in this screen to deactivate STICKY mode and restore the original default contact functionality.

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
Assign new functions to programmable keys via the radio menu (`Settings` → `Key Function`) or CPS.

**New Options:**
- **Next Zone:** Activates the next programmed zone that contains channels. Useful for quickly cycling through zones.
- **Send DTMF:** Opens the "DTMF Select" menu, allowing you to choose one of the 16 pre-programmed DTMF strings for transmission.
    - **Quick Transmit:** While in the "DTMF Select" menu, press the **Green Key** to immediately transmit the highlighted DTMF string.

---

### 📡 7. Frequency Monitor (Beta 34+)

**Purpose:**
A powerful, autonomous frequency capture tool, building upon the concept of "Frequency Detect." Assign "Frequency Monitor" to a programmable key to use it.

**Access:**
Assign "Frequency Monitor" to a programmable key via `Settings` → `Key Function`.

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

- **Scan Continue:** Sets how long the scanner waits after signal loss before continuing. `0` = infinite (never resume).
- **Scan Dwell:** Controls how long RX stays on an active frequency before continuing scan.
  - `0` dwell = RX continues until signal loss.
  - Key press (Up/Down) skips.
- **Scan End:** Moved to its own menu; no longer tied to TO/CO scan modes.
- **Last CH on Scan Return:** Resumes on the last found frequency/channel after scan ends. **(Beta 32+):** This setting is configured **only via the radio menu**. CPS 1.22 and earlier settings are ignored.
- **Dual Time Slot Scan:** Scanner now checks both DMR Time Slots during scan (Promiscuous mode still single TS due to firmware limits).
- Improved UI responsiveness and accuracy.
- **Scanner Block List (Beta 32+):**
  - **Block:** Short press Side Key 1 to temporarily block current frequency/channel (up to 256 entries).
  - **Clear:** Long press Side Key 1 to clear all blocked entries.
  - **Auto Clear:** Block list clears automatically when exiting scanner.
- **Quick Exit to Last Found (Beta 32+):** Press Green Key while scanning to exit and tune to last found frequency/channel.
- **Key Lock Fix (Beta 40):** Fixed scanner being interrupted by key press when key lock was active.

---

### ⌨️ Key Behavior Changes (Beta 32+)

- **Green Key Long Press:** Now inherits all assignable actions available to other programmable keys (Side Keys, P1/P2).
  - **⚠️ ACTION REQUIRED (upgrading from pre-Beta 32):** You must rebind this function via `Settings` → `Key Function` after installing Beta 32+. Previous settings will map to different functions.
- **Menu Key in DMR Dial:** Acts as quick confirmation/initiation, similar to PTT.
- **PTT Behavior Outside Main Screen (Beta 34+):** Now consistently respects "Main PTT TX" and "Secondary PTT" settings when used in menus.
- **Red Key Long Press - Dial/DTMF (Beta 35+):** Erases entire input field (short press erases last digit only).
- **Red Key Long Press - Any Menu (Beta 37+):** Exits directly to main screen from any menu depth.
- **Red LED DMR TX Indicator (Beta 37+):** Visual feedback during DMR transmissions:
  - **Blinks:** Attempting to contact repeater
  - **Solid:** Connection made while PTT held
  - **Off:** PTT released or connection failed

---

### 🔆 LCD Contrast (Beta 37+)

- **Real-time Preview:** Contrast updates live when scrolling through values in `Basic Set` → `LCD Contrast`.
- **Automatic Restore:** Cancel, PTT, or exit timer restores original setting.
- **No Reboot Required:** Changes take effect immediately.

---

### Zone Editing Improvements (Beta 32+)

When editing channels within a zone:
- Empty slots display `Empty-XXXX` (where XXXX is the channel number)
- Programmed channels without names display `No Alias`

---

## Fixes and Compatibility

### General Fixes
- Fixed bugs in contact saving, call logs, address book lookups, zone editing, and SMS behavior
- No need to revert to official firmware for DMR updates (Beta 20+)
- Visual bugs in character rendering (foreign characters, key symbols) fixed
- Spectrum calibration no longer wipes when using Radtel tuning tools

### CPS Compatibility (Beta 32+)
- "Scan Return" setting in CPS 1.22 and earlier is ignored—configure via radio menu
- Reading from radio with CPS 1.22 or earlier may error if custom functions (Next Zone, Send DTMF, Frequency Monitor) are assigned to keys
  - **Workaround:** Temporarily unbind custom functions before reading with older CPS

### Bug Fixes by Version

| Version | Fix |
|---------|-----|
| Pre-Beta 34 | Incorrect DMR Color Code display on incoming signals |
| Pre-Beta 34 | Wrong CC audio when filtering by Color Code |
| Pre-Beta 34 | Zone channel editing menu toggle/duplicate bugs |
| Pre-Beta 34 | DMR alert tones not playing correctly |
| Beta 34+ | Mitigations for "silent RX" DMR bug |
| Beta 34+ | Invalid DMR ID causing garbled text (now shows `INVALID!`) |
| Beta 34.1 | Screen not clearing after boot password |
| Beta 34.1 | VFO scanner not adhering to scan range |
| Beta 36 | SMS format screen clear bug |
| Beta 36 | Analogue scrambling bug |
| Beta 37 | DCS subtones display in spectrum/frequency monitor |
| Beta 40 | TX LED staying on after short transmission |
| Beta 40 | Group SMS receiving bug |

### Removed Features
- **(Beta 38):** "Instructions" option removed from `Basic Set`

---

## Notes & Known Limitations

- Scan speeds below 200ms may reduce detection sensitivity (RFI from screen redraws)
- Radtel CPS: Switching zones may reset channel B's state
- **Excluded Official v3.16 Features:** "Carrier LED" (buggy) and certain DMR logic changes (made scanning less effective) are intentionally excluded. See [Migration Notes](#migration-notes) for details.
- **Beta 34.1 Identification:** No UI indicator distinguishes Beta 34 from 34.1

---

## Migration Notes

This section contains upgrade guidance for users coming from older firmware versions.

### Upgrading to Beta 34+ (v3.16 Base)

- **From Beta 32+ or Official v3.15+:** Flash directly—no special steps required
- **From pre-v3.15 firmware:** Follow Radtel's codeplug migration procedure first. Failure to do so can cause data corruption, especially in RX groups.

### Excluded Official v3.16 Features

The following official v3.16 features are intentionally excluded:
- **Carrier LED:** Reported buggy (latches on Tier 3 data transmissions)
- **DMR Logic Changes:** Made scanning significantly less effective and increased call latency

### CPS Version Notes

- CPS 1.22 and earlier may not recognize custom beta functions
- "Scan Return" setting in older CPS is ignored by Beta 32+

---