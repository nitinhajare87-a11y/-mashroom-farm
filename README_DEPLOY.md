# GitHub Pages deployment folder

Publish the **contents** of this folder as the repository Pages root. It contains only the static dashboard and its assets; it excludes ESP32 secrets and firmware.

In GitHub, open the repository that owns the URL path, then go to **Settings → Pages** and select **Deploy from a branch** with the branch that contains these files and folder **/(root)**. After deployment, the repository root must contain `index.html`, `manifest.webmanifest`, `service-worker.js`, `icon.svg`, `hajare_logo.png`, and `.nojekyll`.

The requested URL `https://nitinhajare87-a11y.github.io/-mashroom-farm/` works only if the repository name is exactly `-mashroom-farm`. If the repository is named `mashroom-farm` without the leading hyphen, its URL path must also omit that hyphen.

The dashboard needs both ESP32 IPs and the corresponding OTA credentials entered in its hidden connection settings. Open it from a local file or an HTTP origin on the farm LAN; a GitHub Pages HTTPS page may be blocked by the browser when it tries to call local ESP32 HTTP addresses (mixed-content rules).
