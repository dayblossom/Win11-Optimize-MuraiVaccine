https://youtu.be/eqRrd3gNh2s

> **Verification and Documentation Notice**
> This document is a quantitative synchronization archive based on a **one-take, unedited video recording**. The primary verification standard for all telemetry, pacing graphs, and frame timing is the official YouTube video release linked below.

# Act. 3: Quad-Pane 144Hz DWM VSYNC Stress Test (4K AV1 YouTube + Dual PotPlayer Live Switch) — DoReMi Sync

* **Primary Verification Video:** [[Act. 3] DWM 144Hz 0.0ms Chrome VSYNC Test: 4K AV1 YouTube + 2 PotPlayers Live Switch —DoReMi Sync](https://youtu.be/eqRrd3gNh2s)
* **Prerequisite Reference:** [Act. 1 — San FranSYNCo](https://youtu.be/0EmuX_i5A9I)
* **Verification Tool:** [vsynctester.com](https://vsynctester.com "vsynctester.com VSYNC synchronization tester") (Credit to Jerry Jongerius)
* **Test Scenario:** **4-Quadrant Concurrent Media & Live Stream Switching at 144Hz**
https://youtu.be/eqRrd3gNh2s
---

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/3269a0b0-f26c-4c53-8c89-b40fd33111e7" />


## 1. Test Environment & Conditions

* **CPU:** AMD Ryzen 7 5700X (Stock 65W TDP / 76W PPT Limit, No Manual Overclock)
* **Memory:** 16GB DDR4 (JEDEC Standard, Dual Channel)
* **GPU:** NVIDIA GeForce RTX 3070 (Stock Profile)
* **Monitor:** LG 32" QHD (2560x1440) 144Hz (Direct DP 1.4 Uncompressed, FreeSync Active, SDR)
* **OS:** Windows 11 Pro (64-bit)
* **Browser:** Google Chrome 159.0.8154.59 (Official Build, 64-bit, Incognito Mode, Default Flags)
* **Background Conditions:** Antivirus, Ransomware Shield, and Firewall Active
* **Recording Method:** Native QHD (1440p) 60fps One-Take Unedited via OBS Studio

---

## 2. Quad-Pane Workload Architecture

The 32" QHD desktop is partitioned into four concurrent quadrants to stress Windows Desktop Window Manager (DWM) composition, hardware video decoders, and CPU frame-interpolation pipelines simultaneously:

1. **Quadrant 1 (Browser Media):** Google Chrome playing 4K AV1 YouTube stream.
2. **Quadrant 2 (VSYNC Oscilloscope):** Real-time 144Hz VSYNC phase and inter-frame cadence monitoring via `vsynctester.com`.
3. **Quadrant 3 (PotPlayer Instance #1):** Local 720p playback (`Ice_Edge_720p.mp4`) processed via LAV Filters + AviSynth real-time 60fps frame interpolation, followed by live network stream switching.
4. **Quadrant 4 (PotPlayer Instance #2):** Local 720p playback (`Russell_Terminus_720p.mp4`) processed via LAV Filters + AviSynth real-time 60fps frame interpolation, transitioning dynamically to standard hardware (HW) decoding upon live YouTube stream URL injection and resolution switching.

---

## 3. Telemetry & Synchronization Observations

* **AviSynth Frame-Interpolation & Live-Switch Behavior:** Brief pauses immediately upon playback initialization or timeline seeking are expected characteristics of real-time LAV + AviSynth 60fps frame conversion. When loading live network streams and switching resolutions on the second PotPlayer instance, AviSynth cleanly disengages and falls back to standard hardware decoding without destabilizing the DWM compositor.
* **Chromium 159 Baseline Note:** Following the update to Chrome 159.0.8154.59, minor transient micro-stutter increases slightly compared to Chrome 158 under extreme multi-decoder contention, yet overall 144Hz DWM VSYNC synchronization remains intact.
* **60fps Capture Aliasing Note:** The rapid red/cyan flickering of the top `VSYNC` indicator is an expected optical artifact of capturing a 144Hz alternating signal (144 flips/sec) within YouTube's 60fps playback ceiling.

---

## 4. Video Sources & Credits

* **4K AV1 YouTube Playback & Live Stream Source:** [NASA Johnson Space Center (@ReelNASA)](https://www.youtube.com/@ReelNASA "NASA Johnson Space Center YouTube")
* **Local 720p Test Clips:** [NASA Scientific Visualization Studio](https://www.nasa.gov "NASA Official Website") — *Ice Edge* (`Ice_Edge_720p.mp4`) & *Russell Terminus* (`Russell_Terminus_720p.mp4`)

