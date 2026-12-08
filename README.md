# RuView Web Dashboard (PWA - ready for APK converters)

Files at the repo ROOT: index.html, manifest.json, sw.js, icon-192.png, icon-512.png

## 1. Publish with GitHub Pages
Repo > Settings > Pages > Source: "Deploy from a branch" > Branch: main / (root) > Save.
URL after ~1 min: https://<username>.github.io/<repo>/

## 2. Make the APK
- PWABuilder.com: paste the Pages URL > Package for stores > Android > Download (contains signed APK + key - KEEP the key).
- Or WebIntoApp / similar: paste the same URL.

## 3. Live data from your PC (optional)
The page runs in Demo mode by default. For live RuView data:
1. Run ruview_dashboard/run_dashboard.bat on your PC.
2. HTTPS pages can't use ws://. Create an HTTPS tunnel:  cloudflared tunnel --url http://localhost:8050
3. In the app: Settings > Live > paste  wss://<random>.trycloudflare.com/ws
(Quick-tunnel URLs change on every restart; anyone with the URL can view the data.)
