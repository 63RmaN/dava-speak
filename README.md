# DAVA Speak — installable Progressive Web App

This folder is the complete static PWA package. It is designed for free hosting on GitHub Pages.

## Included files

- `index.html` — DAVA Speak application (based on the supplied original).
- `manifest.webmanifest` — app name, icon, colors, install behavior and scope.
- `service-worker.js` — caches the app shell for offline use.
- `icons/` — application icons in the sizes used by browsers and home screens.

## What works offline

After the first successful visit while connected, the service worker caches the app shell. The following functions are local and can work offline:

- Opening the app and viewing the default or previously saved phrases.
- Adding, editing and deleting phrases and categories.
- Selecting languages and speaker gender.
- Speaking phrases, provided the device/browser has a suitable speech voice available offline.
- Importing and exporting phrase JSON files, subject to browser/device file support.

Internet is still required for automatic translation, Claude requests, and remote AI services. Download the desired device speech voices before relying on DAVA Speak without internet. Browser speech voices are supplied by the operating system/browser; the app cannot guarantee that every language has an offline voice.

## Publish free with GitHub Pages

1. Create or sign in to a GitHub account at https://github.com/.
2. Create a **new public repository**. A suggested name is `dava-speak`.
3. On the repository page, choose **Add file → Upload files**.
4. Open the `DAVA_Speak_PWA` folder on your computer and upload its contents (not the outer folder itself). `index.html` must be at the repository's top level.
5. Commit the uploaded files to the `main` branch.
6. In the repository, open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch **main** and folder **/(root)**, then save.
9. Wait for GitHub Pages to finish publishing. The site address will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/dava-speak/`
10. Open that HTTPS address on a phone or tablet and test it.

GitHub may take a few minutes to publish the first time. Do not share the URL until you have opened it and confirmed that it works.

## Install on devices

### Android
1. Open the HTTPS site in Chrome.
2. Open the browser menu.
3. Choose **Install app** or **Add to Home screen** (wording varies).
4. Confirm. Open DAVA Speak from the new home-screen icon.

### iPhone or iPad
1. Open the HTTPS site in Safari.
2. Tap the **Share** icon.
3. Choose **Add to Home Screen**.
4. If offered, enable **Open as Web App**, then tap **Add**.
5. Launch DAVA Speak from the home screen.

### Windows / macOS / Chromebook
Open the site in a supported browser and look for **Install app** in the address bar or browser menu. Availability and wording vary by browser and operating system.

## Test offline before relying on it

1. Visit the published site while online and wait for it to finish loading.
2. Open DAVA Speak once and allow the service worker to install.
3. Close the tab/app.
4. Turn on airplane mode or disconnect Wi-Fi.
5. Reopen DAVA Speak from its home-screen icon.
6. Test several phrases, editing, and export/import.
7. Confirm that the device has offline speech voices for every language you need.

The first visit and initial cache download require a connection. If the site is updated later, the service worker will fetch the newer app shell when it can connect again.

## Privacy and security notes

- Phrase data, selected language, speaker preference and usage counts are stored in the user's browser storage on that device. They are not synchronized between devices. Clearing browser/site data can erase them. Use Export regularly as a backup.
- Moving from the original `file://` HTML file to the hosted HTTPS website creates a different browser storage origin. Export phrases from the old version first, then import them into the hosted version.
- The Claude API key is now kept in memory only for the current page session and is not saved in localStorage. It is sent directly to Anthropic when the user requests AI phrase suggestions. A static website cannot conceal a key from the person using the browser or from browser developer tools/network inspection. Users should enter only their own key with a low spending limit. Never publish a shared key.
- The app removes a previously stored Claude key from the old settings record when the updated app starts.
- AI phrase generation sends the selected provider the prompt context described in the app: category names, frequently used phrases, and existing English phrases. Do not include confidential or identifying information in that content.
- The Ollama option is intended for a trusted local network. An HTTPS-hosted website may be blocked by browsers from calling a plain HTTP Ollama endpoint (mixed-content protection). Use a properly secured HTTPS endpoint or run the app locally; do not expose Ollama directly to the public internet.
- GitHub Pages hosts the static app; it does not provide a private server for API keys or user phrase synchronization.

## Important limitations

This is a browser-based PWA, not a native Android/iOS application. Browser speech synthesis and offline voice availability vary by device, OS version, browser and installed voices. Test on the actual devices before depending on it for essential communication.
