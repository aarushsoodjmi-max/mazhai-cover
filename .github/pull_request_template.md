<!--
  DOOMFORGE PR FORM — fill every field marked (required). Sections marked
  (required for the final PR) can be left empty on working PRs.
  DoomBot reads this form. PRs with empty required fields or unticked
  declarations are marked "Form incomplete" and cannot be submitted for
  final evaluation. Do not delete the headings or the hidden field markers.
-->

<img src="https://doombot.180dcvitc.org/icon-192.png" width="64" height="64" alt="DoomForge logo">

## 1. Team (required)
- **Team code:** <!-- field:team_code --> MAZHAI
- **Team name:** <!-- field:team_name --> Mazhai Cover
- **GitHub usernames of contributors in this PR:** <!-- field:contributors --> aarushsoodjmi-max

## 2. Summary (required)
<!-- field:summary -->
<!-- What does this PR do, in 2–5 sentences? -->
Mazhai Cover is a parametric rain-insurance service for gig delivery riders in Chennai. It ingests hourly rainfall per zone, detects trigger spells (≥20 mm/hour for 2 consecutive hours), deduplicates events, applies per-zone weekly payout caps, and computes zone premiums, subsidy-adjusted rider prices and portfolio loss ratios. The PR also ships the Flask API, the React dashboard, the Monte-Carlo risk simulation and the ElevenLabs voice-alert integration. It is hardened per the product/API rules (signed webhook, bearer-protected admin, rate limiting, strict CORS and secure cookies) and covered by automated tests.

## 3. Issues addressed (required)
<!-- field:issues -->
<!-- List issue numbers, e.g. Closes #3, Fixes #7. Write "none" for a new feature. -->
none (new feature)

## 4. How to run (required)
<!-- field:run_steps -->
<!-- Exact commands to install, run and test your change. -->
```bash
pip install -r requirements.txt
pip install -e .
python -m mazhai.main
pytest -q
python -m flask --app "mazhai.api:create_app" run --host 127.0.0.1 --port 5000
```

## 5. Challenge checklist (required)
<!-- field:challenge -->
- **Rainfall trigger (mm/hour × consecutive hours):** 20 mm/hour × 2 consecutive hours per zone (1 cm = 10 mm; blank readings are unknown and break the spell)
- **Flood extension (24-hour rainfall threshold and zones), or "none":** none
- **Payout per event / max events per week / season cap per rider:** ₹500 / no fixed event-count cap — per-zone weekly payout cap of ₹40,000–₹80,000 applies / none
- **Weekly gross premium (per zone or city-wide):** ₹7.27–₹10.89 per rider/week by zone; ≈₹50,963/week city-wide
- **Rider price after Zipkart subsidy (40%, capped at ₹12/week):** ₹4.36–₹6.53 per rider/week
- **Expected loss per rider:** ₹62.85 per 13-week season
- **Expected loss ratio (must be ≤ 65%):** 21.75%
- **Expected take-up (must be ≥ 45%):** 60%
- **1-in-100 season loss (must be ≤ ₹4.0 crore):** ₹3,500
- **Most expensive / cheapest zone price ratio (must be ≤ 2.5×):** 1.50×
- [x] Season modelled as 13 weeks, 1 Oct – 31 Dec 2026

## 6. ElevenLabs integration (required for the final PR)
<!-- field:elevenlabs -->
- **What it does in this product:** Generates Tamil or English MP3 voice alerts that are sent to covered riders when a rainfall trigger fires.
- **File(s) where it is called:** `src/mazhai/voice.py` (`narrate(text: str) -> bytes`, called from the trigger/payout alert flow)
- **Env variable that holds the key:** `ELEVENLABS_API_KEY`

## 7. Design notes (required)
<!-- field:design -->
<!-- Scalability, modularity and security decisions. Why is this the simplest
     solution that works? Note anything you deliberately left out. -->
The code is split into small, single-purpose modules (`data_loader`, `triggers`, `payouts`, `pricing`, `simulation`, `api`, `voice`) so pricing, trigger detection and delivery can evolve independently. Public signatures in `src/mazhai/` are kept stable for dependent modules. The API is stateless per request with a small in-process cache for the deterministic simulation, keeping the deployment simple while still serving repeat traffic cheaply. Security follows the rules: the rainfall webhook verifies an HMAC-SHA256 hex digest of the raw body against `MAZHAI_WEBHOOK_SECRET` and rejects unsigned/badly signed calls with 401; `/api/admin` requires `Authorization: Bearer <MAZHAI_ADMIN_TOKEN>`; clients are limited to 600 requests/minute (429 beyond that); CORS is restricted to `MAZHAI_ALLOWED_ORIGIN`; and session cookies are `HttpOnly` with `SameSite=Lax`/`Strict`. All secrets are read from environment variables only. Deliberately left out: a persistent database and background worker, since the current dataset and traffic profile are small and a single process is the simplest correct solution.

## 8. Tests (required)
<!-- field:tests -->
<!-- Tests you added or changed and what they cover. -->
`pytest -q` passes 18/18 tests. Coverage includes: rainfall unit handling and explicit dry hours (`test_data_loader.py`); trigger detection for two-hour spells and below-threshold hours (`test_triggers.py`); flat per-event payouts, duplicate-event collapse and eligible-only subsidy (`test_payouts.py`); premium formula and cap (`test_pricing.py`); API health, zones, report shape/filter, simulation, and static frontend assets (`test_api.py`); and React frontend serving/API wiring (`test_frontend.py`). `python -m mazhai.main` smoke-tests the pricing report.

## 9. Declarations (all required)
- [x] No API keys, tokens or secrets are committed; all keys are read from environment variables.
- [x] I did not delete, skip or weaken existing tests to make them pass.
- [x] This work was done by our team during DOOMFORGE; any AI tool or external code used is credited above.
- [x] I understand only ONE PR per team is submitted for final evaluation from the DoomForge dashboard, and that submission is locked.
