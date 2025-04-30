## 🔄 Introduction

The RT-4D firmware beta introduces a sophisticated hybrid scanning system that significantly improves upon the traditional CO (Carrier Operated) and TO (Time Operated) scanning modes. This documentation explains how to use these advanced scanning features to maximize your monitoring experience.

## ⚙️ Key Scanning Parameters

| Parameter | Function | Range | Notes |
|:----------|:---------|:------|:------|
| **Scan Duration** | Time spent on each frequency | 50-500ms | Lower values scan faster but may miss weak signals |
| **Scan Continue** | Time to wait after signal loss | 0-30+ sec | Set to 0 for infinite wait (like traditional CO) |
| **Scan Dwell** | Max time on active frequency | 0-30+ sec | Set to 0 for infinite dwell (never time out) |
| **Scan End** | Stop completely on signal | On/Off | "On" stops scanning on first detected signal |
| **Scan Return** | Where to go when scan stops | Original/Current CH | Determines which channel is active after stopping |

## 🔍 Scanning Behavior

### Hybrid Scanning Operation

The advanced scanning functionality uses two independent timers to determine when to resume scanning:

1. **Signal Loss Timer (Scan Continue)**
   - Starts counting when a signal disappears
   - Resets when signal reappears on the same frequency
   - When timer expires, scanning resumes
   - Used to detect pauses in conversations

2. **Continuous Signal Timer (Scan Dwell)**
   - Starts counting when a signal is detected
   - Pauses when signal disappears
   - Restarts when signal reappears
   - When timer expires, scanning resumes regardless of signal presence
   - Used to prevent getting stuck on continuous transmissions

### How Signals Are Processed

```mermaid
graph TB
    A[Scanning] -->|Signal detected| B[Pause on frequency]
    B -->|Signal disappears| C[Start CONTINUE timer]
    B -->|Signal continues| D[Start/continue DWELL timer]
    C -->|Timer expires| A
    C -->|Signal returns| B
    D -->|Timer expires| A
    B -->|User presses key| E[Stop scanning / Go to return channel]
```

## 🎮 User Controls During Scanning

### Button Functions

| Button | Function |
|:-------|:---------|
| **Up Arrow** | Skip current frequency, continue scan upward |
| **Down Arrow** | Skip current frequency, continue scan downward |
| **Other Keys** | Stop scanning according to Scan Return setting |

### Button Behavior in Different States

- **During active scanning**: Arrow keys change direction
- **When paused on signal**: Arrow keys skip and continue scanning
- **During Continue timer**: Arrow keys skip and continue scanning
- **Any state**: Other keys stop scanning completely

## 💡 Recommended Settings

### For Maximum Conversation Capture

```
Scan Duration: 200ms
Scan Continue: 10
Scan Dwell: 5
Scan End: Off
Scan Return: Current CH
```

Perfect for monitoring ongoing conversations without missing replies while avoiding getting stuck on continuous broadcasts.

### For Fast Channel Sweeping

```
Scan Duration: 50ms
Scan Continue: 5
Scan Dwell: 2
Scan End: Off
Scan Return: Current CH
```

Ideal for quickly finding active channels. The fast sweep with moderate timers allows detecting activity without lingering too long.

### For Finding Rare Transmissions

```
Scan Duration: 200ms
Scan Continue: 30
Scan Dwell: 0
Scan End: Off
Scan Return: Original CH
```

This configuration will pause on any signal and wait a full 30 seconds after transmission stops before resuming. Setting Dwell to 0 means it will never time out during continuous transmission.

## 🛠️ Advanced Tips

- **Identifying Digital Signals**: Even though this is an analog scanner, you can identify digital modes (DMR, etc.) by their distinctive sound pattern
- **Dynamic Control**: Use Up/Down arrows to skip frequencies that have interference or uninteresting transmissions
- **Balancing Timers**: If you find you're missing parts of conversations, increase your Continue time; if you're getting stuck on beacons or interference, decrease your Dwell time
- **Quick DMR Identification with Side Keys**: Assign the ANA/DMR mode switch and Time Slot (TS) switch to side buttons. When scanning in analog mode and you encounter a DMR signal, you can press PTT, then quickly toggle Side Key 1 and Side Key 2 to test for audio on both time slots. This helps determine the correct DMR slot without changing scan settings.

---

*Note: This documentation is based on the RT-4D firmware beta newscan12 release. Future updates may introduce additional features or modifications to existing functionality.*