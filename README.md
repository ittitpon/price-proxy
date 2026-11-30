# price-proxy

GitHub Action that scrapes Thai **gold / fuel / PM2.5** every 15 min and commits a
single clean `data.json`. The ESP32 (`claude_limits`) fetches that one file instead
of parsing 3 fragile HTML pages itself.

## data.json

```json
{
  "updated": "2026-09-09T15:40:00Z",
  "errors": {},
  "gold": {"bar_buy":68300,"bar_sell":68500,"orn_buy":66931.4,"orn_sell":69300,
           "spot":4406,"fx":32.85,"change":-50,"round":"18","time":"09/09/2569 15:16"},
  "fuel": {"g95":39.09,"e20":34.09,"e85":30.03,"g91":38.72,"b95":48.08,"diesel":39.84},
  "fuel_local": {"province":"อุดรธานี","district":"เมืองอุดรธานี","source":"PTT OR",
           "date":"2026-11-26T05:00","districts":{"เมืองอุดรธานี":{"g95":38.0,"e20":30.16,"diesel":39.9,"b20":33.46}}},
  "air":  {"pm25":9.3,"aqi":16,"station":"Udon Thani (Nong Prajak)","time":"2026-09-09 15:00"}
}
```

Each source is independent. If one fails to scrape, the previous value is kept and
the reason goes in `errors` — the ESP32 keeps showing something and you get a log.

## Sources

| key | site | note |
|---|---|---|
| gold | `classic.goldtraders.or.th/` (home page `lbl*` spans) | GTA official; spot from foreign tab, fx from open.er-api.com, `change` computed vs prev day |
| fuel | `motorist.co.th/petrol-prices` | Bangkok, cheapest station per grade |
| fuel_local | `orapiweb.pttor.com/oilservice/OilPrice.asmx` (SOAP `CurrentOilPriceProvincial`) | official PTT pump prices for every district of `FUEL_PROVINCE` (อุดรธานี); keys `g95 g91 e20 b95 diesel b20` (+`e85` where sold) |
| air  | `air4thai.pcd.go.th/services/getNewAQI_JSON.php` | station `91t` = Nong Prajak Park, Udon Thani |

## Setup (once)

```
gh auth login
cd ~/Desktop/esp32/price-proxy
git init && git add -A && git commit -m "init"
gh repo create price-proxy --public --source=. --push
```

Then the Action runs on its own every 15 min. The ESP32 reads:
```
https://raw.githubusercontent.com/<you>/price-proxy/main/data.json
```

## When a site changes its HTML

Edit `scrape.py` (regex / cell index), commit, push. **No ESP32 reflash.**
Check `errors` in the latest `data.json` or the Actions log to see what broke.

## Local test

```
python3 scrape.py      # writes data.json, prints each source
```

## fuel.html: fuel cost calculator

A single-file web page that uses `data.json` fuel prices to work out:

- trip cost from distance (one way or round trip)
- litres and range from a budget
- cost to fill the tank from the % left
- which grade is cheapest per km for your car (adjusts km/l for E20/E85/B95)
- prices for any Udon Thani district (PTT) or the Bangkok cheapest-station prices
- fill-up log per car: real km/l from consecutive full-tank fills (partial fills count toward
  the next full one), real cost per km, monthly spend for the last 6 months, CSV export/import
- optional sync across devices through a private GitHub Gist (`fuel-sync.json`): paste a
  classic token with only the `gist` scope once per device; cars and log entries are merged by
  id (deletions kept as tombstones, newest car edit wins) on load, on focus and after each change

Cars (name, fuel, km/l, tank size) and price overrides are kept in the browser's
localStorage. Prices load from raw.githubusercontent.com and from `data.json` next to the
page at the same time and the newest wins, so a cached or pinned copy of the page still
shows the bot's latest prices; the prices built into the file are the fallback.

Hosted on GitHub Pages by `.github/workflows/pages.yml` (Pages source: GitHub Actions) at
`https://ittitpon.github.io/price-proxy/`, redeployed when the page, service worker, manifest
or icons change on `main`. raw.githack.com now puts a notice page in front of HTML, so use Pages.

Installable as an app (PWA): `manifest.json`, `icons/` and `sw.js` (network-first
for the page's own files, cached for offline). On iPhone open the page in Safari → Share →
Add to Home Screen. The last prices fetched are kept for offline starts.

```
python3 -m http.server   # then open http://localhost:8000/fuel.html
```
