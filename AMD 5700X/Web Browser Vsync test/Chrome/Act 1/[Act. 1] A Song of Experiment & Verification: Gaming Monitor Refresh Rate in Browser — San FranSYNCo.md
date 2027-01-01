https://youtu.be/0EmuX_i5A9I

> **Verification and Documentation Notice**
> This document is a quantitative synchronization archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry, pacing graphs, and frame timing is the official YouTube video release linked below.

<img width="916" height="612" alt="image" src="https://github.com/user-attachments/assets/0f38b1d0-a6ec-4dfb-b2ab-4cab59b1c9fa" />


# Act. 1: Gaming Monitor Refresh Rate & VSYNC Flatline Verification — San FranSYNCo

* **Primary Verification Video:** [[Act. 1] A Song of Experiment & Verification: Gaming Monitor Refresh Rate in Browser — San FranSYNCo](https://youtu.be/0EmuX_i5A9I)
* **Verification Tool:** [vsynctester.com](https://vsynctester.com "vsynctester.com VSYNC synchronization tester") (Credit to Jerry Jongerius)
* **Target Synchronization:** **144Hz Native Flatline** (Zero-Drift Frame Pacing)
https://youtu.be/0EmuX_i5A9I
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

## 2. Synchronization & Telemetry Observations

* **144Hz VSYNC Flatline:** Unlike standard Windows desktop and browser environments where DWM composition or timer jitter introduces periodic VSYNC phase drift, the frame VSYNC offset and inter-frame intervals remain locked to a clean, flat horizontal line at 144Hz.
* **60fps Capture Aliasing Note:** The rapid red/cyan flickering of the top `VSYNC` indicator in the video is an expected optical artifact of capturing a 144Hz alternating frame signal (144 flips/sec) within YouTube's 60fps playback ceiling, confirming uninterrupted per-frame cadence at native 144Hz.
* **Purity Standard:** Executed in a clean Incognito session without custom browser flags or third-party tweak utilities, demonstrating pure OS-level interrupt and scheduler stability.
