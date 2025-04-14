This section explains how to configure the **MPEG-DASH** and **HLS** manifests for your transcoded streams.

![Input Stream Configuration](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_output.png)


---

# Type of MPD

Choose the **MPD (Media Presentation Description) Type** for your DASH manifest.

**Available types:**
- **Template** – Recommended
- **SegmentTimeline** 

---

# Segment Duration

Define the duration of each media segment in **milliseconds**.  
This value controls how frequently segments are split and made available in the streaming manifest.

---

# Timeshift Buffer

Specify the number of segments that should be stored in the **timeshift buffer**.

- Increasing this value allows for **longer timeshift buffers**, enabling users to rewind and replay content.
- **Note**: Increasing the timeshift buffer size requires more **RAM** as segments are stored in memory.

---

# Availability Start Time Offset

Apply an **offset** to the **Availability Start Time** of the MPD.  

This setting is used to adjust the signaling of segments playback availability, which may be some time after they are encoded.

---

# Media Segment Template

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

# Init Segment Template

Define the **template** used to build the path for the initialization segments.
The following placeholders are available:

- **`$RepresentationID$`** – Replaced with the **ID of the Representation**.
- **`$Bandwidth%0Nd$`** – Replaced with the **Representation's bandwidth**.  
  The optional `%0Nd` specifies the minimum number of digits, padded with leading zeros.
- **`$ext$`** – Replaced with the **file extension** (e.g., `.mp4`).
- **`$$`** – Replaced with a **literal dollar sign** (`$`). 

---

# UTC Timing URL

Specify the **UTC Timing URL** for DASH.

---

# Enable HLS

Enable or disable the generation of **HLS Master Playlist** and **Media Playlists**.

- **Enable** – Creates the HLS master playlist and individual media playlists.
- **Disable** – Skips generating HLS playlists, useful if you only need DASH.

---

# Path of the Output Stream

Set the **path** in the HTTP URL that will be used to query the output stream.

This path is where the media segments and playlists will be accessible.

---

# Transcoding Server Instance

Select the **instance of the transcoding server** on which this configuration will run.  
This allows you to manage different transcoding tasks across multiple servers.

---