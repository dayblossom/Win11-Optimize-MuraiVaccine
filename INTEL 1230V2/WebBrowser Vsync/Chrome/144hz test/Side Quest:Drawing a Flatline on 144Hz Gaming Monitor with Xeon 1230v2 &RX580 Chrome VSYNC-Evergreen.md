> **Verification and Documentation Notice**
> This document is a quantitative synchronization archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry, pacing graphs, and frame timing is the official YouTube video release linked below.

# Side Quest: 144Hz Gaming Monitor VSYNC Flatline on Legacy Xeon E3-1230 v2 & RX 580 — Evergreen

* **Primary Verification Video:** [Side Quest:Drawing a Flatline on 144Hz Gaming Monitor with Xeon 1230v2 &RX580 Chrome VSYNC-Evergreen](https://youtu.be/8mjmz2Uitug)
* **Prerequisite References:** [Act. 1 — San FranSYNCo](https://youtu.be/0EmuX_i5A9I) | [Xeon E3-1230 v2 Reassembly & Speedometer 3.1](https://youtu.be/h6yrEDb1ye8)
* **Verification Tool:** [vsynctester.com](https://vsynctester.com "vsynctester.com VSYNC synchronization tester") (Credit to Jerry Jongerius)
* **Test Scenario:** **144Hz Native Flatline Synchronization on Legacy 2012 Ivy Bridge Hardware**

---

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/3cd1e598-70d8-4c89-933d-8465c67b142c" />

## 1. Test Environment & Conditions

* **CPU:** Intel Xeon E3-1230 v2 (4C/8T, Ivy Bridge, Invariant TSC Reference Baseline, Non-OC)
* **Motherboard:** ASRock Z77 Extreme4
* **Memory:** 16GB (4x4GB) G.SKILL Ripjaws DDR3 XMP
* **GPU:** XFX Radeon RX 580
* **Monitor:** LG 32" QHD (2560x1440) 144Hz (Direct DisplayPort 1.4 Uncompressed Connection)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Google Chrome 158.0.8127.37 (Official Build, 64-bit, Incognito Mode, Default Flags)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio with Expanded Multi-Column HWiNFO64 OSD

---

## 2. Synchronization & Telemetry Observations

* **Full 144Hz DisplayPort Validation:** Because the LG 32" QHD gaming monitor caps HDMI input at 100Hz by factory default, the DisplayPort cable was temporarily routed directly from the primary rig to unlock the full **144Hz** refresh ceiling (`6.94ms` frame budget) on the legacy Xeon E3-1230 v2 + RX 580 configuration.
* **Multi-Column Sensor Telemetry Load:** `HWiNFO64` was stretched across multiple columns along the bottom of the screen to maintain full real-time hardware transparency while imposing a steady background sensor polling load during the 144Hz VSYNC test.
* **Legacy Hardware VSYNC Flatline:** Despite utilizing a 2012-era Ivy Bridge processor and Polaris GPU on Windows 11 Pro, pure OS-level interrupt and scheduler optimization sustains a clean 144Hz VSYNC flatline without phase drift.
* **60fps Capture Aliasing Note:** The rapid red/cyan flickering of the top `VSYNC` indicator in the video is an expected optical artifact of capturing a 144Hz alternating frame signal (144 flips/sec) within YouTube's 60fps playback ceiling.
* **Purity Standard:** Executed in a clean Incognito session without custom browser flags or third-party tweak utilities.
