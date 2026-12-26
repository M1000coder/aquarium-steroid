# 🐠 Aquarium Steroid

**Volume, heating and stocking for a calm, clear tank.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for aquarists and fish keepers who want the number now, not another account.

![Aquarium Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/aquarium-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Tank volume** (litres)
- **Water weight** (kg)
- **Heater watts** (W)
- **Filter flow target** (L/h)
- **Water change** (litres)
- **Stocking guide** (cm of fish)
- **Gravel needed** (kg)
- **Light watts guide** (W)
- **Evaporation top-up** (L/week)
- **Food monthly cost** (€/month)
- **CO2 bubble rate** (bubbles/min)
- **Electricity yearly** (€/year)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
