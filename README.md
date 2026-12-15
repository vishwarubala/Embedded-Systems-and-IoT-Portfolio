# Vishwarubala R - Portfolio

Static site (HTML, CSS, JavaScript). No build step.

## Files
- `index.html`, `style.css`, `script.js`
- `assets/vishwa.jpeg` - profile photo
- `assets/esp32-hardware.jpg`, `assets/blynk-mobile-dashboard.jpg`, `assets/thingspeak-dashboard.jpg` - ESP32 project gallery
- `assets/Vishwarubala_Resume.pdf` - **add your resume PDF here with exactly this name**. Until it exists, the resume buttons hide themselves automatically.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000

## Update GitHub, then Vercel
1. Copy these files into your local clone of the portfolio repository (keep any existing `vercel.json` or other config files).
2. `git add .` then `git commit -m "Update portfolio content, photo and ESP32 gallery"` then `git push`
3. If the repo is already connected to Vercel, it redeploys automatically after the push.
