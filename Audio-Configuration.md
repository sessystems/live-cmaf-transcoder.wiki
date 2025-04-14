This section describes how to configure the encoding of an audio representation.

![Audio Representation](https://raw.githubusercontent.com/sessystems/live-cmaf-transcoder/main/docs/images/config_audio_representation.png)

---

# Encoder

Select the codec to be used for encoding the audio track.

**Supported encoders:**
- **AAC using Fraunhofer FDK** – High-quality AAC encoding with Fraunhofer's FDK AAC codec.
- **AAC using FFMPEG implementation** – AAC encoder based on the FFMPEG library.

---

# Profile

Choose the **audio profile** for your track.

**Available profiles:**
- **LC (Low Complexity)** – Standard AAC profile, suitable for most use cases.
- **HE-AAC (High-Efficiency AAC)** – A more efficient AAC profile designed for low-bitrate audio streaming.
- **HE-AAC v2** – Enhanced version of HE-AAC, providing better quality at even lower bitrates.

---

# Bitrate

Specify the **bitrate** for the audio track. 

Choose a higher bitrate for better quality, and a lower bitrate for reduced bandwidth usage.

---

# Sample Rate

Specify the **sample rate** for the audio track. Common values are:
- **44.1 kHz**
- **48 kHz**

---

# Role

Select the **role** of the audio track. This defines its primary purpose in the stream.

- **Main** – Main audio track, typically the primary language or audio stream.

---