NEXUS V1.0 — iPhone PWA prototype

Files:
- index.html: responsive command-center interface
- manifest.webmanifest: installable PWA metadata
- sw.js: basic offline caching
- icon-192.png / icon-512.png: app icons

Important:
A PWA must be served from an HTTPS website (or localhost) before iPhone can install it.
This ZIP is a ready-to-deploy static site. Upload the contents (not the ZIP itself) to a static host such as GitHub Pages or Netlify.
Then open the HTTPS URL in Safari > Share > Add to Home Screen.
Some destinations may open in Safari rather than the native app depending on iOS/provider link handling.
