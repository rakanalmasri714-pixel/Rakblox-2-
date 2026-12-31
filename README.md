# RAKBLOX iOS port

This project wraps the supplied HTML game in a Capacitor iOS app. The game itself is kept in `www/index.html`.

## Build from GitHub

1. Upload the contents of this folder to a GitHub repository (the files inside this folder, not the folder itself).
2. Open the repository's **Actions** tab.
3. Enable GitHub Actions if prompted.
4. Select **Build unsigned iOS IPA** and choose **Run workflow** (or push to `main`).
5. When the run finishes, open its run page and download the `RAKBLOX-unsigned-IPA` artifact.

## Important

- GitHub's macOS runner performs the Xcode build; Codespaces/Linux itself cannot run Xcode.
- The workflow creates an **unsigned** IPA. It is not directly installable until signed with a valid Apple development certificate/provisioning profile or a compatible sideloading service.
- This wrapper does not convert a web game into native 3D code; it displays the existing HTML game in an iOS WebView.
- The HTML currently loads Three.js and GLTFLoader from jsDelivr, so those libraries need an internet connection unless they are bundled locally.
- Game login, networking, storage, and other server-dependent features continue to depend on the services the HTML game already uses.
- Change `appId` in `capacitor.config.json` before publishing if you control a different bundle identifier.
