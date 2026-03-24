# Weather App — project report

## Summary

Single-page web app: enter a city name, fetch current conditions, show temperature in **Celsius** and **Fahrenheit**. No backend; runs entirely in the browser.

## Data source

- **[Open-Meteo](https://open-meteo.com/)** — free forecast and geocoding APIs, no API key for this use case.

## Files

| File        | Role                                      |
| ----------- | ----------------------------------------- |
| `index.html` | App UI, styles, and client-side JavaScript |

## How to run locally

Open `index.html` in a browser, or serve the folder:

```bash
cd weather-app-pages
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Repository

- **GitHub profile:** [github.com/prasadmpnet](https://github.com/prasadmpnet)
- **This project repo:** [github.com/prasadmpnet/weather-app](https://github.com/prasadmpnet/weather-app)

## Create the repo on GitHub (one-time)

GitHub repository names cannot contain spaces; use **`weather-app`**.

1. While signed in as **prasadmpnet**, open **[github.com/new](https://github.com/new)**.
2. **Repository name:** `weather-app`
3. Choose **Public**.
4. Do **not** add a README, `.gitignore`, or license (this folder already has them).
5. Click **Create repository**.

## Push this code and enable Pages

From your machine:

```bash
cd /Users/prasadprabhu/Documents/weather-app-pages
git remote add origin https://github.com/prasadmpnet/weather-app.git
git branch -M main
git push -u origin main
```

If `git remote add` says the remote already exists, use:

`git remote set-url origin https://github.com/prasadmpnet/weather-app.git`

Then on GitHub: **Settings → Pages → Build and deployment → Source** → **Deploy from a branch** → branch **`main`**, folder **`/` (root)** → Save.

Live app URL (after Pages builds):

**https://prasadmpnet.github.io/weather-app/**

## Limitations

- Depends on Open-Meteo availability and browser `fetch` (CORS is allowed by Open-Meteo for these endpoints).
- Geocoding returns the best match; ambiguous names may need a country or region in the query.
