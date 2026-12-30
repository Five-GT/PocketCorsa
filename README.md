<div align="center">

<img src="Docs/Images/pocket_corsa_logo_transparent.png" alt="POCKET CORSA Logo" width="640"/>

<br/>

**English** | [日本語 (Japanese)](README.ja.md)

</div>

---

# POCKET CORSA Quick Start Guide

This is a user guide for running Assetto Corsa MODs natively on Android mobile devices with **POCKET CORSA**.

> **⚠️ Notice (Zero Bundled MOD Content)**  
> This application does not include any car or track data. Please supply and place your legally acquired Assetto Corsa MODs on your device storage before playing.

---

## 1. Download Application (Latest Release)

You can download the latest APK package directly from the GitHub [Releases](https://github.com/Five-GT/PocketCorsa/releases) page or via the link below:

- 📥 **[Download PocketCorsa_v0.4.0.apk](https://github.com/Five-GT/PocketCorsa/releases/download/v0.4.0/PocketCorsa_v0.4.0.apk)** (Version 0.4.0 / ~31MB)  
  *(Note: Since this APK is installed outside Google Play, allow **"Install unknown apps"** for your browser or file manager if prompted by Android during installation.)*

---

## 2. System Requirements

Since Assetto Corsa MODs are high-fidelity assets originally created for PC, a capable mobile device is required to run them smoothly.

| Component | Minimum Requirements (Low Settings) | Recommended Requirements (Standard ~ High) |
| :--- | :--- | :--- |
| **OS** | Android 10.0 or later (64-bit required) | Android 12.0 or later |
| **SoC (CPU/GPU)** | **Antutu 600k – 800k class**<br>(Snapdragon 7s Gen 2 / 778G or equivalent) | **Antutu 1.0M – 1.5M+ class**<br>(Dimensity 7400-Ultra / Snapdragon 8 Gen 1 ~ Gen 2 or higher) |
| **RAM (Memory)** | **6GB or more** | **8GB – 12GB or more** |
| **Storage** | 5GB+ free space (for MOD files) | 10GB+ free space |

> **⚠️ Important Notice on Performance & Device Environment**  
> - Because PC-grade MODs are not optimized for mobile hardware, **even on devices with 1M+ Antutu scores, high-poly cars or large complex tracks may cause significant performance drops**.  
> - Depending on your individual device environment (background apps, memory availability, thermal throttling, etc.), **the app may not operate smoothly or may close unexpectedly even if system requirements are met**.  
> - If you experience stuttering or frame drops, adjust `MOD TEXTURE QUALITY`, `SMALL OBJECT DRAW DISTANCE`, and `STREET LIGHTS` in the **OPTIONS** menu to lower settings.

---

## 3. Initial Setup (Permissions, Folder Creation, Path Config)

### Step 1: Grant Storage Permission
1. When you launch the app for the first time, Android's permission dialog/settings screen will automatically appear.
2. Follow the on-screen prompt and allow **"All files access"** (Manage External Storage on Android 11+, or standard Storage permission on Android 10).  
   *(Note: This permission is strictly required to scan and load MOD files from your device storage.)*

### Step 2: Create Folders & Place MODs
Using a file manager app on your phone (such as Files) or via USB connection to a PC, create three folders in any preferred location (e.g., inside the `Download` folder):

- **Cars Folder** (e.g., `cars`)
- **Tracks Folder** (e.g., `tracks`)
- **Replays Folder** (e.g., `replays`) *(Empty folder where driving logs are automatically saved)*

> **💡 Important: Always Extract/Unzip MODs Before Copying**  
> Compressed archive files (`.zip`, `.rar`, `.7z`, etc.) **cannot be loaded directly**.  
> Always extract them first, and place the extracted folder (the directory containing `.kn5`, `ui/`, `data.acd`, etc.) into each respective folder.

### Step 3: Configure Paths in App Settings
1. Open **"OPTIONS"** from the top menu.
2. Select and browse to your created **Cars**, **Tracks**, and **Replays** folders respectively.
3. Once paths are set, tap **"SAVE & BACK"** to save and load your MODs.

---

## 4. Options & Settings (`OPTIONS`)

In **"OPTIONS"** on the main menu, you can configure MOD paths, display orientation, physics model, performance, and controller bindings (tap **"SAVE & BACK"** to save changes):

- **Display Orientation & Physics Model**:
  - `SCREEN ORIENTATION`: Manually switch between `LANDSCAPE` and `PORTRAIT` *(in Portrait Options, `CONTROL HAND` also lets you switch between `RIGHT HAND` and `LEFT HAND`)*
  - `ACCEL MODEL (ONLINE: ALWAYS REAL)`: Toggle between `REAL` (torque/gearing-based realistic acceleration) and `ARCADE` (exhilarating accessible acceleration with drift mini-turbo boost, drift speed carry, faster drift transitions, and forgiving wall-slide recovery)
- **MOD Folder Settings**:
  - `CAR MOD FOLDER PATH` / `TRACK MOD FOLDER PATH` / `REPLAY SETTINGS`: Browse (`BROWSE FOLDER`) or select preset paths (`Preset: AppData`)
  - `RE-SCAN MODS`: Refresh and reload MOD lists after adding or removing files  
  *(Note: When tapping `SAVE & BACK`, unnecessary MOD rescans are skipped if Car/Track paths were not changed.)*
- **Replay Settings**:
  - `ENABLE REPLAY RECORDING`: Toggle automatic driving log recording ON / OFF
  - `OTHER CARS (ONLINE)`: Set recording frequency of other players during online sessions
- **Graphics & Performance (For Smoother Gameplay)**:
  - `SMALL OBJECT DRAW DISTANCE`: Adjust rendering distance of small props (poles, signs, fences)
  - `MOD TEXTURE QUALITY`: Switch texture resolution and quality (applies from next load)
  - `STREET LIGHTS`: Cycle the number of active real-time street lights (`OFF` for better performance, applies from next track load)
- **Drift Handling & System Settings**:
  - `DRIFT BALANCE`: 10-level drift line balance (`1 (UNDER++)` – `5 (STD)` default – `10 (MAX OVER)`, shared across landscape and portrait)
  - `DRIFT ANGLE`: 10-level counter-assist target drift angle (`1 (SHALLOW 28°)` – `5 (MID 48°)` – `8 (STD 67°)` default – `10 (MAX ENTRY 84°)`, supports deep angles and backwards entries)
  - `VIBRATION`: Toggle haptic feedback on collisions, landings, and curb strikes `ON` / `OFF` (routes to gamepad rumble when a controller is connected)
  - `CONTROLLER`: Open controller settings (Xbox / XInput layout), customize button bindings, or `RESET DEFAULTS`

---

## 5. Car Selection, Liveries, Tyres & `CAR SETUP`

1. Tap **"CAR SELECT"** on the main menu to choose your vehicle, then tap **"SELECT CAR"** to confirm.
   - **Built-in Original Cars** *(ready to drive with no external MODs)*:
     - **`POCKET CORSA GT`** (`380 bhp / 1,150 kg / RWD / 6-Speed`)
     - **`POCKET CORSA RS`** (`120 bhp / 930 kg / FR / 5-Speed Close-Ratio`)
     - **`POCKET CORSA EX`** (`800 bhp / 1,240 kg / FR GT3 / 6-Speed Sequential`)
2. **Livery & Tyre Selection**: Switch liveries (`LIVERY: < >`) and tyre compounds (`TYRE: < >`) using the left/right arrow buttons.
3. **`CAR SETUP` (4-Wheel AC-Compatible Setup & Global Tuning)**:  
   Accessible from both the **CAR SELECT** screen and the **ONLINE** lobby screen. Each car supports 3 auto-saved preset slots (`PRESET 1` – `3`), a 4-wheel independent / left-right linked toggle (`L=R SYNC`), `COPY LEFT -> RIGHT`, `RESET TAB`, and `RESET ALL DEFAULT`:
   - **`TYRES & ALIGN`**: Adjust 4-wheel (`LF`/`RF`/`LR`/`RR`) `TYRE PRESSURE (PSI)`, `CAMBER ANGLE (DEG)`, `TOE ANGLE (+OUT / -IN)`, and `MAX STEER ANGLE (KNUCKLE LOCK)` (higher angles 55°–65° support deep drift & 90° backwards entries).
   - **`SUSPENSION`**: Adjust 4-wheel `WHEEL SPRING RATE (N/mm)`, `RIDE HEIGHT OFFSET (mm)`, `ANTI-ROLL BAR FRONT`, and `ANTI-ROLL BAR REAR`.
   - **`DAMPERS`**: Adjust 4-wheel `DAMPER BUMP / COMPRESSION (Ns/m)` and `DAMPER REBOUND / EXTENSION (Ns/m)`.
   - **`DRIVETRAIN`**: Adjust `LSD POWER LOCK (ACCEL)`, `LSD COAST LOCK (DECEL)`, `LSD PRELOAD TORQUE`, `BRAKE BIAS (FRONT / REAR)`, and `FINAL GEAR RATIO` (with per-gear theoretical top speed preview at the rev limiter).
   - **`TUNING`** *(Global driving settings applied to all cars)*:
     - **POWER**: Scale acceleration and engine output (30% to 400%)
     - **AIR DRAG**: Adjust aerodynamic drag affecting top speed (25% to 200%)
     - **LATERAL GRIP**: Tune tyre side-grip and drift slide characteristics (50% to 150%)
     - **BRAKE CURVE**: Adjust pedal response exponent (`1.0` linear – `3.0` progressive, default `1.8`)
     - **DRIFT BALANCE** / **DRIFT ANGLE**: Quick access to the 10-level `DRIFT BALANCE` (`STD (5)`) and `DRIFT ANGLE` (`STD (8)`) settings  
   *(Note: In Online multiplayer, `ACCEL MODEL` is fixed to `REAL`, `POWER` to `70%`, `AIR DRAG` to `100%`, and `LATERAL GRIP` to `100%` for fair competition. All other `CAR SETUP` parameters—tyres, alignment, suspension, dampers, drivetrain—as well as `BRAKE CURVE`, `DRIFT BALANCE`, and `DRIFT ANGLE` remain active.)*

---

## 6. Track & Layout Selection (`TRACK SELECT`)

1. Tap **"TRACK SELECT"** on the main menu.
2. Choose a built-in track or a track from your installed MOD collection, then tap **"SELECT TRACK"** to confirm.
   - **Built-in Original Tracks**:
     - **`POCKET CITY`**: 600m multi-zone drift playground (4-Corner Banked Oval, open Curb Gymkhana, Cyclone Bowl, Spiral Tower Jump, Vertical Loop, Skidpad, and streetlights)
     - **`POCKET INTERNATIONAL CIRCUIT`**: 8.1km high-speed international circuit with long straight, uphill S-curves, chicane, and banked corner
     - **`P-Han`**: 815m technical drift circuit inspired by Meihan C-Course
     - **`POCKETOUGE`**: 1.4km mountain pass drift loop with overpass/underpass, tunnel, and canyon bridge
     - **`POCKKO CIRCUIT`**: 1,053m flat technical drift & grip circuit with 12 flowing corners
3. If a track contains multiple layouts (drift layout, reverse, short circuit, etc.), switch them using the **"[LAYOUT]"** arrows.
4. **Environment Settings**: Configure **WRONG WAY** prevention (active on tracks with `ai/fast_lane.ai`) and **TIME OF DAY** on this screen.

---

## 7. Driving Controls & Universal Operations

These controls apply to both Single Player and Online Multiplayer. The UI automatically switches between **Landscape** and **Portrait** modes based on your device orientation (or your `SCREEN ORIENTATION` setting), and also supports **Gamepad / Controller** input.

### ① Landscape Touch Controls
- **Steering Wheel**:  
  Swipe the steering wheel on the left side of the screen (up to 900° rotation with smooth counter-steer assist).
- **Multi-Slider Pedal (Throttle, Brake, Handbrake, Reverse)**:
  - **Slide Up (`GAS ▲`)**: Throttle (Acceleration)
  - **Swipe Left (`◀ BRAKE`)**: Foot Brake (Deceleration / Stop)
  - **Swipe Right (`DRIFT ▶`)**: Analog Handbrake / Drift initiation (analog drift strength scales smoothly with swipe distance; swiping past halfway with throttle lifted at speed triggers a deep/backwards **Entry Throw**, and sliding back to center `GAS ▲` smoothly recovers grip)
  - **Slide Down (`▼ REVERSE`)**: Reverse gear
- **Transmission**:  
  Toggle between **`AT (AUTO)`** and **`MT (MANUAL)`** (selection is automatically saved; in MT, shift using **`◀ DOWN`** and **`UP ▶`**, while AT automatically handles drift upshift/downshift by horsepower and grip kickdown).
- **Lights & Horn**:
  - **`LIGHTS`**: Turn headlights and taillights ON / OFF
  - **`HIGH`**: High beams / pop-up headlights (on supported MODs)
  - **`EXTRA`**: Extra vehicle animation toggle (on supported MODs)
  - **`< TURN` / `TURN >`**: Left / Right turn indicators
  - **`HAZARD`**: Hazard warning flashers
  - **`HORN`**: Press and hold to sound the horn
- **Camera View, Cockpit Adjuster & HUD Helpers**:
  - **`VIEW`**: Switch between **Chase** (rear follow + pinch zoom), **Cockpit Neck On** (NeckFX-style dynamic head movement), and **Cockpit Neck Off** (chassis-locked cockpit). While in Cockpit view, a seat-position adjuster appears in the top-left (saved per car).
  - **`MAP`** / **`MIRROR`**: Toggle minimap and rear-view mirror overlays
  - **`FPS`**: Toggle the real-time FPS overlay ON / OFF
  - **`RESET`**: Reposition your car back onto the track
  - **`MENU`**: Pause driving session and display exit dialog
- **Offline `NPC` & `TANDEM` Assist (Landscape)**:
  - **`NPC`**: On offline tracks with an AI racing line (`ai/fast_lane.ai`), tap `NPC` to cycle `0 → 1 → 2 → 3 → 0` AI drift cars (same car model with alternate skins). Switch AI behavior between **`SIDE`** (side-by-side chase formation) and **`LEAD`** (lead car running ahead).
  - **`TANDEM`**: Available in Landscape when running with NPCs or in Online sessions. Tap to cycle `OFF → TNDM 1 → TNDM 2 → TNDM 3 → OFF` (`●` indicates a locked-on lead car):
    - **`TNDM 1`**: Gentle longitudinal distance spacing assist
    - **`TNDM 2`**: Semi-auto tandem (steering line assist + strong pull/brake + bumper-close collision shield; throttle remains manual)
    - **`TNDM 3`**: Full-auto drift tandem (automatic throttle/launch, drift angle sync, and bumper-close follow; manual input overrides anytime)
- **HUD Layout Customization**:
  - Tap **`MOVE UI`** to enter edit mode and freely drag HUD buttons (including `MAP`, `MIRROR`, `TANDEM`, etc.) to your preferred positions. Tap **`DONE [SAVE]`** to save, or **`RESET UI`** to restore defaults.

### ② Portrait Touch Controls
Rotating your device vertically activates the Portrait UI with a dedicated virtual pad designed for one-handed play:
- **Virtual Pad**:
  - **Left / Right Slide**: Steering
  - **Up / Down Slide**: Throttle / Brake & Reverse
- **Drive Mode Toggle**:
  - **`GYMKHANA`**: Flick sideways or upward sharply while steering to initiate and hold a drift (tap center to exit back to grip)
  - **`DRIFT`**: Automatically engages drift based on steering angle and holds through center slides
  - **`GRIP`**: Pure grip driving without drift assist
- **Portrait HUD Tools**:
  - Supports **`MAP`**, **`MIRROR`**, **`NPC`** (`SIDE` / `LEAD`), **`VIEW`**, **`FPS`**, **`RESET`**, **`HAZARD`**, **`LIGHTS`**, **`HORN`**, **`AT`/`MT`**, and **`MENU`**.
- **Pad Position & Size Customization**:
  - Tap **`MOVE PAD [POS]`** to drag the pad and buttons, or drag the bottom-right corner of the pad to resize it. Tap **`LOCK PAD [SAVE]`** to save, or **`RESET PAD`** to restore defaults.

### ③ Gamepad / Controller Controls
Supports Bluetooth / USB controllers (Xbox / XInput layout) for driving, menus, replay, and drone camera controls:
- **Default Driving Bindings (Customizable in `OPTIONS` → `CONTROLLER`)**:
  - **Left Stick**: Steering
  - **RT / LT**: Throttle / Brake & Reverse
  - **B**: Drift (Handbrake)
  - **RB / LB**: Shift Up / Shift Down
  - **Y / View / Menu**: Change View / Reset Car / Pause Menu
- **Gamepad Drift Hold & 2-Stage Auto Exit**:
  - Releasing **`B`** keeps drift mode active while sliding or counter-steering without unintended direction flips. Driving straight (`< 10°` slip angle) or holding neutral steering on throttle smoothly exits back to grip. Pulling **`B`** off-throttle above ~24 km/h initiates a backwards **Entry Throw**.
- **Menu & Replay Navigation**:
  - **D-Pad / Left Stick**: Move cursor
  - **A / B**: Confirm / Cancel (Back)
  - **X / Y**: Jump between sections or lists, **LB / RB**: Cycle left/right options
- *(Note: On-screen touch driving controls are automatically hidden while driving with a controller.)*

---

## 8. Single Player (`START`), `RACE MODE` & `LAP RECORDS`
- **Free Drive (`START`)**:
  - Select your car and track from the main menu, then tap **"START"** at the top to enter the track immediately.
  - Practice solo drifting, test `CAR SETUP` tweaks, or spawn **`NPC`** cars (and enable **`TANDEM`** in Landscape) for tandem practice.
- **Offline Race (`RACE MODE`)**:
  - Tap **"RACE MODE"** on the main menu to race against grip AI opponents on built-in circuit tracks (`POCKET INTERNATIONAL CIRCUIT`, `P-Han`, `POCKETOUGE`, `POCKKO CIRCUIT`) or external circuit MODs with a closed `ai/fast_lane.ai`.
  - Configure **`LAPS`** (`1`–`20`), **`NPC CARS`** (`1`–`5`, total up to 6 cars with player starting last on grid), and **`AI LEVEL`** (`EASY` / `NORMAL` / `HARD`), then tap **`START RACE`**.
  - Features countdown start, launch traction control, slipstream tow, live `POS` / `LAP` HUD, and post-race results (`RETRY` / `BACK TO MENU`).
- **Lap Records (`LAP RECORDS`)**:
  - Personal best lap times are saved automatically per track, layout, and physics mode (`REAL` / `ARCADE`). Tap **"LAP RECORDS"** on the main menu to browse rankings by vehicle or delete entries.

---

## 9. Online Multiplayer (`ONLINE`)
Connect to unofficial Assetto Corsa servers (**acServer / AssettoServer**) and drive with other players.

1. **Preparation**: Install the exact car and track MODs specified by the server with identical folder names.
2. Tap **"ONLINE"** in the menu, enter the server IP and HTTP port (usually `8081`), and tap **"GET INFO"** (or pick a bookmarked server from **`SERVER LIST`** / save with **`SAVE SERVER`**).
3. Select an available car, slot/skin, and tyre, optionally adjust **`CAR SETUP`**, **`ONLINE PERFORMANCE`** lightweight settings, or toggle **`[X] RECORD REPLAY`**, and tap **"JOIN"** to connect.
   - **`ONLINE PERFORMANCE` (Online-only)**: Adjust **`ONLINE TEX`** (`OFF` / `512` / `256` / `128` / `64`) and **`MAX CARS`** (`0 (OFF)` / `2` / `4` / `6` / `8` / `12`) before joining to reduce memory usage and stabilize framerate on busy servers. When enabled, remote cars automatically prioritize `_lod` models and shared audio banks without affecting offline play, replays, or your own car.

> **🔗 One-Tap Join via Deep Link URLs**  
> Simply tapping an Assetto Corsa server join link (e.g. `acmanager://...` or `https://acstuff.ru/s/...`) shared in Discord or websites will launch POCKET CORSA and fill in the server details automatically.

4. **Online In-Session HUD**:
   - **`CHAT`**: Send and receive text messages (supports `/` server commands)
   - **`< VIEW` / `VIEW >`**: Spectate other players in real-time
   - **`TIMES`**: Live leaderboard
   - **`LAP`**: Toggle lap timing overlay (on tracks with timing lines)
   - **`PIT`**: Return to pit
   - **`DRONE`**: Launch the Drone Camera (Free / Follow / Cinema)
   - **`HIDE UI`**: Hide all HUD controls for clean screenshots or video recording (tap the top or bottom edge of the screen to reveal **`SHOW UI`**)

> **⚠️ Notice**  
> When joining an online server, please always strictly respect and follow the rules established by each server (including whether physics or steering assists such as `TANDEM` (`TNDM 2` / `TNDM 3`) are permitted).

---

## 10. Replay System (`REPLAY THEATER`)
Record, review, share, and preserve your driving sessions.

- **Playback, Share & Management**:  
  Watch replays right after a run or access saved `.pcr` replays anytime from **`REPLAY`**. Tap **`PLAY REPLAY`** to watch, **`SHARE`** to send via the OS share sheet, or **`DELETE`** to remove a replay. Shared `.pcr` replay links can also be imported directly (`IMPORT REPLAY?`).
- **Camera Angles**:  
  Inspect your lines from **Chase** (with Free Orbit swipe & `Reset View`), **Cockpit Neck On / Off** (with seat adjuster), dramatic **Trackside TV Cameras (`TV CAM`)**, or the **Drone Camera (`DRONE`)**:
  - **`MODE: FREE`**: Drag the left half of the screen (virtual stick) to fly, drag the right half to look around, use **`UP` / `DOWN`** for altitude, **`SPEED: SLOW / MID / FAST`**, and **`RESET`**.
  - **`MODE: FOLLOW`**: Tracks the target vehicle with adjustable orbit, distance, and height.
  - **`MODE: CINEMA`**: Automated motorsport-style camera cuts (static pan, telephoto, fly-by, heli orbit, front chase, side-by-side, low rear wheel) with **`NEXT SHOT`**.
- **Playback Controls**:  
  Adjust playback speed (`SPEED`) and scrub through the timeline seek bar (also supports gamepad controls).

---

## 11. Notice & Disclaimer

- This application does not contain any copyrighted car models, track meshes, textures, sounds, or commercial game data.
- This application dynamically loads and runs user-provided MOD files located on device storage.
- CSP-encrypted or protected MODs cannot be displayed or loaded properly. There are no plans to support them in the future.
- This application is a completely original, standalone project built from scratch using Unity (with zero code derived from Assetto Corsa or any other applications). Therefore, vehicle physics and behavior naturally differ from official Assetto Corsa.
- This is an unofficial, non-profit community project created by individuals and is not affiliated with, endorsed by, or associated with Kunos Simulazioni, Digital Bros, or 505 Games.
- All MODs are created for Assetto Corsa by third-party creators. The authors of this app and individual MOD creators have no affiliation with each other. Please do not contact MOD authors regarding this application.
- The developers and contributors assume no liability or responsibility for any damages, losses, or troubles arising from the use (or inability to use) of this application. Use at your own risk.

---

## 12. Terms, Credits & Third-Party Licenses (`CREDITS / LICENSE`)

### Credits & Links
- **Planning & Development**: [ファイヴ](https://github.com/Five-GT)
- **Technical Assistance**: [Noel “Excël” Minamino](https://github.com/NoelMinamino)
- **GitHub**: https://github.com/Five-GT/PocketCorsa
- **X**: `@f_i_v_e`
- **YouTube**: https://www.youtube.com/@ファイヴ_5

Copyright 2026 ファイヴ

### Terms & Telemetry
- This application is provided free of charge for personal, non-commercial, and simulation research purposes. It is closed-source; reverse engineering, commercial use, and unauthorized redistribution are prohibited.
- All rights and responsibilities for any MOD data loaded by the user belong to the respective user and rights holders (see Section 11 for full disclaimers).
- This application uses **Firebase Analytics** and **Firebase Crashlytics** to collect anonymous usage events, device/OS hardware diagnostics, and crash reports solely for stability and app improvement. No personal information or user MOD files are collected or uploaded.
- Open-source third-party software licenses used in this application are listed below (also available in-app via **CREDITS / LICENSE** → **LICENSES**).

### Third-Party Software Notices and Information
This application incorporates the following third-party software components:

1. **Firebase Unity SDK / External Dependency Manager for Unity** — Copyright (c) Google LLC — **Apache License, Version 2.0**
2. **DirectXTex** — Copyright (c) Microsoft Corporation — **MIT License**

<details>
<summary>View Full Third-Party License Texts (Apache License 2.0 / MIT License)</summary>

```text
THIRD-PARTY SOFTWARE NOTICES AND INFORMATION

This application incorporates the following third-party software components:

================================================================================
1. Firebase Unity SDK / External Dependency Manager for Unity
================================================================================
Copyright (c) Google LLC

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated into the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Work; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Work, in at least one of the
          following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own notices
          within Derivative Works that You distribute, alongside or
          as an addendum to the NOTICE file from the Work, provided
          that such additional notices cannot be construed as modifying
          the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have with
      Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including but not limited to any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions granted under this
      License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law or agreed to in writing, shall
      any Contributor be liable to You for damages, including any direct,
      indirect, special, incidental, or consequential damages of any
      character arising as of the Work or out of the use or inability to
      use the Work (including but not limited to damages for loss of
      goodwill, work stoppage, computer failure or malfunction, or any and
      all other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to support,
      and/or accept liability, indemnity, or other obligations consistent
      with this License. However, in accepting such obligations, You may
      act only on Your own behalf and on Your own responsibility, and not
      on behalf of any other Contributor, and only if You accept to indemnify,
      defend, and hold each Contributor harmless from any liability
      incurred by, or claims arising against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS


================================================================================
2. DirectXTex
================================================================================
Copyright (c) Microsoft Corporation.

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
