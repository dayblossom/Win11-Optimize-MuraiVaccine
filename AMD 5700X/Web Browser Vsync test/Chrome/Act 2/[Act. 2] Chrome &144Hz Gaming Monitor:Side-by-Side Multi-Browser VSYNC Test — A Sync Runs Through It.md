https://youtu.be/Rkxsj6h77po

> **Verification and Documentation Notice**
> This document is a quantitative synchronization archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry, pacing graphs, and frame timing is the official YouTube video release linked below.
>
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/96d659da-de3b-43ce-b3bd-6392bafdfd14" />



# Act. 2: Side-by-Side Multi-Browser 144Hz VSYNC Synchronization — A Sync Runs Through It

* **Primary Verification Video:** [[Act. 2] Chrome &144Hz Gaming Monitor:Side-by-Side Multi-Browser VSYNC Test — A Sync Runs Through It](https://youtu.be/Rkxsj6h77po)
* **Prerequisite Reference:** [Act. 1 — San FranSYNCo](https://youtu.be/0EmuX_i5A9I)
* **Verification Tool:** [vsynctester.com](https://vsynctester.com "vsynctester.com VSYNC synchronization tester") (Credit to Jerry Jongerius)
* **Test Scenario:** **Concurrent Multi-Window 144Hz VSYNC Lock** (Side-by-Side Execution) https://youtu.be/Rkxsj6h77po

---

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **GPU:** NVIDIA GeForce RTX 3070 (Stock Profile)
* **Monitor:** LG 32" QHD (2560x1440) 144Hz (Direct DP 1.4 Uncompressed, FreeSync Active, SDR)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Google Chrome 158.0.8127.37 (Official Build, 64-bit, Incognito Mode, Default Flags)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio

---

## 2. Multi-Window Synchronization Observations

* **Concurrent DWM Composition Stability:** Running multiple `vsynctester.com` browser windows side-by-side simultaneously on a 144Hz display tests whether Windows Desktop Window Manager (DWM) composition and browser compositor threads introduce phase contention or frame drops. Both windows maintain synchronized 144Hz cadence without mutual interference.
* **60fps Capture Aliasing Note:** The rapid red/cyan alternating flicker on the top `VSYNC` text indicators across both windows is an expected optical artifact of recording a 144Hz alternating signal (144 flips/sec) within YouTube's 60fps playback ceiling, confirming uninterrupted 144Hz frame delivery.
* **Purity Standard:** Executed in clean Incognito sessions without custom browser flags or third-party tweak utilities, reflecting pure OS-level interrupt and scheduler stability.
