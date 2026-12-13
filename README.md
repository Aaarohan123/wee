# Spotify synced lyrics

Shows time-synced lyrics for the song playing on your Spotify. One HTML file, no build step, no client secret. Lyrics come from LRCLIB.

## Put it on GitHub Pages
1. Create a public repository and upload `index.html` and `README.md`.
2. Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
3. Your site appears at `https://YOURNAME.github.io/REPO/`.

## Connect Spotify
1. Go to https://developer.spotify.com/dashboard and create an app with **Web API**.
2. Add your site address as the Redirect URI, exactly, including the final `/`.
3. Open your site, paste the Client ID, press **Connect Spotify**.

The app owner needs Spotify Premium. Other users must be added under User Management (5 users maximum).

## Run locally
Run `python -m http.server 8000 --bind 127.0.0.1`, register `http://127.0.0.1:8000/` as the Redirect URI, and open that address (not `localhost`).
