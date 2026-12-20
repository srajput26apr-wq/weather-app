# SKYCRED · Weather

> Check the sky’s credit score before you step out.

**Live:** [weather-app-umber-seven-12.vercel.app](https://weather-app-umber-seven-12.vercel.app/)

SKYCRED is a single-page, CRED-inspired weather lookup. Search any city or tap one of ten popular cities to get current conditions on a dark “weather card”, a plain-language mood verdict, and the raw WeatherAPI.com payload for anyone who wants to look under the hood.

It is completely static: no backend, no build step, no framework, no analytics and no browser storage.

## What it does

- **One-tap or one-search lookup** — ten city chips (Mumbai, Delhi, Bengaluru, Hyderabad, Chennai, Kolkata, Pune, Ahmedabad, New York, London) plus free-text search for any city worldwide.
- **Weather card** — city, region/country, local time in the city’s own timezone, condition icon, rounded temperature, feels-like temperature, condition text and three stat tiles (humidity, unrounded wind in kph, raw UV index).
- **Mood pill** — a client-side `getMood(tempC, humidity, windKph)` function that turns the numbers into a one-line “what to wear” verdict using eight ordered rules.
- **Developer payload** — Formatted JSON (2-space indent) and Raw JSON (minified) tabs, each in a scrollable box capped at 320 px, with a one-click Copy button that confirms with “Copied!” for 1.2 seconds.
- **Honest states** — gold loading spinner, red API error message, and a dedicated network error message. There is no retry button; edit the city and search again.

## Mood rules

`getMood` checks these top to bottom and returns the first match. It uses only the unrounded `temp_c`, `humidity` and `wind_kph` from the API — never the condition text, UV or time of day.

| Order | Rule | Emoji | Label | Advice |
| --- | --- | --- | --- | --- |
| 1 | temp ≥ 36°C | 🔥 | Scorching Mode | Blazing hot — hydrate and stay indoors. |
| 2 | temp ≤ 8°C | 🥶 | Freeze Frame | Bone-chilling cold — bundle up tight. |
| 3 | 20–28°C, humidity < 60%, wind < 15 kph | 😎 | Blissful & Breezy | Textbook perfect weather — go outside. |
| 4 | humidity ≥ 80% | 💦 | Sticky Situation | Heavy, humid air — expect some sweat. |
| 5 | wind ≥ 30 kph | 🌪️ | Wild & Windy | Strong gusts — hold onto your hat. |
| 6 | temp > 28°C | ☀️ | Warm & Sunny | Pleasant warmth, light layers work. |
| 7 | temp < 20°C | 🧥 | Cool & Crisp | A light jacket will serve you well. |
| 8 | anything else | 🙂 | Mild Mood | Nothing extreme — a balanced day ahead. |

Because the card rounds `temp_c` while the mood rules use the raw value, a card can read **36°C** for 35.6°C while the mood says **Warm & Sunny**. That matches the intended rule order.

## Tech

- `index.html` — markup, inline styles reference, and all app logic (including the API key and `getMood`) in one inline script.
- `styles.css` — self-hosted Manrope and JetBrains Mono fonts, dark gold/violet design system, responsive card, JSON explorer.
- `assets/` — favicon and the two Latin WOFF2 font subsets.
- `vercel.json` — clean URLs and a few low-risk security headers.
- `.env` / `.env.example` — local mirror of the WeatherAPI key (`.env` is gitignored; `.env.example` is the template).

## Run locally

No install or build is needed. Serve the folder over HTTP so the browser can call the API normally:

```powershell
# any static server works; for example, with Node installed:
npx serve . -l 4173

# or with Python installed:
python -m http.server 4173
```

Then open `http://localhost:4173/`.

Opening `index.html` directly via `file://` may be blocked by the browser’s local-file security policy when calling WeatherAPI.com, so a local server is preferred.

## API and key handling

The page makes one kind of request:

```http
GET https://api.weatherapi.com/v1/current.json?key=<API_KEY>&q=<encoded-city>
```

- `q` is trimmed and URL-encoded (for example, `New York` becomes `New%20York`).
- No `aqi` or `lang` parameter is sent. Nothing is cached.
- Each search or chip tap makes exactly one request. The Search button is never disabled during a request, so rapid actions can run in parallel; whichever response arrives last wins.
- A JSON response with an `error` object, or a non-2xx HTTP status, shows the API’s own message. A thrown `fetch`, or a non-JSON response such as a CDN error page, shows the network error message.

WeatherAPI.com’s free plan uses a key sent in the query string, and this zero-build static build keeps it inline in `index.html` so the browser can call the API directly. That means the key is public in the page source and can be read or abused by anyone. Before using this for anything beyond a demo, rotate the key, restrict it if your plan allows, or move the call behind a small serverless proxy. A local `.env` file mirrors the key for convenience and is intentionally excluded from Git.

## Deploy

The live site is deployed on Vercel as the static project `weather-app`:

- https://weather-app-umber-seven-12.vercel.app/
- https://weather-app-project-managent.vercel.app/

To deploy it yourself, import the repository into Vercel with no framework preset, no build command and no output directory.

## Attribution

Powered by [WeatherAPI.com](https://www.weatherapi.com/) · Not a real credit score, just vibes.
