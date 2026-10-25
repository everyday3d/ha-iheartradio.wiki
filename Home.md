# 📻 Welcome to the iHeartRadio for Home Assistant Wiki!

Welcome to the official documentation wiki! 

Out in our 3D printing workshop, there are really only two constants: the steady hum of print heads laying down layers of filament, and my high-energy four-legged boxer co-pilot bounding around the room, doing his rounds inspecting the printer belts, wagging his whole backside, and nudging my elbow for attention between bed calibrations. Having great, upbeat music blasting across the shop speakers keeps the workshop energy high and both of us motivated to build cool things.

We built this integration because we got completely tired of jumping through hoops just to listen to our favorite hometown live radio stations. We did not want accounts, tracking tokens, monthly subscription fees, or flaky casting apps that drop every twenty minutes. We just wanted our local rock, country, pop, and sports talk stations playing reliably on any speaker in the shop and house with a single click or automation.

My lively shop supervisor gave it two enthusiastic paws up (and some energetic victory hops), and we packaged the whole thing up for the Home Assistant community to enjoy!

---

## 🌟 What This Integration Gives You

- **📻 Native Media Browser Integration**: Shows up right in Home Assistant's built-in Media Browser. Browse by your hometown market, dive into 52 US states & territories, or explore popular genres.
- **🎛️ Dedicated Lovelace Player Card (`custom:iheartradio-card`)**: A custom frontend card with live station search, interactive market selector, category pills, speaker picker, and real-time Now Playing controls.
- **🗺️ Complete Nationwide Directory**: Covers all **274 official US radio markets** across all 50 states, DC, Puerto Rico, and nationwide digital streams.
- **⚡ Two High-Performance Stream Modes**:
  - **Direct Stream (Default)**: Instant-play AAC/MP3 stream ideal for Sonos, Google Cast, and ESP32 audio players.
  - **HLS Stream**: Adaptive bitrate stream for variable network conditions.
- **🎯 1-Click Automation Service (`iheartradio.play_station`)**: Trigger any station in your automations by simply typing the name (e.g. `Z100`), call letters (e.g. `WHTZ-FM`), or station ID.
- **🛡️ 100% Free & No Account Needed**: Connects directly to public catalog endpoints without logins or telemetry.

---

## 📚 Wiki Documentation Navigation

Explore our guides below to get the most out of your setup:

| Guide | Description |
| :--- | :--- |
| [[Installation & Setup\|Getting-Started]] | Step-by-step walkthrough for installing via HACS or manual copy, plus initial configuration. |
| [[Lovelace Card Guide\|Lovelace-Card-Guide]] | Everything about the `custom:iheartradio-card`—YAML options, speaker selectors, and touch controls. |
| [[Media Browser Guide\|Media-Browser-Guide]] | How to browse stations by state, metro market, or genre directly in Home Assistant's Media Browser. |
| [[Automations & Scripts\|Automations-&-Scripts]] | Copy-paste YAML blueprints for morning routines, workshop motion triggers, and smart buttons. |
| [[US Markets Directory\|US-Markets-Directory]] | Detailed reference for all 274 US markets and how to find any station's unique numeric ID. |
| [[Hardware Compatibility\|Hardware-&-Speaker-Compatibility]] | Best practices for Sonos, Google Cast/Nest, ESPHome / CYD players, and DLNA speakers. |
| [[Troubleshooting & FAQ\|Troubleshooting-&-FAQ]] | Answers to common setup questions, stream debugging, and playback tips. |

---

## 🐾 From Our Workshop to Yours

Whether you are building 3D printers, automating your home, or bouncing around the garage with your own high-energy four-legged best friend, we hope this integration makes your Home Assistant setup that much more enjoyable.

If you find a bug, want a new feature, or have a question, feel free to open a ticket or discussion over on [GitHub Issues](https://github.com/everyday3d/ha-iheartradio/issues). Happy listening and happy making!
