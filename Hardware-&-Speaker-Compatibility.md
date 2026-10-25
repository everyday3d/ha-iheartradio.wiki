# 🔊 Hardware & Speaker Compatibility Guide

One of our main goals when building this integration was universal speaker compatibility. In our workshop and home, we have an eclectic mix of audio hardware: Sonos in the living room, Google Nest Minis scattered throughout, custom ESP32 audio players over the 3D printers, and wall-mounted tablets running Home Assistant. My lively boxer co-pilot expects the tunes to follow us no matter which room we dash into!

Here is how different speaker platforms perform with the integration, along with recommended settings for each.

---

## 🎧 Supported Speaker Ecosystems

### 1. Sonos Speakers
- **Compatibility**: ⭐⭐⭐⭐⭐ (Flawless)
- **Supported Models**: Sonos One, Roam, Move, Era 100/300, Beam, Arc, Five, Port, Amp, and legacy Play series.
- **Recommended Mode**: **Direct Stream (AAC/MP3)**.
- **Performance**: Streams start in under a second. Grouping multiple Sonos speakers in Home Assistant works perfectly without audio drift or sync lag.

### 2. Google Cast & Google Nest
- **Compatibility**: ⭐⭐⭐⭐⭐ (Excellent)
- **Supported Models**: Google Home, Nest Mini, Nest Audio, Nest Hub (1st & 2nd Gen), Nest Hub Max, and Chromecast Audio.
- **Recommended Mode**: **Direct Stream**.
- **Performance**: High reliability. Native Google Cast speaker groups created in the Google Home app are fully supported—simply cast to the group entity (e.g. `media_player.whole_house_cast_group`).

### 3. ESPHome & DIY Audio Hardware (ESP32 / CYD / Squeezelite)
- **Compatibility**: ⭐⭐⭐⭐⭐ (Exceptional)
- **Supported Hardware**: ESP32 with I2S DACs (MAX98357A, PCM5102A), ESP32-S3 boards, Cheap Yellow Display (CYD) audio variants, ESPHome `media_player`, and Squeezelite-ESP32.
- **Recommended Mode**: **Direct Stream (MP3/AAC)**.
- **Performance**: Because Direct Stream delivers raw, clean AAC/MP3 streams without complex container overhead, low-power microcontrollers can decode and play the streams smoothly with minimal RAM usage.

### 4. Apple AirPlay & HomeKit Speakers
- **Compatibility**: ⭐⭐⭐⭐ (Very Good)
- **Supported Models**: Apple HomePod, HomePod mini, Apple TV, and AirPlay-enabled receivers.
- **Recommended Mode**: **Direct Stream**.
- **Performance**: Works seamlessly when initiated from Home Assistant's Media Browser or automations.

### 5. DLNA, UPnP, WiiM & Volumio
- **Compatibility**: ⭐⭐⭐⭐⭐ (Excellent)
- **Supported Hardware**: WiiM Pro / Mini, Volumio streamers, Yamaha MusicCast, Denon HEOS, and generic DLNA renderers.
- **Recommended Mode**: **Direct Stream**.
- **Performance**: Instantaneous playback with full standard transport controls.

### 6. Web Browsers & Mobile Companion Apps
- **Compatibility**: ⭐⭐⭐⭐⭐ (Flawless)
- **Supported Platforms**: Chrome, Firefox, Safari, Edge, Android Home Assistant App, iOS Home Assistant App, Fully Kiosk Browser.
- **Performance**: Plays directly inside the browser window using standard HTML5 audio elements.

---

## ⚡ Direct Stream vs. HLS: Which Should You Use?

The integration offers two stream formats in the configuration options:

### 1. Direct Stream (Default & Recommended)
- **Format**: Clean HTTP AAC or MP3 stream.
- **Latency**: Near-instant (typically 0.5 to 1.5 seconds to start playing).
- **Compatibility**: Supported by practically every network speaker made in the last 15 years, including low-power DIY microcontrollers (ESPHome).
- **Best For**: 98% of users, smart speakers, whole-house audio, and automations.

### 2. HLS (HTTP Live Streaming)
- **Format**: Segmented playlist (`.m3u8` with chunked transport stream files).
- **Latency**: 3 to 6 seconds buffer startup.
- **Compatibility**: Supported by modern smart speakers (Sonos, Cast, Apple, modern browsers). Microcontrollers with limited buffer memory (like standard ESP32s) may struggle with HLS manifests.
- **Best For**: Mobile networks or home internet connections with heavy bandwidth fluctuations where adaptive bitrate switching is advantageous.

---

## 🌐 Network Architecture & Audio Routing

A common question we get: *Does all the audio stream through my Home Assistant server?*

- **Catalog & Metadata**: Home Assistant queries the public iHeartRadio directory to fetch station lists, metadata, and resolve stream URLs.
- **Direct Audio Stream**: When Home Assistant instructs a smart speaker (like a Sonos or Google Cast) to play a station, it hands the high-speed stream URL directly to the speaker. The speaker connects directly to the streaming content delivery network (CDN) over outbound HTTPS (Port 443).
- **Result**: Zero bottleneck on your Home Assistant CPU or local Wi-Fi bandwidth!
