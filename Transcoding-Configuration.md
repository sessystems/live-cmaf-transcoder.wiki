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

## Video Representation

A **Video Adaptation Set** can include multiple representations, each representing a different quality or resolution of the video stream.

![Video Representation](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_video_representation.png)

To add a new representation, click the **`+` button**. A popup will prompt you to select a template for automatic configuration of Full HD, HD, or SD representations with pre-defined parameters.

---

### Resolution

The resolution of the video in pixels (width x height).

Choose the resolution that best fits your target device or platform.

---

### Bitrate

The **average target bitrate** for the video representation.

Set this value according to your desired quality and streaming requirements. Higher bitrates typically result in better video quality but require more bandwidth.

---

### Max Bitrate

The **maximum bitrate** for the video representation.

- This allows for **variable bitrate encoding**.
- Set this equal to the **Bitrate** for **constant bitrate encoding**.
- **Max Bitrate** should be greater than or equal to the **Bitrate**.

---

### Preset (Software acceleration only)

This option is available only when **software acceleration** is selected.

- **Fast** – Prioritizes fast encoding with lower CPU usage, but results in lower video quality.
- **Slow** – Prioritizes higher video quality with more CPU usage, but results in slower encoding.

---

### Profile

Choose the video profile for the encoding:

- **Main** – Standard video profile, suitable for most applications.
- **High** – Higher video profile, providing better video quality and efficiency.

---

### Text Insertion (Optional)

Enable **Text Insertion** to overlay text onto the video representation.

#### Text

Enter the text you want to display on the video.  
The following templates are supported for dynamic text:

- `%{localtime\: %X}` – Displays the **current time** when the frame is encoded.
- `%{pts\: hms}` – Displays the **Presentation Timestamp (PTS)** of the frame.

#### Font Size

Specify the size of the text in the video representation.

#### Font Color

Choose the color of the text.

#### Text Position

Set the position of the text within the video frame.

- **Vertical Position:**
  - **Top** – Position the text at the top of the frame.
  - **Middle** – Position the text in the center of the frame.
  - **Bottom** – Position the text at the bottom of the frame.

- **Horizontal Position:**
  - **Left** – Position the text on the left side of the frame.
  - **Right** – Position the text on the right side of the frame.
  - **Center** – Position the text in the center of the frame.

---

# Audio Configuration

This section describes how to configure the encoding of an audio representation.

![Audio Representation](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_audio_representation.png)

---

## Encoder

Select the codec to be used for encoding the audio track.

**Supported encoders:**
- **AAC using Fraunhofer FDK** – High-quality AAC encoding with Fraunhofer's FDK AAC codec.
- **AAC using FFMPEG implementation** – AAC encoder based on the FFMPEG library.

---

## Profile

Choose the **audio profile** for your track.

**Available profiles:**
- **LC (Low Complexity)** – Standard AAC profile, suitable for most use cases.
- **HE-AAC (High-Efficiency AAC)** – A more efficient AAC profile designed for low-bitrate audio streaming.
- **HE-AAC v2** – Enhanced version of HE-AAC, providing better quality at even lower bitrates.

---

## Bitrate

Specify the **bitrate** for the audio track. 

Choose a higher bitrate for better quality, and a lower bitrate for reduced bandwidth usage.

---

## Sample Rate

Specify the **sample rate** for the audio track. Common values are:
- **44.1 kHz**
- **48 kHz**

---

## Role

Select the **role** of the audio track. This defines its primary purpose in the stream.

- **Main** – Main audio track, typically the primary language or audio stream.

---

# Output Configuration

This section explains how to configure the **MPEG-DASH** and **HLS** manifests for your transcoded streams.

![Input Stream Configuration](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_output.png)


---

## Type of MPD

Choose the **MPD (Media Presentation Description) Type** for your DASH manifest.

**Available types:**
- **Template** – Recommended
- **SegmentTimeline** 

---

## Segment Duration

Define the duration of each media segment in **milliseconds**.  
This value controls how frequently segments are split and made available in the streaming manifest.

---

## Timeshift Buffer

Specify the number of segments that should be stored in the **timeshift buffer**.

- Increasing this value allows for **longer timeshift buffers**, enabling users to rewind and replay content.
- **Note**: Increasing the timeshift buffer size requires more **RAM** as segments are stored in memory.

---

## Availability Start Time Offset

Apply an **offset** to the **Availability Start Time** of the MPD.  

This setting is used to adjust the signaling of segments playback availability, which may be some time after they are encoded.

---

## Media Segment Template

Define the **template** used to build the path to the media segments in the streaming URLs.  
This template will be used to generate the URLs for the video and audio segments.

The following placeholders are available:

- **`$RepresentationID$`** – Replaced with the **ID of the Representation**.
- **`$Number%0Nd$`** – Replaced with the **Segment Number**.  
  The optional `%0Nd` specifies the minimum number of digits, padded with leading zeros.
- **`$Bandwidth%0Nd$`** – Replaced with the **Representation's bandwidth**.  
  The optional `%0Nd` specifies the minimum number of digits, padded with leading zeros.
- **`$Time%0Nd$`** – Replaced with the **segment start time**.  
  The optional `%0Nd` specifies the minimum number of digits, padded with leading zeros.
- **`$ext$`** – Replaced with the **file extension** (e.g., `.mp4`).
- **`$$`** – Replaced with a **literal dollar sign** (`$`).

---

## Init Segment Template

Define the **template** used to build the path for the initialization segments.
The following placeholders are available:

- **`$RepresentationID$`** – Replaced with the **ID of the Representation**.
- **`$Bandwidth%0Nd$`** – Replaced with the **Representation's bandwidth**.  
  The optional `%0Nd` specifies the minimum number of digits, padded with leading zeros.
- **`$ext$`** – Replaced with the **file extension** (e.g., `.mp4`).
- **`$$`** – Replaced with a **literal dollar sign** (`$`). 

---

## UTC Timing URL

Specify the **UTC Timing URL** for DASH.

---

## Enable HLS

Enable or disable the generation of **HLS Master Playlist** and **Media Playlists**.

- **Enable** – Creates the HLS master playlist and individual media playlists.
- **Disable** – Skips generating HLS playlists, useful if you only need DASH.

---

## Path of the Output Stream

Set the **path** in the HTTP URL that will be used to query the output stream.

This path is where the media segments and playlists will be accessible.

---

## Transcoding Server Instance

Select the **instance of the transcoding server** on which this configuration will run.  
This allows you to manage different transcoding tasks across multiple servers.

---