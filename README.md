# Mazhai Cover
#TEST
#DOOMBOT TEST 
Mazhai (மழை) means "rain" in Tamil. Mazhai Cover is parametric rain insurance for gig delivery
riders in Chennai: when rainfall in a rider's zone crosses the trigger, every covered rider in that
zone is paid automatically, with no claim to file.

This service computes triggers, payouts and premiums, and serves the dashboard and the API that the
rainfall provider and the operations team use. It is going to production. Make it correct, secure
and ready for real traffic. Extra features are welcome.

## Quick start
```bash
pip install -r requirements.txt
pip install -e .
python -m mazhai.main          # pricing report
pytest
python -m flask --app "mazhai.api:create_app" run --host 127.0.0.1 --port 5000
```

## Product rules
| Rule | Value |
|---|---|
| Rainfall units | `rainfall_unit` is `mm` or `cm` (any case, may have spaces); 1 cm = 10 mm |
| Missing readings | A blank reading is unknown, not a dry hour. An unknown hour breaks a spell |
| Trigger | Rainfall ≥ 20 mm in **2 consecutive hours** in a zone. One event per uninterrupted spell, however long it lasts, including spells that run past midnight |
| Event identity | `(zone_id, start_time, end_time)`; the same event delivered twice is paid once |
| Payout per event | ₹500 flat |
| Weekly cap | Per zone and per ISO week, total payouts never exceed that zone's `weekly_payout_cap` |
| Subsidy | ₹50/month, only for riders whose `subsidy_eligible` is true |
| Premium cap | The highest zone premium is at most **2.5×** the cheapest zone premium |
| Loss ratio | total payouts ÷ total earned premium, where earned premium = Σ premium × members |

## API and operations requirements
- **Rainfall webhook** `POST /webhooks/rainfall`: the provider signs every delivery with
  HMAC-SHA256 of the raw request body, key `MAZHAI_WEBHOOK_SECRET`, hex digest in the
  `X-Mazhai-Signature` header. Anything unsigned or wrongly signed is refused with 401.
- **Admin** `GET /api/admin`: requires `Authorization: Bearer <MAZHAI_ADMIN_TOKEN>`.
- **Rate limit**: at most 600 API requests per minute per client; beyond that the API answers 429.
- **Browser access**: cross-origin calls are allowed only from `MAZHAI_ALLOWED_ORIGIN`. Session
  cookies are `HttpOnly` with `SameSite=Lax` or `Strict`.
- The service will face the internet. Treat every request, header and stored blob as hostile.

## Layout
```
data/          synthetic rainfall, zones and riders
src/mazhai/    data_loader, triggers, payouts, pricing, simulation, api, main, voice
frontend/      React 18 dashboard (CDN, no build step)
tests/         tests
```

## ElevenLabs (required for the final PR)
`mazhai.voice.narrate(text: str) -> bytes` returns MP3 audio from ElevenLabs text-to-speech,
for example a Tamil or English voice alert to riders when a trigger fires. Read the key from
`ELEVENLABS_API_KEY` and the base URL from `ELEVENLABS_BASE_URL` (default
`https://api.elevenlabs.io`), POST `{base}/v1/text-to-speech/{voice_id}` with the `xi-api-key`
header and a JSON body containing `text`, and raise `mazhai.voice.VoiceError` on an API error
without including the key. Use only the standard library or packages in `requirements.txt`.

## Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License
MIT. See [LICENSE](./LICENSE).
