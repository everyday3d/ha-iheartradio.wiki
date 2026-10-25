# ⚡ Automations & Scripts Guide

One of the best things about having iHeartRadio directly integrated into Home Assistant is that you can automate playback effortlessly. In our workshop, we have automations that fire up our favorite stations when we walk in, and turn the music down automatically when a long 3D print finishes.

Here is everything you need to know about triggering stations in your automations and scripts.

---

## 🎯 The `iheartradio.play_station` Action

The integration registers a dedicated Home Assistant action: `iheartradio.play_station`.

You do not need to look up long streaming URLs or complex MIME types. Simply tell Home Assistant which speaker to play on and what station you want!

### Action Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `target.entity_id` | string / list | **Yes** | The `media_player` entity (or list of entities) to play on. |
| `station` | string | **Yes** | Station name (e.g. `Z100`), call letters (`WHTZ-FM`), or numeric ID (`1469`). |
| `stream_mode` | string | No | Optional override: `direct` (default) or `hls`. |

---

## 📋 Copy-Paste Automation Blueprints

### 1. Workshop Motion-Activated Radio

This automation turns on the radio whenever motion is detected in our workshop during working hours, and pauses it if no motion has been detected for 15 minutes.

```yaml
alias: "Workshop Motion Radio"
description: "Start music when we walk into the workshop and pause when inactive."
trigger:
  - platform: state
    entity_id: binary_sensor.workshop_motion
    to: "on"
    id: motion_detected
  - platform: state
    entity_id: binary_sensor.workshop_motion
    to: "off"
    for:
      minutes: 15
    id: motion_cleared
condition:
  - condition: time
    after: "07:30:00"
    before: "21:00:00"
action:
  - choose:
      - conditions:
          - condition: trigger
            id: motion_detected
          - condition: state
            entity_id: media_player.workshop_speaker
            state: "idle"
        sequence:
          - action: media_player.volume_set
            target:
              entity_id: media_player.workshop_speaker
            data:
              volume_level: 0.35
          - action: iheartradio.play_station
            target:
              entity_id: media_player.workshop_speaker
            data:
              station: "Classic Rock"

      - conditions:
          - condition: trigger
            id: motion_cleared
          - condition: state
            entity_id: media_player.workshop_speaker
            state: "playing"
        sequence:
          - action: media_player.media_pause
            target:
              entity_id: media_player.workshop_speaker
mode: single
```

---

### 2. Gentle Morning Wakeup with Volume Ramping

Start your day smoothly with morning news or your favorite upbeat morning show, gently ramping the volume from whisper quiet to normal listening level over 30 seconds.

```yaml
alias: "Morning Radio Wakeup"
description: "Start morning radio and ramp up volume gradually."
trigger:
  - platform: time
    at: "06:45:00"
condition:
  - condition: time
    weekday:
      - mon
      - tue
      - wed
      - thu
      - fri
action:
  - action: media_player.volume_set
    target:
      entity_id: media_player.bedroom_speaker
    data:
      volume_level: 0.05
  - action: iheartradio.play_station
    target:
      entity_id: media_player.bedroom_speaker
    data:
      station: "Z100"
  - repeat:
      count: 6
      sequence:
        - delay:
            seconds: 5
        - action: media_player.volume_set
          target:
            entity_id: media_player.bedroom_speaker
          data:
            volume_level: "{{ 0.05 + (repeat.index * 0.05) }}"
mode: single
```

---

### 3. Workbench NFC Tag Radio Switcher

We keep an inexpensive NFC sticker stuck to the corner of our 3D printer frame and workbench. Tap your phone to the sticker to instantly flip the shop speakers to sports talk or classic rock.

```yaml
alias: "NFC Tag: Switch to Sports Talk"
trigger:
  - platform: tag
    tag_id: 3d-print-workbench-nfc-tag
action:
  - action: iheartradio.play_station
    target:
      entity_id: media_player.workshop_speaker
    data:
      station: "Sports Talk"
mode: single
```

---

### 4. 3D Print Completion Alert with Music Resume

When an automated workshop alert occurs (like a 3D printer completing its print), pause the radio, broadcast an audio chime or voice announcement, and resume playback.

