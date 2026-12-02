<div align="center">

<img src="presentation/public/wristos-brand-horizontal-dark.png" alt="WristOS Logo" width="460" />

<h3>Your Personal Intelligence, On Your Wrist.</h3>

<p>
  An end-to-end smartwatch &amp; ambient AI ecosystem uniting custom <strong>C++17 FreeRTOS + LVGL 7</strong> firmware for the <strong>PINE64 PineTime</strong> with a <strong>React 19 Web Companion</strong>, native <strong>Kotlin Android App</strong>, and <strong>NimBLE GATT</strong> sync.
</p>

<p>
  <a href="https://wrist-os-umber.vercel.app/"><strong>Live Web Portal</strong></a>
  &nbsp;•&nbsp;
  <a href="https://wrist-os-umber.vercel.app/presentation/"><strong>Interactive Presentation Deck</strong></a>
  &nbsp;•&nbsp;
  <a href="docs/ARCHITECTURE.md"><strong>Architecture Docs</strong></a>
  &nbsp;•&nbsp;
  <a href="docs/SAFETY.md"><strong>Hardware Safety</strong></a>
</p>

</div>

---

<p align="center">
  <img src="presentation/public/app/app_homepage.png" alt="WristOS Web Portal Hero" width="100%" />
</p>

## Why WristOS?

Unlocking a phone just to check a single reminder frequently pulls users into 15–20 minutes of notifications and app switching, while traditional AI chatbots forget ongoing routines once a chat window closes.

**WristOS flips that flow:**
- **Phone as Intelligence Centre**: Handles voice recognition, AI reasoning, and a user-controlled **Knowledge Vault** (`#WORK`, `#HEALTH`, `#ROUTINE`).
- **Watch for 3-Second Glanceable Clarity**: Surfaces priority tasks, a **Pomodoro Focus Timer** (`25m / 50m / 10m`), live biometrics, and silent haptic alerts directly on your wrist — without picking up your phone.

---

## Visual Showcase

### 1. Custom PineTime Watch OS (`FreeRTOS + LVGL 7`)
<p align="center">
  <img src="docs/images/watch_os_showcase.png" alt="WristOS Custom PineTime Watch UI Gallery" width="100%" />
</p>

<details>
<summary><strong>Interactive Watch Chassis &amp; All 12+ Built Screens</strong></summary>

<br />
<p align="center">
  <img src="presentation/public/app/app_homepage_watch.png" alt="Interactive Smartwatch OS Showcase" width="90%" />
</p>

| Screen | Category | Highlights |
| :--- | :--- | :--- |
| **Minimal Pro** | Watch Face | Geometric `wristos_display_60` clock, violet silk wave ribbon, steps, BPM, BLE & battery pills. |
| **Always-On Display** | Power Mode | High-contrast minimal ambient readout for low-power visibility. |
| **3×2 App Launcher** | Navigation | Smooth touch-swipe grid across `AI`, `Focus`, `Tasks`, `Vault`, `Breathe`, and `Activity`. |
| **Zen Focus Timer** | Productivity | `25m / 50m / 10m` Pomodoro presets, circular progress ring, and ERM haptic alerts. |
| **Daily Tasks** | Productivity | Priority-tagged checklist (`URGENT`, `HIGH`, `NORMAL`) synced over BLE GATT. |
| **AI Voice Trigger** | Intelligence | One-tap watch orb wakes the phone microphone for hands-free voice capture. |
| **Knowledge Vault** | Memory | Synced quick-reference cards organized by `#HEALTH`, `#WORK`, and `#ROUTINE`. |
| **Health & Activity** | Biometrics | Live HRS3300 optical heart rate + ECG waveform and BMA421 7-day step analytics. |

</details>

---

### 2. Companion Web Portal & Android App

<table>
  <tr>
    <td width="50%">
      <img src="presentation/public/app/app_assistant.png" alt="WristOS Multimodal Voice AI Assistant" />
      <p align="center"><strong>Multimodal AI Assistant &amp; Watch Wake Bridge</strong></p>
    </td>
    <td width="50%">
      <img src="presentation/public/app/app_health.png" alt="WristOS Health and Biometrics Analytics" />
      <p align="center"><strong>Live Steps, Calories &amp; Heart-Rate Analytics</strong></p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="presentation/public/app/app_mobile_ai.png" alt="Mobile AI Voice Assistant" width="29%" />
  &nbsp;&nbsp;&nbsp;
  <img src="presentation/public/app/app_mobile_dashboard.png" alt="Mobile Companion Dashboard" width="29%" />
</p>

---

## Architecture & Tech Stack

```text
WristOS Workspace
├── firmware/       # C++17 InfiniTime-based FreeRTOS + LVGL 7 Watch OS (nRF52832)
├── simulator/      # Native SDL2 InfiniSim desktop simulator (macOS / Linux)
├── app/            # Native Android Companion App (Kotlin, Jetpack Compose, Room, BLE GATT)
├── web/            # React 19 + TypeScript + Tailwind CSS + Dexie + Web Bluetooth Portal
├── supabase/       # PostgreSQL schema & Edge Functions (optional cloud sync/AI proxy)
├── presentation/   # Interactive 12-slide GSAP presentation & speaker script
└── docs/           # Hardware pinout, BLE protocol, sensor analysis & OTA safety guides
```

