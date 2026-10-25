# 🗺️ US Radio Markets Directory

Whether we are listening to local sports talk in our own backyard or tuning into a rock station clear across the country while running a 36-hour 3D print, having instant access to every major US radio market is essential. My lively boxer co-pilot does his signature high-stepping trot whenever we dial in a high-energy station from another city.

The integration includes all **274 official US radio markets** across all 50 states, the District of Columbia, Puerto Rico, and Nationwide Digital.

---

## 🏙️ Top 39 Metro Markets Reference

These are the 39 highest-population radio markets in the United States, pre-indexed with their official IDs for quick configuration and automations:

| Metro Area | State | Market ID | Approximate Live Stations |
| :--- | :--- | :--- | :--- |
| **Digital / Nationwide** | NAT | `575` | 270+ |
| **Los Angeles** | CA | `21` | 58 |
| **Dallas-Ft. Worth** | TX | `218` | 46 |
| **Chicago** | IL | `84` | 43 |
| **Houston** | TX | `220` | 40 |
| **Atlanta** | GA | `61` | 39 |
| **New York** | NY | `159` | 39 |
| **Boston** | MA | `122` | 33 |
| **Phoenix** | AZ | `14` | 33 |
| **Miami-Ft. Lauderdale** | FL | `50` | 33 |
| **Denver** | CO | `37` | 32 |
| **Minneapolis-St. Paul** | MN | `132` | 32 |
| **San Diego** | CA | `27` | 32 |
| **Tampa-St. Petersburg** | FL | `53` | 32 |
| **Detroit** | MI | `128` | 30 |
| **Philadelphia** | PA | `196` | 30 |
| **San Antonio** | TX | `225` | 29 |
| **Orlando** | FL | `51` | 27 |
| **Seattle-Tacoma** | WA | `247` | 27 |
| **St. Louis** | MO | `136` | 27 |
| **Cleveland** | OH | `179` | 26 |
| **Cincinnati** | OH | `178` | 25 |
| **Columbus** | OH | `180` | 24 |
| **Pittsburgh** | PA | `197` | 24 |
| **Portland** | OR | `192` | 24 |
| **Austin** | TX | `216` | 23 |
| **Las Vegas** | NV | `143` | 23 |
| **Nashville** | TN | `209` | 23 |
| **Indianapolis** | IN | `92` | 22 |
| **Charlotte** | NC | `167` | 21 |
| **Milwaukee** | WI | `252` | 21 |
| **Raleigh-Durham** | NC | `171` | 21 |
| **San Francisco** | CA | `28` | 21 |
| **Baltimore** | MD | `119` | 20 |
| **Sacramento** | CA | `26` | 19 |
| **Salt Lake City** | UT | `230` | 18 |
| **San Jose** | CA | `29` | 17 |
| **Washington** | DC | `44` | 17 |
| **Worcester** | MA | `125` | 14 |

---

## 🇺🇸 Market Distribution by State

Every state in the nation is fully represented in the integration's Media Browser and Lovelace dropdown:

| State / Territory | Official Markets | Top Metros Included |
| :--- | :--- | :--- |
| **Texas (TX)** | 25 Markets | Dallas, Houston, San Antonio, Austin, El Paso, McAllen, Corpus Christi |
| **California (CA)** | 17 Markets | Los Angeles, San Francisco, San Diego, San Jose, Sacramento, Fresno |
| **Florida (FL)** | 15 Markets | Miami, Tampa, Orlando, Jacksonville, West Palm Beach, Fort Myers |
| **Ohio (OH)** | 14 Markets | Cleveland, Cincinnati, Columbus, Dayton, Toledo, Akron, Canton |
| **New York (NY)** | 13 Markets | New York City, Buffalo, Rochester, Albany, Syracuse, Binghamton |
| **Pennsylvania (PA)** | 12 Markets | Philadelphia, Pittsburgh, Allentown, Harrisburg, Scranton, Erie |
| **North Carolina (NC)** | 9 Markets | Charlotte, Raleigh-Durham, Greensboro, Winston-Salem, Asheville |
| **Michigan (MI)** | 8 Markets | Detroit, Grand Rapids, Lansing, Kalamazoo, Flint, Saginaw |
| **Georgia (GA)** | 7 Markets | Atlanta, Augusta, Savannah, Columbus, Macon |
| **Indiana (IN)** | 7 Markets | Indianapolis, Fort Wayne, South Bend, Evansville |
| **Illinois (IL)** | 6 Markets | Chicago, Rockford, Peoria, Springfield, Champaign |
| **Tennessee (TN)** | 6 Markets | Nashville, Memphis, Knoxville, Chattanooga, Tri-Cities |
| **Massachusetts (MA)** | 5 Markets | Boston, Worcester, Springfield, New Bedford, Cape Cod |
| **Washington (WA)** | 5 Markets | Seattle-Tacoma, Spokane, Tri-Cities, Yakima |
| **Missouri (MO)** | 4 Markets | St. Louis, Kansas City, Springfield, Columbia |
| **Arizona (AZ)** | 3 Markets | Phoenix, Tucson, Flagstaff |
| **Colorado (CO)** | 3 Markets | Denver, Colorado Springs, Fort Collins |
| **All Other States & Territories** | 1–3 Markets each | Full coverage across 50 states + DC + Puerto Rico |

---

## 🔍 How to Find Any Station's Numeric ID

While you can trigger stations by plain name (e.g., `Z100` or `Lite FM`), having a station's exact numeric ID is helpful for pin-point automations and custom favorites.

1. Open your web browser and head to [iHeart.com](https://www.iheart.com/live/).
2. Search for your station (for example, *Z100 New York*).
3. Look at the URL in your browser's address bar:
   ```text
   https://www.iheart.com/live/z100-1469/
   ```
4. The number at the very end of the URL slug (`1469`) is the **Station ID**!
5. You can use this ID directly in:
   - Your integration configuration under **Custom Favorite Station IDs**.
   - Your automations:
     ```yaml
     action: iheartradio.play_station
     target:
       entity_id: media_player.workshop_speaker
     data:
       station: "1469"
     ```
