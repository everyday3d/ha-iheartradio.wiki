# 🚀 Installation & Setup Guide

Getting iHeartRadio running in Home Assistant takes just a couple of minutes. My lively four-legged boxer co-pilot timed the installation while trotting around the workshop inspecting filament spools, and we had live rock blasting through the overhead shop speakers before he even finished his afternoon perimeter check.

Here is the complete step-by-step walkthrough.

---

## 📋 Prerequisites

- **Home Assistant**: Version `2024.1.0` or newer.
- **Media Player**: At least one working `media_player` entity (Sonos, Google Nest / Cast, ESPHome player, DLNA, Apple AirPlay, or web browser).
- **Internet Access**: Home Assistant needs outbound HTTPS access to fetch radio directory data and stream audio.

---

## 📦 Installation Methods

### Method 1: HACS (Official Integration — Recommended)

HACS makes updating and managing custom integrations effortless.

1. Open **HACS** from your Home Assistant sidebar.
2. In the search bar at the top, type `iHeartRadio` and select it from the list.
3. Click on the **iHeartRadio** card and click **Download** in the bottom right corner.
4. Restart Home Assistant:
   - Go to **Developer Tools** ➔ **YAML** ➔ click **Restart**.

> [!TIP]
> **Custom Repository Fallback**: If your Home Assistant instance's local HACS index has not refreshed yet to include the new default catalog listing, you can add it manually via custom repositories:
> 1. Click the three dots in the top right corner ➔ **Custom repositories**.
> 2. Enter Repository URL: `https://github.com/everyday3d/ha-iheartradio`.
> 3. Select Category: **Integration**.
> 4. Click **Add**, select **iHeartRadio**, and click **Download**.

---

### Method 2: Manual File Copy

If you prefer doing things by hand:

1. Head over to our [Releases page](https://github.com/everyday3d/ha-iheartradio/releases) and grab the latest `ha-iheartradio.zip` release bundle (or clone the repository).
2. Unpack the zip file.
3. Locate the `custom_components/iheartradio` folder.
4. Copy the entire `iheartradio` folder into your Home Assistant installation under:
   ```text
   /config/custom_components/iheartradio/
   ```
5. Ensure the file structure looks like this:
   ```text
   config/
   └── custom_components/
       └── iheartradio/
           ├── __init__.py
           ├── manifest.json
           ├── config_flow.py
           ├── media_source.py
           ├── api.py
           ├── const.py
           ├── websocket.py
           ├── iheartradio-card.js
           └── brand/
               ├── icon.png
               └── logo.png
   ```
6. Restart Home Assistant completely.

---

## ⚙️ Initial Configuration

Once Home Assistant has restarted:

1. Navigate to **Settings** ➔ **Devices & Services**.
2. Click the **+ Add Integration** button in the bottom right corner.
3. Search for **iHeartRadio** and click on it.
4. The setup dialog will prompt you for two quick preferences:
   - **Primary Market / City**: Choose your hometown or favorite radio metro area from the dropdown (e.g., *Boston, MA*, *New York, NY*, *Los Angeles, CA*, *Dallas, TX*, or *Digital / Nationwide*). This sets which local stations appear by default in your top-level media directory.
   - **Preferred Stream Mode**:
     - **Direct Stream (Default & Recommended)**: High-compatibility, low-latency AAC/MP3 stream. Starts almost instantly on smart speakers.
     - **HLS Stream**: Adaptive bitrate stream for variable network connections.
5. Click **Submit**. That is it! The integration is ready to roll.

---

## 🎛️ Adjusting Options & Adding Favorites

Want to change your hometown city or add favorite stations that always stay pinned to the top of your list? You can adjust this anytime without removing or reinstalling the integration:

1. Go to **Settings** ➔ **Devices & Services**.
2. Locate the **iHeartRadio** integration card and click **Configure**.
3. In the Options window:
   - **Market / City**: Change your primary radio market anytime.
   - **Stream Mode**: Toggle between Direct Stream and HLS.
   - **Custom Favorite Station IDs**: Enter a comma-separated list of station IDs (e.g. `1469, 1473, 2185`) that you want pinned in your favorites folder.
4. Click **Submit** to apply changes immediately.

---

## 🐾 What's Next?

Now that the integration is installed and configured, choose how you want to listen:
- Set up the [[Lovelace Player Card\|Lovelace-Card-Guide]] for a sleek dashboard experience.
- Check out the [[Media Browser Guide\|Media-Browser-Guide]] to browse all 274 US markets.
- Build awesome hands-free triggers with our [[Automations & Scripts\|Automations-&-Scripts]] guide!
