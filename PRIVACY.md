# Privacy Policy for SaveVideo

**Last updated:** November 21, 2026

SaveVideo ("we", "our", or "the extension") is committed to protecting your privacy. This Privacy Policy explains our practices regarding data collection and usage.

## 1. Single Purpose
SaveVideo has a single, well-defined purpose: to detect and allow users to download public media and video streams (including MP4, WebM, HLS, DASH, and audio conversion to MP3) from web pages the user explicitly visits.

## 2. No Data Collection or Transmission
- **We do not collect any personal data.**
- **We do not track your browsing history.**
- **We do not sell, rent, or monetize your data.**
- **We do not transmit your media, downloads, or browsing activity to any external server.**

All network monitoring (`webRequest`, `declarativeNetRequest`) is performed strictly **locally on your device** within the Chrome browser sandbox to identify media files and apply required stream headers (e.g., Referer) directly between your browser and the content provider.

## 3. Permissions Usage
- `tabs`, `activeTab`: Used solely to detect media requests associated with the currently open tab.
- `downloads`: Used solely to save media files to your computer when you click the Download button.
- `storage`: Used solely to store your local settings (e.g., minimum file size filter, default format) and optional local download history on your device.
- `declarativeNetRequest`: Used locally to maintain necessary media headers (such as Referer) so public video streams play and download properly.
- `offscreen`: Used to process and concatenate HLS stream fragments and transcode audio to MP3 entirely offline within your browser.
- `notifications`: Used solely to inform you when a media download has finished (can be disabled in settings).
- `contextMenus`: Used to provide quick shortcut access to download options from the right-click menu.

## 4. Third-Party Services
SaveVideo does not integrate with any analytics services, advertising networks, or third-party trackers.

## 5. Chrome Web Store Compliance & YouTube Policy
SaveVideo complies fully with the Chrome Web Store Developer Program Policies. In compliance with Google and Chrome Web Store policies, downloading videos from YouTube is not supported.

## 6. Contact & Source Code
If you have any questions about this Privacy Policy, you can open an issue on our official GitHub repository:
https://github.com/cadenbec/savevideo
