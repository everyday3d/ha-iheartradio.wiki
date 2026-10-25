# 📻 Home Assistant Media Browser Guide

If you love using Home Assistant's native **Media** section, this integration integrates right into the sidebar. Whether my energetic boxer co-pilot is pacing around ready for a game of fetch or we are pulling up tunes from a phone across the room, we can browse thousands of live radio stations and cast them to any speaker in the house with two quick taps.

---

## 🧭 Navigating the Media Directory

Open **Media** in your Home Assistant left sidebar and click on **iHeartRadio**. You will be greeted by an organized directory:

```text
📻 iHeartRadio
├── 🇺🇸 Browse Markets by State (52 States & Regions)
│   ├── California (17 Markets)
│   │   ├── Los Angeles, CA
│   │   ├── San Francisco, CA
│   │   ├── San Diego, CA
│   │   └── ...
│   ├── Texas (25 Markets)
│   │   ├── Dallas, TX
│   │   ├── Houston, TX
│   │   ├── Austin, TX
│   │   └── ...
│   └── ...
├── 🗺️ Major Metro Markets (Top 39 US Cities)
│   ├── New York, NY
│   ├── Los Angeles, CA
│   ├── Chicago, IL
│   └── ...
├── 📻 Primary Market Stations (Your Configured Hometown)
├── 🎸 Browse by Genre & Format
│   ├── Classic Rock
│   ├── Top 40 & Pop
│   ├── Country
│   ├── Hip Hop & R&B
│   ├── News & Talk
│   ├── Sports Radio
│   ├── 80s & 90s Hits
│   └── Alternative
└── 🌟 Saved Favorites
```

---

## 🇺🇸 Nationwide State & City Hierarchy

We expanded the catalog to include all **274 official US radio markets** across all 50 states, the District of Columbia, Puerto Rico, and Nationwide Digital.

1. Click on **🇺🇸 Browse Markets by State**.
2. Pick your state (each state clearly shows how many official radio markets are available).
3. Select your city (for example, *Worcester, MA*, *Cleveland, OH*, or *Tampa, FL*).
4. Home Assistant will immediately load every live station broadcasting in that market, complete with official station artwork, call letters, and frequencies.
5. Tap any station to open the speaker target selector and start streaming!

---

## 🎸 Genre & Music Format Browsing

Want a specific vibe for your workshop without caring what city it broadcasts from? Click on **🎸 Browse by Genre & Format** to jump straight into curated categories:

- **Classic Rock**: Legendary guitar anthems and arena rock.
- **Top 40 & Pop**: The latest chart-toppers and high-energy hits.
- **Country**: Modern country, classics, and Nashville broadcasts.
- **News & Talk**: Breaking news, world events, and in-depth discussions.
- **Sports Radio**: Live game coverage, commentary, and sports talk.
- **Hip Hop & R&B**: Urban hits, old school, and contemporary beats.
- **80s & 90s Hits**: Pure nostalgia for working in the garage.
- **Alternative & Indie**: College radio staples and modern alternative tracks.

---

## 📱 Casting to Speakers

When you click on any station in the Media Browser:
1. Home Assistant opens a media playback dialog.
2. Select your target `media_player` from the dropdown (such as your workshop soundbar, living room Sonos, Google Home, or whole-house audio group).
3. Playback begins immediately!

You can also browse iHeartRadio directly through third-party dashboard cards like **Mini Media Player** using the built-in media browser shortcut button.
