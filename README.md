# Rishikesh Quest Log

A mobile-first hackathon demo concept built to help solo travelers and small groups plan Rishikesh adventures and match with open 18+ adult squads before booking on Bucketlistt.

> **Disclaimer:** This is a hackathon demo concept and is **not** run by or affiliated with Bucketlistt. Open squads, phone/ID verification steps, group chat, and the 3D valley layout are sample demo data. Only verified facts from Bucketlistt’s pages are listed; check Bucketlistt’s official booking pages for all other prices, rules, and limits.

## Features
- **0–100 XP (Experience Points) Quest Flow:**
  1. **Hook & 3-Question Quiz (+30 XP):** Matches visitors to a hero class (**Sky Runner**, **River Rider**, or **Ghat Walker**).
  2. **Group & Medical Check (+20 XP):** Validates youngest/oldest age, lightest/heaviest weight, and rafting medical rules, automatically swapping to a backup quest if rafting does not fit.
  3. **Sample Open Squads:** Shows sample 18+ squads (`Runs when 3 have joined`), waitlist support, Women-only and Same-age-band filters, and optional combo ideas to discuss with Bucketlistt via call or WhatsApp.
  4. **Safety Panel:** Mock phone/ID verification, mutual opt-in group chat, public meetup rule (Bucketlistt office in Tapovan, at least 15 minutes early), trusted-contact trip sharing, Report/Block controls, and activity limits/rules.
  5. **Pre-Flight Checklist & Booking (+50 XP):** Unlocks `Book on Bucketlistt` only after all 4 checks are ticked, plus `Copy squad invite` and `Start over`.
- **Interactive 3D Rishikesh Preview:**
  - Single-file WebGL valley with a 2D canvas fallback, blocky character movement, interactive trail cones, Tapovan squad room, real surrounding Rishikesh place names (**Tapovan**, **Badrinath Rd**, **Brahmpuri**, **NIM Beach**, **Shivpuri**, **Devprayag** route, **Triveni Ghat**, **River Ganga**, **Shivalik Foothills**), detailed Mini-Map, and playable spot previews (12 km rafting coin/obstacle mini-game, upside-down bungee jump, auto-exiting zip line, Ganga Aarti, and adventure park).

## Running Locally
Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8766
```
