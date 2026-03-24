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

## GitHub Pages hosting

1. Create a new empty repository on GitHub (e.g. `weather-app-pages`).
2. From this folder on your machine:

   ```bash
   cd /Users/prasadprabhu/Documents/weather-app-pages
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git branch -M main
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source**: choose **Deploy from a branch**, branch **main**, folder **`/` (root)**.
4. After a minute, the site will be at:

   `https://YOUR_USERNAME.github.io/YOUR_REPO/`

   (GitHub shows the exact URL on the Pages settings screen.)

## Limitations

- Depends on Open-Meteo availability and browser `fetch` (CORS is allowed by Open-Meteo for these endpoints).
- Geocoding returns the best match; ambiguous names may need a country or region in the query.