```yaml
alias: "Print Finished Announcement with Radio Resume"
trigger:
  - platform: state
    entity_id: sensor.bambu_p1s_print_status
    to: "finish"
action:
  - variables:
      was_playing: "{{ is_state('media_player.workshop_speaker', 'playing') }}"
  - if:
      - condition: template
        value_template: "{{ was_playing }}"
    then:
      - action: media_player.media_pause
        target:
          entity_id: media_player.workshop_speaker
  - action: tts.speak
    target:
      entity_id: tts.piper
    data:
      media_player_entity_id: media_player.workshop_speaker
      message: "Build plate clear! Print finished successfully."
  - delay:
      seconds: 5
  - if:
      - condition: template
        value_template: "{{ was_playing }}"
    then:
      - action: media_player.media_play
        target:
          entity_id: media_player.workshop_speaker
mode: single
```

---

### 5. Smart Button Station Cycler (Zigbee / Z-Wave)

Use a wireless smart button (like an Aqara or IKEA button) next to your desk to cycle through your favorite stations on each press:

```yaml
alias: "Workshop Button: Cycle Stations"
trigger:
  - platform: state
    entity_id: event.workshop_smart_button_press
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: input_select.radio_station_cycler
            state: "Z100"
        sequence:
          - action: input_select.select_option
            target:
              entity_id: input_select.radio_station_cycler
            data:
              option: "Lite FM"
          - action: iheartradio.play_station
            target:
              entity_id: media_player.workshop_speaker
            data:
              station: "WLTW"
      - conditions:
          - condition: state
            entity_id: input_select.radio_station_cycler
            state: "Lite FM"
        sequence:
          - action: input_select.select_option
            target:
              entity_id: input_select.radio_station_cycler
            data:
              option: "Classic Rock"
          - action: iheartradio.play_station
            target:
              entity_id: media_player.workshop_speaker
            data:
              station: "Classic Rock"
      - conditions:
          - condition: state
            entity_id: input_select.radio_station_cycler
            state: "Classic Rock"
        sequence:
          - action: input_select.select_option
            target:
              entity_id: input_select.radio_station_cycler
            data:
              option: "Z100"
          - action: iheartradio.play_station
            target:
              entity_id: media_player.workshop_speaker
            data:
              station: "Z100"
mode: single
```

---

## 🌙 Dedicated Fade & Sleep Timer Actions

Instead of writing complex automation loops with repeat steps and delays, the integration includes native volume fade and sleep timer actions. When my lively boxer co-pilot and I are ready to wrap up for the night or want the workshop music to gently wind down, these actions make it effortless.

### 1. `iheartradio.fade_out`
Smoothly transitions volume up or down over a specified duration, with an optional automatic pause when target volume reaches 0:

```yaml
alias: "Wrap Up Shop: 45-Second Fade Out"
action: iheartradio.fade_out
target:
  entity_id: media_player.workshop_speaker
data:
  duration: 45
  target_volume: 0.0
  pause_on_finish: true
  curve: "linear" # or "logarithmic"
```

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `target.entity_id` | string / list | **Yes** | Target media player(s). |
| `duration` | integer | `30` | Transition time in seconds (1 to 1800). |
| `target_volume` | float | `0.0` | Target volume level (0.0 to 1.0). |
| `pause_on_finish` | boolean | `true` | Automatically pause playback when reaching 0.0 volume. |
| `curve` | string | `"linear"` | Volume curve: `"linear"` or `"logarithmic"` (perceptual decay). |

---

### 2. `iheartradio.sleep_timer`
Sets a countdown timer that keeps music playing and then automatically ramps down volume before pausing or stopping:

```yaml
alias: "Bedtime Radio Sleep Timer"
action: iheartradio.sleep_timer
target:
  entity_id: media_player.bedroom_speaker
data:
  duration: 30 # minutes
  fade_out: true
  fade_duration: 60 # seconds
  action: "pause" # or "stop"
```

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `target.entity_id` | string / list | **Yes** | Target media player(s). |
| `duration` | integer | **Yes** | Total countdown in minutes (1 to 240). |
| `fade_out` | boolean | `true` | Gradually ramp volume down before completion. |
| `fade_duration` | integer | `60` | Duration of the final volume fade in seconds (5 to 600). |
| `action` | string | `"pause"` | Final action: `"pause"` or `"stop"`. |

