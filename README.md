# AgroVision

A web app that turns NASA Earth observation data into plain, practical guidance for farmers: soil conditions, crop growth, weather, and drought and flood alerts, in one place.

Built by **The Astros** for the **NASA Space Apps Challenge 2024**, for the challenge “Leveraging Earth Observation Data for Informed Agricultural Decision-Making”. AgroVision was picked as a **Global Nominee** — among the top ~1% of 10,000+ projects, from 93,520 participants, 19,000+ teams and 163+ countries.

## What it does

- Soil monitoring and soil condition reports
- Crop growth tracking and crop recommendations
- Weather patterns, hourly forecasts and air quality
- Drought and flood alerts
- Climate resilience guidance for farming decisions

## Demo

Live demo (currently inactive): https://nasa-hackathon.vercel.app/

The machine-learning model runs on a separate server: https://github.com/sartizalamayon/nsac-model — pull from the `non-prod` branch.

## Team — The Astros

- Nazmus Sakib — Team Lead & Machine Learning Expert
- Sartiz Alam Ayon — Backend & Machine Learning Expert
- Minhazur Rahaman Ratul — Product Designer
- Mehedi Hasan Fuad — Researcher & Team Organizer
- Rukiaya Mim — Researcher & Video Editor
- SM Fardin — Management Executive, Researcher & Video Editor

## Tech

Next.js 14, TypeScript, Tailwind CSS, Supabase (auth and data), OpenWeatherMap, and the separate model server above.

## Run the app locally

### Requirements

```
Node.js > v.18
Npm > v.10
```

### Run those commands in order

```bash
cp .env.example .env.local
# Update the .env.local file accordingly
```

Environment variables in `.env.local`:

| Variable | Used for |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `NEXT_PUBLIC_BASE_URL` | Public base URL of the app, e.g. `http://localhost:3000` |
| `WEATHER_API_KEY` | OpenWeatherMap API key — get one from https://home.openweathermap.org/api_keys |

```bash
npm install -g pnpm
pnpm install
pnpm dev
```

### Preview the app

Open [http://localhost:3000](http://localhost:3000) in your browser.
