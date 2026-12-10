# assets/web

This folder is intended for the battle panel's static web assets.

The demo panel keeps temporary CDN fallback URLs in its `FALLBACK_ASSETS` map. Those links are session-scoped and are not production hosting.

The available GitHub text connector cannot upload VM-local JPEG/PNG binary blobs and does not read local files for commit content. Native optimized images need an authenticated Git/CLI push after `gh` login.
