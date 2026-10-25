# 🎛️ Lovelace Radio Card Guide (`iheartradio-card`)

When my lively boxer co-pilot and I are in the middle of a workshop build session—with him bouncing around with full boxer enthusiasm and me tuning a 3D printer bed—we don't want to dig through menus on a phone just to switch stations. We wanted a dedicated, responsive radio console front and center on our wall-mounted workshop dashboard.

The integration comes with its own custom Lovelace card: `custom:iheartradio-card`. It registers automatically with Home Assistant the moment you install the integration—no manual downloading or copying files to `/config/www` required!

---

## 📸 Key Features at a Glance

- **🔊 Speaker Picker Dropdown**: Seamlessly switch playback between any smart speaker in your workshop or home on the fly.
- **🔍 Instant Live Search**: Fast, debounced search that finds stations by name (e.g., *Z100*, *KROQ*), call letters (*WHTZ-FM*, *KIIS-FM*), or keywords.
- **🗺️ 274-Market Selector**: A state-grouped `<select>` dropdown that lets you jump to any of the 274 official US radio markets across all 50 states with a single click.
- **🏷️ Top Metro & Genre Quick Pills**: Smooth horizontal scrolling pill strip with popular cities and music formats.
- **📻 Live Station Grid**: Clean cards showing crisp station logos, call letters, frequencies, and play triggers.
- **⏯️ Sticky Now Playing Bar**: Real-time status, volume controls, and instant play/pause/stop buttons.
- **🖐️ Zero Jump-Back Scroll Lock**: Gestural interaction freeze prevents Lovelace re-renders from interrupting your scrolling or touch gestures.

---

## 🛠️ Adding the Card to Your Dashboard

### Method 1: Using the Visual Dashboard Editor

1. Open your Home Assistant dashboard and click the **Pencil icon** (Edit Dashboard) in the top right.
2. Click **+ Add Card** at the bottom.
3. In the search box, type `iHeartRadio`.
4. Select **iHeartRadio Player Card**.
5. Configure your card title and default speaker in the visual editor form.
6. Click **Save**.

---

### Method 2: Using YAML Mode

Add the card directly to your dashboard YAML:

```yaml
type: custom:iheartradio-card
title: "Workshop Radio"
default_player: media_player.workshop_speaker
```

---

## ⚙️ Configuration Reference

Here are all the configuration options available for `custom:iheartradio-card`:

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | **Required** | Must be `custom:iheartradio-card`. |
| `title` | string | `"iHeartRadio"` | The title displayed at the top of the card. |
| `default_player` | string | `""` | Entity ID of the media player to select by default (e.g., `media_player.shop_speaker`). |
| `default_market` | string | `"digital"` | Starting market filter. Can be `"digital"` or any numeric market ID (e.g. `"21"` for LA, `"159"` for NYC). |
| `filter_players` | list | `[]` | Optional list of `media_player` entity IDs to exclude from the speaker dropdown. |
| `hide_header` | boolean | `false` | Set to `true` to hide the title header for a ultra-compact look. |

### Advanced Example

```yaml
type: custom:iheartradio-card
title: "3D Print Lab Radio"
default_player: media_player.sonos_workshop
default_market: "220" # Houston, TX
filter_players:
  - media_player.living_room_tv
  - media_player.bedroom_roku
```

---

## 💡 Pro-Tips for Workshop Dashboards

1. **Dedicated Tablet / Kiosk Display**: The card automatically adapts from wide desktop monitors down to portrait wall-mounted tablets (like Amazon Fire tablets or Raspberry Pi touchscreens running Fully Kiosk Browser).
2. **Horizontal Wheel Scrolling on Desktop**: When viewing on a PC or laptop, use your mouse wheel over the market and genre pill strips to scroll left and right smoothly without having to hold the Shift key.
3. **No Interrupted Scrolling**: While you are touching or scrolling through stations, the card freezes background updates for 1.5 seconds so incoming state changes won't reset your scroll position.
