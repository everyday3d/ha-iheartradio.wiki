# 🛠️ Troubleshooting & Frequently Asked Questions

Even in a well-oiled workshop, things occasionally need a quick tune-up. If you run into a hiccup or have questions about how something works, my energetic four-legged boxer co-pilot and I have put together the most common questions and solutions below.

---

## ❓ Frequently Asked Questions (FAQ)

### Do I need an iHeartRadio account or paid subscription?
**No.** You do not need an account, login credentials, or any subscription. The integration connects directly to the public live radio directory endpoints.

### Does this integration cost anything?
**100% Free and Open Source.** It is licensed under the MIT License and maintained for the maker and Home Assistant communities.

### Can I stream stations outside the United States?
The integration indexes all **274 official US radio markets** across all 50 states, DC, and Puerto Rico. Anyone in the world can install the integration and browse the full catalog. However, individual broadcast networks may enforce geographical licensing restrictions on specific stream URLs. If a specific station does not play in your region, try another station or digital nationwide stream.

### Can I play radio across multi-room speaker groups?
**Yes!** Both native platform groups (such as Sonos groups and Google Cast groups created in the Google Home app) and Home Assistant universal media player groups work seamlessly. Just target the group's `media_player` entity in your dashboard card or automation.

---

## 🔍 Common Troubleshooting Steps

### 1. No audio plays when I click a station
If the speaker shows as "Playing" or "Buffering" but you hear silence:
- **Check Speaker Volume**: Verify that the physical speaker volume is not muted or set to 0%.
- **Stream Mode Toggle**: Open **Settings** ➔ **Devices & Services** ➔ **iHeartRadio** ➔ **Configure**, and toggle between **Direct Stream** and **HLS**. Certain older smart speakers prefer Direct Stream (raw AAC/MP3), while some newer devices prefer HLS.
- **Outbound Speaker Firewall**: Remember that smart speakers (like Sonos, Google Nest, or smart TVs) fetch the stream chunks directly from the streaming CDN. If your speakers are locked into a strict IoT VLAN with no outbound internet access on Port 443, they will not be able to pull down the stream chunks.

### 2. The custom card (`custom:iheartradio-card`) does not appear in the dashboard editor
The frontend card is served directly by the integration. If Home Assistant claims the card type does not exist:
- **Hard Refresh Your Browser**: Browsers aggressively cache frontend JavaScript files. Perform a hard reload:
  - Windows/Linux: `Ctrl` + `F5`
  - macOS: `Cmd` + `Shift` + `R`
  - Mobile App: Go to **App Settings** ➔ **Debugging** ➔ **Reset Frontend Cache**.
- **Restart Home Assistant**: Ensure Home Assistant was fully restarted after installing the integration so that the static card path is registered.

### 3. Searching for a station doesn't show any results
- **Try Call Letters**: If searching for a common name like *The River* or *Kiss* returns too many or ambiguous results, try typing the official FCC call letters (e.g. `WROR` or `KIIS-FM`).
- **Check State Directory**: Switch to your state in the market dropdown or Media Browser to see all local stations in your area.

### 4. Live stream drops after several hours
Live internet radio streams can occasionally disconnect during periodic Wi-Fi renegotiation or stream server rotations.
- If you run all-day shop audio, you can set up a simple Home Assistant watchdog automation that checks if your speaker stops playing unexpectedly during work hours and restarts it.

---

## 💬 Still Need Help?

If you have encountered an edge case, found a bug, or want to suggest a new feature:
- Check existing issues or open a new one on our [GitHub Issues Tracker](https://github.com/everyday3d/ha-iheartradio/issues).
- Be sure to include your Home Assistant version, the brand/model of speaker you are streaming to, and any error logs from **Settings** ➔ **System** ➔ **Logs**.

Happy listening from both of us in the workshop!
