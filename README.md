<div align="center">

# FareSnap

**Multi-modal Indian ride and metro fare comparison — an archived Expo/React Native prototype with an ONDC Beckn gateway and India-specific geo engines.**

[![Status](https://img.shields.io/badge/status-archived%20prototype-lightgrey)](#status-and-limitations)
[![Release](https://img.shields.io/badge/release-v2.1.0-2ea44f)](https://github.com/deveshkolte/FareSnap/releases/latest)
[![Expo](https://img.shields.io/badge/Expo-SDK%2058-000020?logo=expo&logoColor=white)](package.json)
[![Tests](https://img.shields.io/badge/tests-4%20passing-2ea44f)](tests/)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

> **Status: archived prototype (v2.1.0).** Consumer aggregation across closed ride-hailing apps was sunset because walled-garden anti-bot defenses make client-side scraping unsustainable. The reusable protocol core was extracted into [ondc-trv10-kit](https://github.com/deveshkolte/ondc-trv10-kit). This repository is kept as a reference implementation and is not under active development.

## Download the last build

| Build | File | Size | Compatibility |
| --- | --- | --- | --- |
| FareSnap v2.1.0 | [faresnap.apk](https://github.com/deveshkolte/FareSnap/releases/latest/download/faresnap.apk) | 95.3 MB | Android 10+ (arm64 / x86_64) |
| All versions (v1.0.0 → v2.1.0) | [Releases](https://github.com/deveshkolte/FareSnap/releases) | — | Android APK |

## Screenshots

| Home | Provider hub | City-locked location | Pickup pin | Compare fares |
| --- | --- | --- | --- | --- |
| <img src="assets/screenshots/home.png" width="150" alt="Home dashboard"> | <img src="assets/screenshots/plugins.png" width="150" alt="Provider connection hub"> | <img src="assets/screenshots/location.png" width="150" alt="Bounded autocomplete"> | <img src="assets/screenshots/map-picker.png" width="150" alt="Pickup pin adjuster"> | <img src="assets/screenshots/compare.png" width="150" alt="Fare comparison"> |

## What it did

- **Compared rides across providers** — quotes from ONDC/Beckn BPPs, calibrated city fare estimates, and hand-off deep links to installed apps with pre-filled pickup and drop.
- **Smart Pickup** — snaps a trapped pickup pin (divided-road U-turns, tech-park gates) to a walking-distance road junction and estimates the fare saved.
- **Bounded Indian geocoding** — 4-tier autocomplete (curated metro/airport hubs, Ola Maps POI, bounded Nominatim, Photon) with a strict 90 km city boundary.
- **Metro + auto split-route calculator** and **15-minute rain-radar surge forecast** (Open-Meteo).
- **Commute Guard, Spend Lens, and an ONDC Beckn TRV10 BAP gateway** with Ed25519/Blake2b request signing.

## Architecture

```text
Pickup / drop (coords or Google Maps link)
        │
        ▼
4-tier India-bounded geocoder (curated hubs → Ola Maps → bounded Nominatim → Photon)
        │  strict 90 km radius, GPS city detection
        ▼
Routing & savings intelligence
  • OSRM junction-based Smart Pickup snapper
  • Metro + first/last-mile auto split calculator
  • Open-Meteo 15-min rain-radar surge forecast
  • EWMA field calibration
        │
   ┌────┴─────────────────────────┐
   ▼                              ▼
ONDC Beckn TRV10 BAP gateway   Native-app bridge (deep links, Namma Yatri OTP)
(ondc-test/server.js, :4040)
```

### Core modules

| Module | Path | What it does |
| --- | --- | --- |
| Bounded geocoder | `utils/placeAutocompleteEngine.ts` | City-locked, multi-provider autocomplete with Haversine boundary filter. |
| Smart Pickup | `utils/smartPickupEngine.ts` | Inspects OSRM step junctions and suggests a nearby main-road pickup node with walking path and savings. |
| ONDC BAP gateway | `ondc-test/server.js` | Plain `node:http` server: Beckn `/search` signing, `/on_search` catalog parsing, session handling. Keypair generator: `ondc-test/generate-keys.js`. |
| Quote engine | `utils/quoteEngine/` | Provider aggregation, deduplication, fare normalization. |
| Metro combo | `utils/metroComboEngine.ts` | Multimodal metro + auto/bike split-route fares. |
| Rain surge | `utils/fareEngine.ts` | Open-Meteo precipitation → surge multiplier and clearing-time hint. |
| Provider hub | `app/plugins.tsx`, `components/LinkAppsModal.tsx` | Deep links (`uber://`, `olacabs://`, `rapido://`) and Namma Yatri SMS OTP flow via `api.moving.tech`. |

## Run locally

Prerequisites: Node.js 20+ (or Bun), Expo Go / Android emulator (SDK 58).

```bash
git clone https://github.com/deveshkolte/FareSnap.git
cd FareSnap
npm install            # or bun install
cp .env.example .env   # fill in the values below

npm run backend        # ONDC gateway on :4040
npx expo start         # mobile app
npm test               # engine unit tests
```

`.env` (see `.env.example`):

```ini
EXPO_PUBLIC_ONDC_BAP_URL=http://localhost:4040
EXPO_PUBLIC_AI_PROXY_URL=http://localhost:4040/proxy/ai-insight
EXPO_PUBLIC_OLA_MAPS_API_KEY=your_ola_maps_key_here
```

## Tests

```bash
npm test
```

Current result: **4 tests passing** (`node --test tests/engines.test.js`) covering Beckn search payload construction, `on_search` catalog parsing, Beckn auth headers, and quote-engine deduplication. This is a prototype-level suite, not comprehensive coverage.

## What I took away from it

1. **Client-side consumer scraping is not a business.** Uber/Ola/Rapido use bot management, TLS fingerprinting, and obfuscated DOMs. Any aggregator built on scraping them is in permanent maintenance.
2. **Open protocols are the viable route.** ONDC Beckn TRV10 gives standardized, cryptographically signed contracts between buyer and seller apps — so the protocol core was extracted into [ondc-trv10-kit](https://github.com/deveshkolte/ondc-trv10-kit).
3. **Indian spatial data needs local rules.** Straight-line distance and generic geocoders fail around divided roads, gated tech parks, and dense urban areas.

## Repository layout

```text
app/            Expo Router screens: (tabs)/index, spend, plugins, location, results
components/     Map modals (Leaflet pickup/route), provider link sheet
utils/          Geocoder, Smart Pickup, fare/quote/metro/rain engines
ondc-test/      Beckn BAP gateway (server.js) + key generator + data
supabase/       schema.sql (fare-report pooling table)
tests/          engines.test.js
assets/         App icons, screenshots
```

## Status and limitations

- **Archived, not maintained.** Dependencies (Expo SDK 58, Ola Maps, api.moving.tech) may drift or stop working; there is no hosted backend.
- **Requires third-party credentials/endpoints** (Ola Maps key, OSRM, Nominatim/Photon, Open-Meteo, ONDC/Namma Yatri). Public endpoints have usage limits.
- **Small test suite (4 tests).** Only core engines are covered.
- **Android APK only.** No iOS release is provided.
- **Independent project.** Not affiliated with ONDC, Namma Yatri, Ola, Uber, Rapido, or any listed provider.

## License

MIT. See [LICENSE](LICENSE).
