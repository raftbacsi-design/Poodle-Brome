\# Poodle Brome — Ur Privacy's Best Friend



\*\*Poodle Brome\*\* is a 100% open-source (MIT License), privacy-first web browser built for \*\*Windows, Linux, macOS, and Android\*\*. Designed with zero telemetry, no advertisements, and built-in tracking protection, it puts you back in control of your browsing experience.



\* \*\*Website \& Privacy Policy:\*\* \[poodleprivacy.iamraft.eu](https://poodleprivacy.iamraft.eu)

\* \*\*Latest Downloads:\*\* \[GitHub Releases](https://github.com/raftbacsi-design/Poodle-Brome/releases/tag/v1.0.0)



\---



\## Key Features



\* \*\*Privacy by Default:\*\* Browsing data, cookies, and cache are automatically wiped on exit unless persistent mode is explicitly enabled.

\* \*\*Built-in Shields:\*\* Automatic HTTPS upgrades, tracker blocking (with custom blocklists/allowlists), third-party cookie blocking, Global Privacy Control (GPC) / Do Not Track (DNT) headers, and fingerprint hardening.

\* \*\*One-Click "New Identity":\*\* Instantly clear all storage, cache, auth sessions, and DNS cache with a single shortcut or menu click.

\* \*\*Portable Mode:\*\* Place a `portable.txt` file next to the desktop executable to keep all settings and bookmarks inside a local `PoodleBromeData` folder.

\* \*\*Full Browser Toolkit:\*\* Tab management, HTML bookmark import/export (compatible with Chrome, Brave, Opera, and Firefox), find in page, save complete web pages (HTML/MHTML), export to PDF, and customizable keyboard shortcuts.

\* \*\*Multi-Language Interface:\*\* Supports \*\*English, Magyar (Hungarian), Deutsch (German), Español (Spanish), and Français (French)\*\*.

\* \*\*Network Privacy (Desktop):\*\* Built-in DNS-over-HTTPS (DoH), custom proxy support, and WebRTC IP leak protection.



\---



\## Installation (Prebuilt Packages)



Download the latest installers directly from the \[\*\*Releases\*\*](https://github.com/raftbacsi-design/Poodle-Brome/releases/tag/v1.0.0) page:



\* \*\*Windows:\*\* Run `PoodleBrome-Setup.exe` (or extract the portable `.zip` archive). No additional runtime required.

\* \*\*Linux:\*\* Make `PoodleBrome-1.0.0-linux.AppImage` executable (`chmod +x`) and run it, or extract the `.tar.gz` archive.

\* \*\*Android:\*\* Install `PoodleBrome.apk` (requires Android 7.0+ and enabling \*"Install unknown apps"\*).

\* \*\*macOS:\*\* Build from source using `npm run dist:mac`.



\---



\## Build from Source



\### Desktop (Electron + Node.js)

```bash

\# Install dependencies

npm install



\# Run in development mode

npm start



\# Run automated self-tests

npm run selftest



\# Package for your current OS

npm run dist

```



\### Android (Native Java + Android System WebView)

The Android client shares its UI pages, settings schema, translations, and tracker blocklists with the desktop version:

```bash

bash android/build.sh

```

\*(Note: By default, the build script signs the APK with a temporary key. Set the `KEYSTORE` and `KS\_PASS` environment variables to sign builds with your persistent release keystore.)\*



\---



\## Privacy \& Transparency



Poodle Brome operates \*\*zero external telemetry or analytics servers\*\*. All settings, bookmarks, and optional authentication tokens remain strictly on your local device. Read the full \[Privacy Policy](https://iamraft.eu) for more details.



\---



\## License



Copyright \&copy; 2026 \*\*Raft\_bacsi\*\*.  

Licensed under the \*\*MIT License\*\* — see the \[LICENSE](LICENSE) file for details.



