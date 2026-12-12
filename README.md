# Weather Buddy

A kid-friendly weather app. Kids build an avatar, and the app dresses it for the day's weather: what to wear in the morning, whether to take the jacket off at lunch, and whether rain is coming.

**Live app:** https://gjinich.github.io/weather-buddy/

## How it works

- Weather comes live from [Open-Meteo](https://open-meteo.com/) (free, no API key needed). If it can't be reached, the app falls back to sample data.
- Temperatures are shown on a kid scale ("Fridge cold", "Sweater weather", "Just right"...) instead of numbers.
- Tap any piece of clothing to switch it. Every option offered is weather-ready.
- Tap the top strip for the grown-up view: real numbers, hourly temps, and the option to hide clothes a kid doesn't own.
- In the grown-up view, **Change location** lets you search for a city or ZIP code (via Open-Meteo's geocoding) or use your phone's location. San Francisco is the default.
- Add it to your iPhone home screen (Safari → Share → Add to Home Screen) for an app icon and full-screen view.
- Kid profiles and the chosen location are saved in the browser (localStorage). Only the location's coordinates are sent, to Open-Meteo, to get the forecast.

The whole app is a single `index.html` file with no build step, plus its icons (`icon.svg` and PNG sizes) and `manifest.webmanifest`.

Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).
