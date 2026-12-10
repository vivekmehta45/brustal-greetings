# Greeting website

A static site (no build step, no backend). Everything runs in the browser.

## Run locally
Open a terminal in this folder and run `python3 -m http.server 8000`, then visit http://localhost:8000
(Opening index.html directly also works, but a local server is closest to GitHub Pages.)

## Publish on GitHub Pages
1. Create a new GitHub repository and upload everything in this folder (keep `index.html` at the top level, plus the `assets` folder and the hidden `.nojekyll` file).
2. In the repository open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick **main** and the **/ (root)** folder, then Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.
5. Create a wish on the live site and use its share link. Share links work on any path because they are built from the address the site is opened on.

## What loads from the internet
- Google Fonts, Three.js (CDN, with a second CDN as backup) and the Earth textures. If Three.js cannot load, the New Year countdown shows a simple day counter instead of the 3D Earth and everything else keeps working.

## Occasion films
Each occasion has its own canvas film, then the tap-to-open letter. Earth + 365-day countdown is New Year only.
- New Year: TV room, clock, fireworks, balcony bell, street, gift
- Christmas: Santa's sleigh, rooftop and chimney, gifts by the tree, farewell, gift with letter
- Diwali: diyas, anaar lit with a sparkler, rooftop fireworks, letter opening in the sky
- Halloween: candle walk, graveyard, ghosts rising, ghost drops a letter

## Sound
All sound is generated in the browser (no audio files). Browsers need one tap to allow audio, so a "TAP ANYWHERE FOR SOUND" hint shows; the SOUND button mutes/unmutes.

## Files
`assets/newyear-frame-01..08.jpg` are the original storyboard photos, used as a fallback for the New Year film. `assets/newyear-frames.png` is the full storyboard sheet (not loaded by the site; safe to delete to keep the repo small).