---

### 3. `iheartradio.cancel_fade`
Cancels any active volume fade or sleep timer running on the specified speaker without altering current playback state:

```yaml
action: iheartradio.cancel_fade
target:
  entity_id: media_player.workshop_speaker
```

---

### 4. `iheartradio.announce` (Smart Audio Ducking)
Whenever an important workshop alert fires (like a 3D print finishing or garage door motion), having Home Assistant blast speech over loud music or cut off the radio completely is frustrating. 

This action solves that: it captures your current playing station and volume, smoothly ducks the radio down to a background level, speaks your announcement or plays a chime, and then automatically resumes your radio station and fades the volume right back up to normal!

```yaml
alias: "3D Print Finished Announcement"
action: iheartradio.announce
target:
  entity_id: media_player.workshop_speaker
data:
  message: "Build plate clear! 3D print finished successfully."
  duck_volume: 0.15 # lower radio to 15%
  fade_duration: 2 # 2-second smooth transition
```

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `target.entity_id` | string / list | **Yes** | Target media player(s) where radio is streaming. |
| `message` | string | Optional | Text to speak using Home Assistant text-to-speech. |
| `media_content_id` | string | Optional | Audio chime URL or local media path (e.g. `/local/chime.mp3`). |
| `duck_volume` | float | `0.15` | Temporary background volume level (0.0 to 1.0) during speech. |
| `fade_duration` | integer | `2` | Seconds to transition volume down and up (1 to 10). |
| `wait_time` | integer | Auto | Speech duration hold time. If omitted, estimated automatically from message length. |
| `tts_engine` | string | Auto | Specific TTS entity (e.g. `tts.piper`). If omitted, uses default TTS engine. |
| `announce_player` | string | Target | Optional different speaker for the announcement audio. |

---

## 📡 Cross-Platform Multi-Speaker Group Actions

If you have a mix of smart speakers across rooms (like Sonos in the living room, Google Cast in the kitchen, and a workshop speaker), standard speaker grouping usually fails because each brand only talks to itself. 

The integration includes native group broadcast actions that bridge across any brand or player platform in Home Assistant:

### 1. `iheartradio.play_group`
Resolves the live stream once and concurrently connects all target speakers to minimize playback delay, with optional per-speaker volume balancing:

```yaml
alias: "Multi-Room Radio Broadcast"
action: iheartradio.play_group
target:
  entity_id:
    - media_player.workshop_speaker
    - media_player.kitchen_speaker
    - media_player.living_room_sonos
data:
  station: "Z100"
  volume_level: 0.35
  volumes:
    media_player.workshop_speaker: 0.60
    media_player.kitchen_speaker: 0.25
```

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `target.entity_id` | list | **Yes** | Target `media_player` entities across any platform. |
| `station` | string | **Yes** | Station query (name, call letters, or numeric ID). |
| `stream_type` | string | Config | Audio stream format: `direct` (lowest latency) or `hls`. |
| `volume_level` | float | None | Master baseline volume level (0.0 to 1.0) applied across all group speakers. |
| `volumes` | map | None | Per-speaker volume mapping dictionary overriding master volume. |
| `sync_start` | boolean | `true` | Concurrently dispatches stream connection requests to eliminate sequential delay. |

---

### 2. `iheartradio.stop_group`
Stops or pauses active broadcast speakers in one click. If target entities are omitted, it automatically stops all speakers currently playing in any active group:

```yaml
alias: "Stop Whole-House Radio"
action: iheartradio.stop_group
data:
  action: stop # or "pause"
```

---

## 🎵 Native `media_player.play_media` URI Support

If you use third-party automations or integrations that call `media_player.play_media`, you can pass the native Home Assistant media URI directly:

```yaml
action: media_player.play_media
target:
  entity_id: media_player.workshop_speaker
data:
  media_content_id: "media-source://iheartradio/station/1469"
  media_content_type: "audio/mp4"
```
