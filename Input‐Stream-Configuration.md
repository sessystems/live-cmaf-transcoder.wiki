This section explains how to configure the input stream that will be re-encoded into DASH or HLS output formats.

![Input Stream Configuration](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_input_stream.png)

---

# Stream Name

A human-readable name used to identify your transcode instance.  
This name may appear in logs or dashboards to help distinguish between multiple streams.

---

# Input URL

The URL of the live input stream.  

**Supported protocols:**  
`srt`, `rtp`, `udp`, `http`

**Requirements:**  
- The input must be a **live stream**.
- It should contain **one video track** and **one audio track**.
- **Video codecs supported:** `H.264`, `H.265`
- **Audio codecs supported:** `AAC`, `AC3`, `MP3`

---

# Deinterlace

Enable this option only if your input stream is **interlaced**.  

---

# 🚀 Acceleration

Select the **GPU device** to use for hardware-accelerated transcoding.
The drop down list shows all supported GPU detected on the machine for transcoding

- The dropdown list displays all **supported GPU devices** detected on the system that are available for transcoding.
- Choosing a GPU enables **hardware acceleration**, which significantly improves encoding performance and reduces CPU usage.
- If no compatible GPU is detected, the system will automatically **fall back to software-based transcoding**.

---

# SRT Options

These settings are only applicable if the input stream uses the **SRT protocol**.

## Mode

Specify the SRT connection mode:

- **Caller** – Initiates the connection to a remote listener.
- **Listener** – Waits for a remote caller to connect.
- **Rendezvous** – Both peers initiate the connection (used for NAT traversal).

## Connection Timeout

Define the timeout duration (in milliseconds) for establishing the SRT connection.

## Latency

Sets the latency buffer (in milliseconds). This delay helps absorb jitter and allows time for packet retransmissions to arrive, improving playback quality under unstable network conditions.

---
