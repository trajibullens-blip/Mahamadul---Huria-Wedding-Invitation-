# Engagement Invitation — Dr. Mahamadul Hassain & Dr. Huria Fatema

Static site (HTML/CSS/JS). No backend. Works on GitHub Pages.

## Edit things (all in `index.html`, `<script>` top "CONFIG")
- **Photos:** replace files in `assets/images/` keeping the same names (`hero.jpg`, `groom.jpg`, `bride.jpg`, `couple-01.jpg`, `couple-02.jpg`) and `assets/images/gallery/`. To add more gallery photos, put them in `gallery/` and add a line to `PHOTOS`.
- **Google Maps link:** change `GOOGLE_MAPS_URL`. For an embedded map, Google Maps → Share → *Embed a map* → copy the `src="..."` URL into `GOOGLE_MAPS_EMBED_URL`.
- **Music:** add a royalty-free file as `assets/music/engagement-music.mp3`. The button enables itself when the file exists. It never autoplays.
- **Event info:** edit the `EVENT` and `ADDRESS` constants (calendar, countdown) and the visible text in the HTML.

## Publish on GitHub Pages
1. Create a GitHub repository and upload everything in this folder (`index.html` must be at the root).
2. Repository → **Settings → Pages**.
3. Source: *Deploy from a branch* → branch `main`, folder `/ (root)` → Save.
4. After a minute your site is live at `https://USERNAME.github.io/REPO/`.

Fonts load from Google Fonts, so the site needs internet.
