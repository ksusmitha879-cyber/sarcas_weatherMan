# sarcas_weatherMan
# ⛅ The Sarcastic Weatherman

An open innovation AI tool that combines the free Open-Meteo Weather API with Claude to deliver hilariously sarcastic, city-specific weather forecasts with zero sympathy and maximum shade.

![Powered by Claude](https://img.shields.io/badge/Powered%20by-Claude%20AI-7F77DD?style=flat-square) ![Netlify](https://img.shields.io/badge/Deployed%20on-Netlify-00C7B7?style=flat-square) ![Open-Meteo](https://img.shields.io/badge/Weather-Open--Meteo%20API-4070E0?style=flat-square)

---

## Demo

> **Input:** Miami
>
> **Output:** "It's 95°F with 80% humidity in Miami today. Step outside if you want to experience what a dumpling feels like inside a steamer basket. The wind is doing absolutely nothing useful at 4 mph — basically decorative at this point. Outfit recommendation: a swimsuit, sunscreen, and the quiet acceptance of defeat. Survival tip: stay near any body of water that isn't the outdoors."

---


## Deployed Link - https://sarcastweather.netlify.app

## Features

- Real live weather data via Open-Meteo API (no API key required)
- Two-step flow — fetch real weather → roast it with Claude
- Geocoding support — type any city in the world
- 6 quick-city buttons for instant testing
- Weather preview card showing temp, humidity, wind, and condition
- Culturally specific roasts referencing the city
- Mandatory clothing recommendation in every forecast
- Food/object analogy describing how the weather feels
- Dark space-themed UI with gradient background
- Copy forecast to clipboard

---

## Project Structure

```
08-sarcastic-weatherman/
├── index.html
├── .gitignore
└── netlify/
    └── functions/
        └── generate.js
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Netlify CLI](https://docs.netlify.com/cli/get-started/) — `npm install -g netlify-cli`
- An [Anthropic API key](https://console.anthropic.com/)
- No weather API key needed — Open-Meteo is completely free

### Local Development

```bash
git clone https://github.com/yourusername/sarcastic-weatherman.git
cd sarcastic-weatherman
netlify login
netlify dev
```

Open [http://localhost:8888](http://localhost:8888)

### Environment Variables

```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

Only the Anthropic key is needed. Open-Meteo requires no authentication.

---

## Deployment

```bash
netlify deploy --prod
```

Add `ANTHROPIC_API_KEY` in **Netlify Dashboard → Site configuration → Environment variables**, then redeploy.

---

## How It Works — Two API Calls

This project demonstrates function calling / tool use pattern with two separate APIs:

```
Step 1 — User types a city name
        ↓
Open-Meteo Geocoding API converts city name → latitude & longitude
        ↓
Open-Meteo Forecast API returns live weather data
(temperature, feels-like, humidity, wind speed, weather condition)
        ↓
Weather preview card displayed to the user

Step 2 — User clicks "Roast this weather"
        ↓
Real weather data injected into Claude prompt
        ↓
generate.js forwards to Anthropic with API key
        ↓
Claude generates a city-specific sarcastic forecast
        ↓
Forecast displayed with copy button
```

---

## APIs Used

| API | Purpose | Cost | Key Required |
|---|---|---|---|
| Open-Meteo Geocoding | City name → coordinates | Free | No |
| Open-Meteo Forecast | Live weather data | Free | No |
| Anthropic Claude | Sarcastic commentary | Pay per use | Yes |

---

## Prompt Template

```
You are a sarcastic meteorologist who loves roasting weather conditions.
Give a weather report based on this real data: [Weather Data].
Be creative, specific, and bitingly sarcastic.
Include a clothing recommendation (make it funny).
Use a specific food or object analogy to describe how the weather feels.
End with a mock survival tip for the day.
```

---

## Important Note on Fetch Calls

This project has **two fetch calls** in `index.html`:

1. `fetch('https://geocoding-api.open-meteo.com/...')` — **keep unchanged**
2. `fetch('https://api.anthropic.com/v1/messages', ...)` — **change to** `/.netlify/functions/generate`

Only the Anthropic call goes through the serverless function. The Open-Meteo calls go directly from the browser since they require no API key.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Icons | Tabler Icons |
| Weather Data | Open-Meteo (free, no key) |
| AI Model | Claude Sonnet (claude-sonnet-4-6) |
| Backend | Netlify Serverless Functions |
| Hosting | Netlify |

---

## License

MIT
