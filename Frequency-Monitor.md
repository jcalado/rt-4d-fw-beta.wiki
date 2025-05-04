## 📡 Frequency Monitor Feature

**Frequency Monitor** - autonomously detect and log active frequencies within range.

## ✨ Key Capabilities

* **Autonomous Detection:** Runs in the background to find active frequencies without manual tuning.
* **Frequency Logging:** Automatically stores detected frequencies that open the radio's squelch.
* **Sub-Tone Identification:** Captures and displays the sub-tone (CTCSS/DCS) used on the detected frequency.
* **Activity Tracking:** Counts how many times each frequency was detected.
* **Persistent Storage:** Saves the discovered frequency list to flash memory, retaining it even after power cycling.
* **Direct Tuning:** Allows immediate tuning to a logged frequency via the VFO.
* **List Management:** Provides options to view, manage, and delete logged frequencies.

## ⚙️ How It Works

The Frequency Monitor operates as a background process once activated via a user-assigned hotkey.

1.  **Activation:** The user initiates Frequency Monitor mode using the pre-assigned hotkey.
2.  **Scanning & Detection:** The radio begins scanning for signals strong enough to open the squelch.
3.  **Logging:** When a signal is detected, its frequency and sub-tone (if any) are recorded in an internal list. If the frequency is already listed, its detection count is incremented.
4.  **Storage:** The list can hold up to **128** unique frequencies and is automatically saved to the radio's flash memory, preserving it between uses and power cycles.
5.  **Playback (Brief Monitoring):** When a frequency is detected, the radio may pause on it briefly to allow the user to hear the transmission before resuming the scan. The duration of this pause is configurable.

## ⌨️ User Interface: The Frequency List

Press the **Green Key** while Frequency Monitor is active (or potentially after stopping it, depending on implementation) to access the list of captured frequencies.

| Key              | Function in List View                     | Notes                                                                 |
| :--------------- | :---------------------------------------- | :-------------------------------------------------------------------- |
| **Green Key** | Enter Frequency List view               | Shows frequencies and detection counts.                               |
| **Up/Down Arrows** | Navigate through the list         | Selects different frequencies.                                        |
| **# Key** | Toggle Sub-Tone display                 | Press once to show sub-tone for selected freq, press again to hide. |
| **Menu Key** | Tune to Selected Frequency              | Exits Monitor mode & List view, goes to VFO set to the selected freq. |
| **Side 1 Key** | Delete Selected Frequency               | Removes the highlighted frequency entry from the list permanently.    |
| **Red Key** | Exit Frequency List view                | Returns to the previous state (likely Monitor mode or main screen).   |
| **\* Key** | Change Playback Duration                | Toggles time spent listening on detection (5s / 10s). See notes below. |

### Playback Duration Setting (`*` Key)

* This setting controls how long the radio pauses on a detected frequency before resuming its autonomous scan.
* **Options:** 5 seconds or 10 seconds.
* **Default:** 10 seconds.
* **Persistence:** This setting **is saved** between runs of the Frequency Monitor *but* **is NOT saved** when the radio is powered off. It reverts to the default 10 seconds upon restart.

## 🚀 Using the Frequency Monitor

1.  **Assign Hotkey:** First, assign the "Frequency Monitor" function to a programmable key in the radio's settings menu.
2.  **Activate:** Press the assigned hotkey to start the autonomous monitoring process. The radio will begin searching for active frequencies.
3.  **Monitor/Wait:** Allow the feature to run. You might hear brief snippets of audio as frequencies are detected (based on the Playback Duration setting).
4.  **View Results:** Press the **Green Key** to view the list of frequencies logged so far.
5.  **Manage List:** Use the keys described above (`#`, `Menu`, `Side 1`, `Red`, `*`) to inspect sub-tones, tune, delete entries, exit the list, or adjust playback time.

## 💡 Tips and Use Cases

* **Discover Local Activity:** Run Frequency Monitor in a new location to quickly identify active repeaters, simplex channels, or business radios.
* **Identify Unknown Signals:** If you hear activity but don't know the frequency, run the Monitor to capture it.
* **Find Sub-Tones:** Use the `#` key toggle to easily find the correct CTCSS/DCS tone needed to access a repeater or filter transmissions.
* **Prioritize Programming:** The detection count helps identify the most active frequencies, useful for deciding what to program into memory channels.
* **Quick Programming:** Use the `Menu` key on a found frequency to immediately go to the VFO and save it to a channel.
* **Background Logging:** Leave the monitor running while stationary or driving (where safe and legal) to passively build a list of local frequencies over time.
