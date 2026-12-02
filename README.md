# EcoLife – website + installable app (PWA)

## Install it
- Android (Chrome): menu ⋮ → "Install app" / "Add to Home screen"
  (or use the "Install the EcoLife app" button in the footer).
- iPhone (Safari): Share button → "Add to Home Screen".
- Desktop (Chrome/Edge): install icon at the right of the address bar.

## Files added for the app
- manifest.json   app name, colours, icons, shortcuts
- sw.js           service worker (offline support). Change VERSION in it to make every device refresh its cache.
- icons/          app icons. Replace icon-192.png, icon-512.png, icon-maskable-512.png and
                  apple-touch-icon.png with your own logo (keep the sizes: 192, 512, 512, 180).
                  For icon-maskable keep the logo inside the centre 60% of the image.
