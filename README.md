# Asia Travel eSIM Routing, Local Carriers & Exit-IP Compatibility Matrix (2026–2027)

An open, machine-readable reference documenting **local radio carriers, 5G availability, and international IP breakout (exit node) regions** across 16 Asia-Pacific and global travel eSIM corridors.

> **Why this repo exists:** Most travel eSIM listings only tell you *"Japan 10GB — 5G"*. They rarely disclose **where your mobile data actually exits to the public internet (your exit IP)**. Under GSM home-routed roaming (S8HR), a cheap "Japan" or "Thailand" eSIM can silently route traffic through a Hong Kong gateway — causing **ChatGPT, OpenAI APIs, Claude, TikTok, and geo-sensitive banking apps** to fail even while you are physically standing in Tokyo or Bangkok.

---

## 1. How Travel eSIM Routing Works (in 60 Seconds)

When you land in Tokyo or Bangkok with a travel eSIM, two completely separate networks determine your experience:

1. **Radio Access Network (Local Carrier):** The physical 5G/4G cell tower your phone connects to (e.g., NTT docomo in Japan, AIS in Thailand, StarHub in Singapore, Telkomsel in Bali). This controls signal bars and tower congestion.
2. **Packet Gateway / Breakout Node (Exit IP):** Where the roaming provider hands your encrypted tunnel off to the public internet:
   - **Local Breakout (LBO):** Traffic exits in the country you are visiting (lowest latency, local IP).
   - **Home-Routed Roaming (S8HR):** Traffic tunnels back to the issuing MVNO/carrier's core network (commonly Singapore, the UK, Europe, or Hong Kong).

### Why Exit IP Matters for Developers & Travelers

| Exit IP Region | Latency in East/SE Asia | ChatGPT / Claude / OpenAI API | TikTok | Google / WhatsApp / IG | Notes |
|---|---|---|---|---|---|
| **Japan (`JP`) / Local** | Lowest (~15–35 ms) | Works | Works | Works | Best for Japan-only trips |
| **Singapore (`SG`)** | Low (~35–85 ms) | Works | Works | Works | Strong all-around regional hub for Asia & Mainland China travel |
| **United Kingdom (`GB`)** | Moderate (~160–220 ms) | Works | Works | Works | Common reliable roaming exit for China, Indonesia & global passes |
| **Hong Kong (`HK`)** | Low (~30–60 ms) | **Blocked / Restricted** | **Blocked / Restricted** | Works | Frequently bundled in low-cost wholesale Asia eSIMs without disclosure |

---

## 2. Verified Corridor Matrix (441 Indexed Plans)

All rows below are exported directly from [`asia-esim-routing-matrix.json`](asia-esim-routing-matrix.json) and [`asia-esim-routing-matrix.csv`](asia-esim-routing-matrix.csv) (last synced **2026-12-15**). Every corridor listed excludes Mainland China, Hong Kong, and Macau exit gateways.

| Destination | Local Carriers (5G/4G) | Exit IP Region(s) | Non-HK/MO/CN Exit | Hotspot | From (USD) | Reference 10GB (USD) |
|---|---|---|:---:|:---:|---:|---:|
| **Japan** | NTT docomo, KDDI au, SoftBank, IIJ | Japan, Singapore | Yes | Yes | $2.99 | $11.99 |
| **China (Mainland)** | China Mobile, China Telecom, China Unicom | Singapore, United Kingdom | Yes | Yes | $2.99 | $12.99 |
| **South Korea** | SK Telecom, LG U+ | Singapore | Yes | Yes | $2.99 | $11.99 |
| **Thailand** | AIS, TrueMove H, dtac | Singapore, United Kingdom, Indonesia | Yes | Yes | $2.99 | $9.49 |
| **Singapore** | StarHub | Singapore | Yes | Yes | $2.99 | $13.49 |
| **Malaysia** | Maxis, CelcomDigi, U Mobile | Malaysia, Singapore | Yes | Yes | $2.99 | $6.99 |
| **Indonesia (incl. Bali)** | Telkomsel, Indosat, XL Axiata, Smartfren | Singapore, United Kingdom | Yes | Yes | $2.99 | $14.99 |
| **Hong Kong** | CSL, SmarTone, 3HK (H3G) | Singapore, Indonesia | Yes | Yes | $2.99 | $15.49 |
| **Macau** | CTM | Singapore, Indonesia | Yes | Yes | $2.99 | $15.49 |
| **Taiwan** | Taiwan Mobile | Singapore | Yes | Yes | $3.99 | $15.49 |
| **Greater China (CN+HK+MO)** | Tier-1 local partner networks | Singapore | Yes | Yes | $4.49 | $18.49 |
| **East Asia (CN+JP+KR)** | Tier-1 local partner networks | Singapore | Yes | Yes | $4.99 | $21.49 |
| **Asia Regional (30 Countries)** | Tier-1 local partner networks | Singapore, United Kingdom | Yes | Yes | $3.99 | $22.49 |
| **Europe Regional (35 Countries)** | Orange, Vodafone, Three, A1, Proximus | France, United Kingdom, Netherlands | Yes | Yes | $11.49 | $17.49 |
| **United States** | AT&T, Verizon | United States | Yes | Yes | $13.49 | $17.49 |
| **Global (117 Countries)** | AT&T, NTT docomo, Optus, Orange, Vodafone + partners | United Kingdom | Yes | Yes | $34.49 | $58.49 |

---

## 3. Quick Dual-SIM Checklist (Avoid Accidental Carrier Roaming Charges)

Before boarding your flight:

1. **Install over Wi-Fi, keep off until arrival** — Most modern travel eSIMs begin their validity clock only on first local tower attachment.
2. **Primary SIM (Home Carrier):** Keep `Turn On This Line` enabled only if you need incoming SMS OTPs; switch **Data Roaming = OFF** on your primary line.
3. **Travel eSIM:** Set as **Cellular Data** line and turn **Data Roaming = ON** (required for international eSIMs to attach to local partner towers).
4. **Disable `Allow Cellular Data Switching`** on iOS — Prevents your phone from silently falling back to your home carrier ($10–$12/day roaming passes) in weak-signal areas like subways or elevators.
5. **Verify your exit IP after landing:** Open `https://1.1.1.1/cdn-cgi/trace` (`loc=` shows your breakout country) or run `curl -s https://ipinfo.io/country`.

---

## 4. Machine-Readable Files & Live Sources

- Structured JSON dataset: [`asia-esim-routing-matrix.json`](asia-esim-routing-matrix.json)
- Flat CSV dataset: [`asia-esim-routing-matrix.csv`](asia-esim-routing-matrix.csv)
- Live coverage & exit-node directory: https://www.uyosim.com/en/coverage
- Live public catalog feed (JSON, USD): https://www.uyosim.com/api/public/plans-feed
- Practical guides (Dual-SIM, Alipay/WeChat Pay, Japan networks, Thailand TDAC): https://www.uyosim.com/en/guides

---

## Transparency & Disclosure

Full disclosure: This reference dataset is maintained by the team behind **UYO eSIM** (`UYO LLC`, Missouri, USA). All carrier mappings and exit-node exclusions reflect our automated catalog rules (`exitCountries` audited against HK/MO/CN breakout). Pull requests adding independent traceroute / exit-IP measurements across other travel eSIM providers are welcome.

## License

MIT License — see [`LICENSE`](LICENSE).
