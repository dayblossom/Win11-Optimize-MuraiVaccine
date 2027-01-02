Note (Jan 2, 2027, 07:39 AM EST): I had already uploaded the video to YouTube, and I just realized I forgot to add the link here on GitHub until now. My mistake!
https://www.youtube.com/watch?v=GkOkawCSfG4

# [Act 6] Comprehensive Multi-Workload Verification

<img width="2560" height="1440" alt="111" src="https://github.com/user-attachments/assets/6c984ced-7eab-4d15-8309-9e3cfaa13ba9" />

https://www.youtube.com/watch?v=GkOkawCSfG4


> **Screenshot:**
> **Background Reference:** For the origin of this verification series, please check out [Act 1](https://youtu.be/0EmuX_i5A9I) first.

---

## 📌 Overview & Series Progression

In **Act 6**, everything explored across the previous Acts is combined onto a single stage to test what a comprehensive multi-workload browser setup can actually achieve under real-world conditions.

* **Act 1:** Checked baseline sync stability using [VsyncTester](https://vsynctester.com).
* **Act 2:** Opened the same VsyncTester address across two identical Chrome windows to observe interference and measurement behavior.
* **Act 3:** Combined VsyncTester, 4K YouTube, a local video file, and a live stream simultaneously.
* **Act 4:** Tested long-term stability and live streaming viability over a full hour.
* **Act 5:** Verified that Chrome can natively play 144fps video + audio beyond the standard 60fps limit.
* **Act 6:** Integrates a real-time **WebGL benchmark** into the mix alongside all previous workloads simultaneously.

To gather deeper diagnostic telemetry during the run, lightweight custom scripts were injected into the browser—adding the dropped-frame counter for the 144fps local player from Act 5, alongside an active ping and latency calculator for the WebGL window.

---

## 🖥️ Screen Layout

The screen layout is arranged so every workload and telemetry metric can be monitored at a glance:

| Position | Workload / Diagnostic Tool |
| :--- | :--- |
| **Top Left** | 4K AV1 YouTube Playback (`3,168 frames`, `5 drops`) |
| **Bottom Left** | 144fps Local Video Player + Audio Loop (`1080p 144fps`) |
| **Center** | [RunCell WebGL Fluid Simulation](https://www.runcell.dev/tools/webgl-fluid-simulation) + Custom Latency OSD |
| **Top Right** | [VsyncTester](https://vsynctester.com) (`144.000025 Hz`, `vsyncmark 629`) |
| **Bottom Right** | Keyboard & Mouse Input OSD (`NohBoard`) |

---

## 🔍 Notes from the Process

### 1. Chrome 158 vs. Chrome 159 Multi-Window Scaling
During initial rehearsals on **Chrome 158**, running three or more separate browser windows caused the 144fps video playback to behave abnormally. While splitting tabs across two browser windows worked easily for a 2x2 grid, updating to **Chrome 159** allowed the browser to handle multiple separate instances much better than expected. Just as tab splitting was intentionally avoided in Act 5, the instance count was pushed to **four separate browser windows** to maximize difficulty.

### 2. Window Scaling & Continuous Load Verification
Shrinking the 144fps player window reduces its rendering footprint compared to the full-sized run in Act 5. However, because the video remains actively decoding on a continuous loop, frame drops are actively tracked, and audio output stays live, the combined multi-window workload remains demanding enough to serve as a valid stress test.

### 3. Input Visualization & Objective Latency Telemetry
The WebGL simulation was placed at the center to visually verify keyboard and mouse responsiveness through interactive fluid dynamics. To make physical inputs visible on screen, **NohBoard** was added—and custom scripts were written to display objective latency metrics (`Local Click: 3.50 ms` | `Net Ping RTT: 11.4 ms` | `Total Feel: 15.3 ms`).

### 4. Phase Behavior & Final Recording Spike
While a completely motionless phase line was the ideal target, observing a slight phase wobble that recovers immediately carries meaningful diagnostic value—so the run was uploaded unedited as-is. *(Note: The red phase spike at the very end is triggered by the keyboard shortcut used to stop the OBS recording.)*

---

## 💡 Practical Implications

Seeing a standard, unflagged web browser handle **4K video, 144fps local playback, WebGL physics, and flat VSYNC** simultaneously highlights how far browser-based streaming and web gaming can evolve. At the very least, with Chrome already capable of smooth 144fps playback at QHD, high-framerate live sports broadcasts on the web are entirely viable.

> **Quick Note for Viewers:**  
> If you notice the two-line `"VSYNC"` text flickering rapidly at the top right, that is normal behavior—not a glitch. The test alternates between red and cyan on every single frame (144 times per second at 144Hz) to verify frame-accurate synchronization. Because YouTube caps playback at 60fps, this flickering cannot be avoided in the 60fps teaser upload.

---

## ⚙️ Test Environment & Specifications

* **CPU:** AMD Ryzen 7 5700X
* **RAM:** 16GB DDR4
* **GPU:** NVIDIA GeForce RTX 3070
* **Monitor:** LG 32" QHD 144Hz (`32GK750F`)
* **OS:** Windows 11 Pro
* **Browser:** Google Chrome `159.0.8154.59` (64-bit) Incognito Mode
* **Background Condition:** Antivirus, Ransomware Shield, Firewall active
* **Capture:** Native QHD 1440p 60fps, One-take Unedited (OBS Studio)

---

### 🙏 Credits & Acknowledgments
* VSYNC synchronization testing powered by [VsyncTester](https://vsynctester.com) (Jerry Jongerius).
* WebGL fluid simulation tested via [RunCell WebGL Fluid Simulation](https://www.runcell.dev/tools/webgl-fluid-simulation) (based on Pavel Dobryakov's open-source WebGL Fluid Simulation).
