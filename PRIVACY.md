# Media Enhancement browser extension — Privacy Policy

Effective date: 26 December 2026

Media Enhancement is developed and maintained by FHD81. This policy covers the Chromium extension distributed through the Chrome Web Store and Microsoft Edge Add-ons, as well as the separate ZIP for Chrome, Edge and Brave.

## What the extension does

Media Enhancement improves supported web video with local GPU processing: scaling, sharpening, frame interpolation and picture adjustments. Its single purpose is video playback enhancement. It does not require an account.

## Data handled on your device

The extension accesses the video elements and frames of web pages where it is permitted to run, including embedded players. It uses the frames, their dimensions and playback state to render enhanced video. The video frames are processed on your device; they are not recorded, uploaded or sent to the developer.

The extension uses the current tab URL or URL scheme and browser navigation events to identify pages where enhancement is available and reset temporary per-tab state. It does not create a browsing-history log. It listens for configured keyboard shortcuts to toggle enhancement and open its panel; it does not record keystrokes or their contents.

Your enhancement preferences, shortcuts, selected modes and panel settings are stored locally using browser extension storage. Temporary tab/frame state is stored in session storage and memory. The extension does not access your saved passwords, email, financial details, precise location or personal files for its operation.

## Data transmission, collection and sharing

Both store editions include the processing code and model weights in the installation package. Neither edition sends video frames, browsing activity, settings or identifiers to the developer or third parties. The extension has no analytics, advertising, tracking or external account system. The store you install it from handles installation and updates. Google and Microsoft may process information for their respective browser and store services under their own privacy policies.

The separate GitHub ZIP edition may periodically request public release metadata from the GitHub API to display a version notification. This request does not include video frames, browsing history, settings or account credentials. GitHub may receive ordinary connection information such as the requesting IP address under its own privacy policy. Neither the Chrome Web Store edition nor the Microsoft Edge Add-ons edition performs this check.

When you voluntarily visit GitHub to report an issue, the information you choose to provide there is subject to GitHub's privacy practices. Avoid including personal or confidential information in public reports.

## Permissions and control

- **activeTab**: enables the browser action to operate on the current page when you use the extension.
- **scripting**: runs the packaged local enhancement and detection code in the appropriate video frame on a permitted site.
- **storage**: remembers local preferences and temporary state; no remote synchronization is used by the extension.
- **Site access**: broad website access allows automatic detection and enhancement of videos across the web, including embedded video players. You can limit or revoke site access in your browser’s extension settings, use the extension manually where supported, or switch automatic enhancement off. The extension does not bypass copy protection or browser restrictions.

## Retention and deletion

Video frames and per-tab processing state are temporary. Preferences remain in the browser's local extension storage until changed or removed. You can remove the extension through the browser's extension manager to remove its locally stored extension data. The developer does not hold an external database of extension user data.

## Limited use

The use and transfer of information received from Google APIs adheres to the Chrome Web Store User Data Policy, including its Limited Use requirements. The extension does not sell user data or use it for advertising, creditworthiness, or unrelated purposes.

## Contact and changes

For privacy questions, contact the publisher through the project's [GitHub issue tracker](https://github.com/FHD81/media-enhancement/issues). This policy may be updated to reflect changes in functionality or data handling. The latest version will be available at this public URL.
