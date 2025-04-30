# 🔧 Firmware Enhancements & Feature Guide

This page documents new features, improvements, and behavioral changes introduced in the **custom beta firmware** compared to the official Radtel firmware. Use this as a reference to understand how to access or benefit from the latest capabilities.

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
- **Scan Range LO/HI:** Define custom frequency ranges for scanning.
- **DMR Scan Speed:** Manually adjust DMR scan timing (default 200ms; can reduce to 400ms, not recommended).
- **Pre-TOT Warning:** Audible alert before TOT (Time-Out Timer) expiration.
- **Live CTCSS Scanner:** Scans live CTCSS/DCS tones on a signal.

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
- **Side Key 1:** Add/remove frequencies from a temporary blacklist.
- **Exit Spectrum:** Clears the blacklist automatically.

**Thresholds:**
- You can fine-tune the RSSI trigger threshold (e.g., set to 25 and adjust). Thresholds affect squelch behavior and may vary by level.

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
- In select lists (Zone, Channel, Key), you can jump by typing a number and pressing `Menu`.
- The red key erases the last digit entered.

---

### 📨 SMS Improvements

- Several fixes for SMS sending and receiving bugs.
- Call logs now show both `From` and `To` IDs (useful for promiscuous mode).
- Promiscuous DMR IDs now properly appear in the call log.

---

### 🔍 Scanner Enhancements

- **New "Scan Continue" behavior:** Sets how long the scanner waits after signal loss before continuing.
- **"Scan Dwell":** Controls how long RX stays on an active frequency before continuing scan.
  - `0` dwell = RX continues until signal loss.
  - Key press (Up/Down) skips.
- **Scan End:** Moved to its own menu; no longer tied to TO/CO scan modes.
- **"Last CH" on Scan Return:** Resumes on the last found frequency/channel after scan ends.
- **Scanner now checks both DMR Time Slots (TS)** during scan (Promiscuous mode still single TS due to firmware limits).
- Improved UI responsiveness and accuracy.

---

## 🛠️ Fixes and Compatibility

- **Fixed bugs in contact saving, call logs, address book lookups, zone editing, and SMS behavior.**
- **No need to revert to official firmware for DMR updates anymore** (Beta 20+).
- Visual bugs in character rendering (foreign characters, key symbols) have been fixed.
- Spectrum calibration no longer wipes when using Radtel tuning tools.

---

## ⚠️ Notes & Known Limitations

- Some features like DMR dual TS in promiscuous scan are not available due to base firmware restrictions.
- Scan speeds below 200ms may reduce detection sensitivity due to RFI from screen redraws.
- If using Radtel CPS software, switching zones may reset channel B's state.
