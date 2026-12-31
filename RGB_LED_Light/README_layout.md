# Repository layout (draft)

Devices (small, read first, cached on the phone)
  index.json                 brands + certified devices (names, profile path, sha256 of the profile)
  brands/<brand>.png         brand logo, 256x256 PNG, under 30 KB
  devices/<id>.png           optional device picture, same limits

Profiles (only JSON, one file per device kind and revision)
  RGB_LED_Light/SYLVANIA/A19.json

Rules
- Never overwrite a logo under the same name with new content: add a new file name (sylvania-2.png)
  and point index.json at it, or change logo_sha256. The phone keeps a logo by its sha256, so an
  unchanged logo is downloaded once and never again.
- Publish with a release tag (v1, v2 ...) and let the app read the tag, not main.
- Optional: enable GitHub Pages on Devices; its CDN serves the same files faster with proper caching.
