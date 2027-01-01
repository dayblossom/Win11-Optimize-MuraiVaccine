https://youtu.be/AayrT5qz8qc

> **Verification and Documentation Notice**
> This document is a quantitative synchronization archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry, pacing graphs, and frame timing is the official YouTube video release linked below.

# Act. 5: Native 1080p 144fps Local Browser Video Playback & VSYNC Oscilloscope — Over the Syncbow

* **Primary Verification Video:** [[Act 5] Chrome 1080p 144fps Local Video Playback & VSYNC Oscilloscope - Over the Syncbow][(https://youtu.be/AayrT5qz8qc)](https://youtu.be/AayrT5qz8qc)
* **Original 144fps Sample Release:** [GitHub Release `5700x-act5` (Includes 144fps Original MP4)](https://github.com/dayblossom/Win11-Optimize-MuraiVaccine/releases/tag/5700x-act5)
* **Prerequisite Reference:** [Act. 1 — San FranSYNCo](https://youtu.be/0EmuX_i5A9I)
* **Verification Tool:** [vsynctester.com](https://vsynctester.com "vsynctester.com VSYNC synchronization tester") (Credit to Jerry Jongerius)
* **Test Scenario:** **Concurrent 1080p 144fps Local Video Playback + 144Hz VSYNC Oscilloscope**

---
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/c5d4ebf2-c8ed-43a5-804a-3c48cb38e6a0" />

## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **GPU:** NVIDIA GeForce RTX 3070 (Stock Profile)
* **Monitor:** LG 32" QHD (2560x1440) 144Hz (Direct DP 1.4 Uncompressed, FreeSync Active, SDR)
* **OS:** Windows 11 Pro 24H2 (64-bit)
* **Browser:** Google Chrome 159.0.8154.59 (Official Build, 64-bit, Incognito Mode, Unmodified Stock Flags, Dual-Window)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) **144fps** One-Take Unedited via OBS Studio

---

## 2. Local 144fps Video Sample Specifications

Because online streaming platforms cap playback at 60fps, a custom high-bitrate 144fps test stream was generated locally via FFmpeg to verify native browser 144Hz video presentation:

| Parameter | Specification |
| :--- | :--- |
| **Resolution & Frame Rate** | `1920x1080` @ **144fps** |
| **Video Codec & Bitrate** | **H.264 (AVC1)**, `28.9 Mbps` |
| **Audio Codec & Bitrate** | **AAC**, `48kHz`, `152 kbps` (Audio Enabled) |
| **Sample Duration** | 1 Minute Verification Loop (Metadata Stripped) |

---

## 3. Telemetry & Methodology Notes

* **Dual-Window Synchronization:** The left Chrome window decodes and presents the 1080p 144fps local video file while the right window simultaneously runs the `vsynctester.com` 144Hz oscilloscope to verify zero phase drift across DWM composition.
* **Sensor Polling Isolation:** `HWiNFO64` was intentionally closed during capture because periodic hardware sensor polling intervals introduced measurable phase perturbations on the 144Hz oscilloscope under simultaneous 144fps video decoding.
* **Stock Purity Standard (H.264 vs. HEVC):** While initial exploratory runs decoded HEVC using custom Chrome flags/GPU overrides, the final verification run was re-recorded using standard H.264 (AVC1) on a completely unmodified, default-flag Chrome installation.
* **Native 144fps Capture & YouTube 60fps Ceiling:** Unlike earlier 60fps captures, this session was recorded natively at **144fps** in OBS Studio (with the unedited 144fps MP4 available in the linked GitHub release). On YouTube, the rapid red/cyan flickering of the top `VSYNC` indicator persists solely due to YouTube's 60fps playback ceiling.
