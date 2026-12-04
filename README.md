# تطبيق جولاريا (installable web app)

Static app that reads Goalaria's Blogger feed and installs to the phone home screen.

Files:
- index.html - the app (RTL Arabic, category tabs, share, offline cache)
- manifest.webmanifest - name, icons, standalone display
- sw.js - service worker (offline shell + last feed)
- icon-192.png / icon-512.png

Deploy: upload the files at the root of any static host (GitHub Pages, Netlify, Cloudflare Pages).
Must be served over HTTPS from its own path root, otherwise the service worker and install prompt do not work.

After deploy: Android Chrome shows the install button; iPhone Safari -> Share -> Add to Home Screen.
Content stays in Blogger: the app only reads https://goalaria.blogspot.com/feeds/posts/default