### Hardware & Firmware Specs (`PINE64 PineTime`)
- **MCU**: Nordic nRF52832 ARM Cortex-M4F @ 64 MHz (`512 KB` Flash, `64 KB` RAM)
- **Display**: `240 × 240` ST7789 IPS LCD over SPI (`8 MHz`)
- **Sensors & Haptics**: BMA421 3-axis accelerometer, HRS3300 optical PPG heart-rate sensor, CST816S capacitive touch, ERM vibration motor
- **Battery**: `170–180 mAh` 3.7V Li-Po (`~25–40 µA` deep sleep draw, internal DC/DC enabled)
- **Footprint**: `441,344 / 474,632 bytes` Flash (**92.99%**) • `24,204 / 65,536 bytes` RAM (**36.93%**)

### NimBLE GATT Services
| Service | UUID | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| **Current Time Service (CTS)** | `0x1805` | Phone → Watch | Syncs exact date, time, and weekday |
| **Battery Service (BAS)** | `0x180F` | Watch → Phone | Streams watch battery percentage (`0–100%`) |
| **Heart Rate Service (HRS)** | `0x180D` | Watch → Phone | Live BPM telemetry notifications |
| **Alert Notification Service (ANS)** | `0x1811` | Phone → Watch | Pushes smart reminders & filtered alerts |
| **Immediate Alert Service (IAS)** | `0x1802` | Phone → Watch | Instant haptic buzz & Find My Watch triggers |
| **MCUBoot OTA DFU** | `00001530-...` | Phone → Watch | Dual-slot wireless firmware updates with rollback |

---

## Security & Public Demo Configuration

All personal API keys and backend environment variables have been stripped from this public repository and its compiled APK artifacts (`BuildConfig` defaults to empty strings).
- Out of the box, both the **Web Portal** and **Android Companion App** run locally using IndexedDB/Room storage and the built-in **Offline Smart NLP Engine**.
- Users who wish to enable live cloud Gemini calls can supply their own Gemini API key in Settings or configure `.env` / `local.properties` locally.

---

## Simulator-First Safety (Sealed PineTime)

Because the sealed PineTime hardware has **no exposed SWD/JTAG debug pins**, every WristOS firmware build follows a 3-stage verification flow ([docs/SAFETY.md](docs/SAFETY.md)):
1. **InfiniSim Desktop Verification**: Test all watch faces, timers, and touch transitions in the native SDL2 simulator.
2. **Deterministic ARM Docker Build**: Compile reproducible MCUBoot-headered images.
3. **MCUBoot Test-Swap Rollback Gate**: Stage OTA updates into external flash Slot 1 so unvalidated firmware automatically reverts on reboot.

---

## Getting Started

```bash
# 1. Run Web Companion locally
cd web && npm install && npm run dev

# 2. Run Interactive Presentation Deck locally
cd presentation && npm install && npm run dev

# 3. Run InfiniSim Desktop Simulator (macOS / Linux with SDL2)
cd simulator && cmake -B build -S . && cmake --build build -j$(sysctl -n hw.ncpu) && ./build/infinisim

# 4. Build ARM Firmware DFU Package (Docker)
docker run --rm -v $(pwd)/firmware:/sources -w /sources pinetime-build cmake -B build -S .
docker run --rm -v $(pwd)/firmware:/sources -w /sources pinetime-build cmake --build build -j4
```

---

## Project Credits

Built for **Design Thinking Lab (HSMC-101)** at **Graphic Era Hill University, Dehradun**  
**Faculty Coordinator:** Dr. Sateesh K. Yadav

| Member | Role |
| :--- | :--- |
| **Gaurav Mathpal** | Team Leader • AI & Companion App Architecture |
| **Daksh Jain** | Firmware Lead • PineTime Watch OS & LVGL 7 UI |
| **Ashish Sanjay Hatwal** | Product Strategy, Research & QA Lead |
| **Atharv Santosh Gaikwad** | Watch Integration & NimBLE GATT Layer |
| **Dhruv Singh Bhandari** | React 19 Web Portal & Companion App |
| **Arjun Sharma** | Simulator-First Safety & Hardware QA |
| **Ravikant Kushwah** | Documentation & Deliverables Verification |

---

## Documentation Index
- [Architecture & Memory Layout](docs/ARCHITECTURE.md)
- [BLE GATT Services & Protocol](docs/BLE_PROTOCOL.md)
- [Hardware & Pin Mapping](docs/HARDWARE.md)
- [Sensor Analysis & Drivers](docs/SENSOR_ANALYSIS.md)
- [Hardware Safety Checklist](docs/SAFETY.md)
- [Build Environment Setup](docs/BUILD_GUIDE.md)
- [Step-by-Step Flashing Guide](docs/FLASHING_GUIDE.md)
