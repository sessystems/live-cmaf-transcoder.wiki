# Input Stream Configuration

This section explains how to configure the input stream that will be re-encoded into DASH or HLS output formats.

![Input Stream Configuration](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_input_stream.png)

---

## Stream Name

A human-readable name used to identify your transcode instance.  
This name may appear in logs or dashboards to help distinguish between multiple streams.

---

## Input URL

The URL of the live input stream.  

**Supported protocols:**  
`srt`, `rtp`, `udp`, `http`

**Requirements:**  
- The input must be a **live stream**.
- It should contain **one video track** and **one audio track**.
- **Video codecs supported:** `H.264`, `H.265`
- **Audio codecs supported:** `AAC`, `AC3`, `MP3`

---

## Deinterlace

Enable this option only if your input stream is **interlaced**.  

---

## 🚀 Acceleration

Select the **GPU device** to use for hardware-accelerated transcoding.
The drop down list shows all supported GPU detected on the machine for transcoding

- The dropdown list displays all **supported GPU devices** detected on the system that are available for transcoding.
- Choosing a GPU enables **hardware acceleration**, which significantly improves encoding performance and reduces CPU usage.
- If no compatible GPU is detected, the system will automatically **fall back to software-based transcoding**.

---

## SRT Options

These settings are only applicable if the input stream uses the **SRT protocol**.

### Mode

Specify the SRT connection mode:

- **Caller** – Initiates the connection to a remote listener.
- **Listener** – Waits for a remote caller to connect.
- **Rendezvous** – Both peers initiate the connection (used for NAT traversal).

### Connection Timeout

Define the timeout duration (in milliseconds) for establishing the SRT connection.

---

# Video Adaptation Sets Configuration

This section explains how to configure **Video Adaptation Sets**, which define the various video qualities (resolutions, bitrates, etc.) made available in the DASH/HLS output.

![Video Adaptation Set Configuration](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_video_adaptation_sets.png)

You can create **multiple Video Adaptation Sets** by clicking the **`+` button**.  
Each set can include one or more video representations encoded at different qualities.

---

## Video Adaptation Set

Each Video Adaptation Set groups multiple video representations encoded using the same settings (codec, frame rate, aspect ratio).

---

### Video Encoder

Select the video codec to be used for encoding all representations in this adaptation set.  

**Supported codecs:**
- `H.264`
- `HEVC (H.265)`

Choose the codec that best fits your device compatibility and performance requirements.

---

### Frame Rate

Specify the number of frames per second (fps) to be encoded.

- This should match the **actual frame rate** of your input stream.
- Mismatched frame rates may result in **dropped or repeated frames**, which can impact video smoothness.

---

### Aspect Ratio

Choose the aspect ratio for the video output.

**Options:**
- **Default** – Use the aspect ratio of the input stream.
- **16:9** – Widescreen (common for HD content).
- **4:3** – Often used for older TV content.

---