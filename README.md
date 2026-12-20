<div align="center">
  <img src="docs/readme/hero.jpg" alt="Location Tracker: one button, no build step" width="100%">
  <h1>LOCATION_TRACKER</h1>
  <p><b>One button. One HTML file. No build step.</b><br>
  Open the page, tap the button, and your browser asks where you are. If you say yes, the page sends the coordinates and your IP to a Google Apps Script web app.</p>
  <p>
    <a href="https://recluse-sage.github.io/LOCATION_TRACKER/"><img src="https://img.shields.io/badge/Live%20demo-recluse--sage.github.io-007BFF?style=for-the-badge&labelColor=0F172A" alt="Live demo"></a>
    <img src="https://img.shields.io/badge/files-1%20HTML%20file-0F172A?style=for-the-badge&labelColor=0F172A" alt="One HTML file">
    <img src="https://img.shields.io/badge/host-GitHub%20Pages-007BFF?style=for-the-badge&labelColor=0F172A" alt="Hosted on GitHub Pages">
  </p>
</div>

## What it does

That is the whole app:

1. You press **Share My Location**.
2. The browser asks for permission to read your location.
3. If you allow it, the page fetches your public IP from [ipify](https://www.ipify.org/).
4. It sends the latitude, longitude and IP to the Apps Script URL stored in `index.html`.
5. The page says thank you, or shows a readable message if the browser blocks location access.

Everything lives in `index.html`: markup, styles and script. There is no package.json, no bundler and no dependencies to install.

## Try it

The live copy is at [recluse-sage.github.io/LOCATION_TRACKER](https://recluse-sage.github.io/LOCATION_TRACKER/). It is served over HTTPS, which browsers require before they will hand over a location.

The page will ask for permission. If you would rather not share your real location, open DevTools, use a location override, or just read the source. The code is short enough to check before you click.

## Make it yours

1. Open a Google Sheet and create an Apps Script web app. Deploy it so anyone can send a `POST` request to it.
2. Open `index.html` and replace the value of `GOOGLE_SCRIPT_URL` with your deployment URL. The current value points at the original experiment.
3. Serve the file over HTTPS. GitHub Pages works fine, and this repo already includes `.github/workflows/static.yml` to deploy the root on every push to `main`.

If you fork it, use your own Apps Script endpoint. Do not send your location to someone else's script just because the URL was left in a public repo.

## Good to know

- This is an early experiment from 2025. It sends data and shows a thank-you message; it does not confirm what the Apps Script on the other end did with it.
- The request uses `mode: 'no-cors'`, so the page cannot read the response. If the script URL breaks or rejects the request, the page may still say it worked.
- Location data is sensitive. The page sends coordinates and IP to the configured script, and the browser will show a permission prompt. Only deploy it somewhere you control.
- There is no styling framework and no hidden tracking beyond the request to ipify. Both network calls are visible in the source.

## Repository layout

```text
index.html                     the whole app
.github/workflows/static.yml  GitHub Pages deployment
docs/readme/hero.jpg           banner for this README
```

## Related

- [location-api-backend](https://github.com/recluse-sage/location-api-backend): the Express version of the idea, with email and reverse geocoding.
- [PinSafe](https://github.com/recluse-sage/PinSafe): the React front end that goes with that API.

## Licence

No licence file yet. If you want to reuse it, open an issue or get in touch first.
