# Privacy Policy for YuLaF – YouTube Language Filter

**Effective Date:** December 18, 2026

## 1. Overview

YuLaF – YouTube Language Filter is a Chrome extension designed to filter YouTube videos and channels based on the user's selected languages.

The extension operates entirely locally on the user's device.  
**No user data is collected, stored externally, or transmitted to any server.**

---

## 2. Data Collection

YuLaF does **not** collect, process, or transmit any personal or sensitive user data.

Specifically, the extension does **not** collect:

- Personally identifiable information (name, email address, IP address, location)
- Browsing history or search queries
- YouTube account or authentication data
- Usage analytics or tracking data

---

## 3. Local Storage

YuLaF keeps its data in the browser's extension storage (`chrome.storage`), on your device.

Settings, in `chrome.storage.sync` (Chrome copies these to your other devices if Chrome sync is on):

- Your languages, whether YuLaF is on, the pages it filters, what it does when it isn't sure, and the comment filter

On this device only, in `chrome.storage.local`:

- How many videos YuLaF has hidden, and the keyboard shortcut you chose
- The IDs of the videos, channels and comments it hid, up to 10,000, so the same video is not counted twice
- The original titles of the videos it looked up, up to 5,000, each kept for 7 days, so it does not ask YouTube again
- Whether it has shown you its one-time thank-you note

In an incognito window YuLaF writes neither the IDs nor the titles to disk; they last only as long as the page.

This data:

- Stays in your browser, apart from settings copied by Chrome sync
- Is never shared with anyone
- Is removed when the extension is uninstalled; "Reset" next to the count in Settings clears the count and the IDs

---

## 4. Permissions Usage

YuLaF requests the minimum permissions required to function:

| Permission                           | Purpose                                                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `activeTab`                          | Temporarily reads video titles and channel names on the active YouTube tab for real-time language detection.                         |
| `storage`                            | Saves user preferences locally so settings persist between sessions.                                                                 |
| `tabs`                               | Reads the address of your YouTube tabs, to know which kind of YouTube page you are on and to find those tabs for the Alt+Y shortcut. |
| `host_permissions` (`*.youtube.com`) | Restricts extension operation exclusively to YouTube domains.                                                                        |

No permission is used to collect, store, or transmit personal user data.

---

## 5. Third-Party Services

YuLaF uses no third-party services.

The extension makes one kind of network request, and it goes to YouTube
itself: for each video card on the page it calls
`https://www.youtube.com/oembed` with that video's ID, to read the video's
original title rather than the translation YouTube shows for your locale.
Filtering on the translated title would report the language of your interface
instead of the language of the video.

That request carries the video's public ID and nothing else: no identifier
for you, no settings, no history. It goes to the same site whose page you are
already on, which already knows you are looking at that video.

Earlier versions also fetched the extension's own Chrome Web Store rating and
install count from Shields.io to show on the welcome page. That was removed,
along with the `img.shields.io` host permission it required, and YouTube is
now the only host the extension contacts.

**YuLaF does not use:**

- Analytics services (Google Analytics, etc.)
- Advertising services
- Remote code execution
- User tracking or profiling services

---

## 6. Language Detection

Language detection runs entirely in the browser. YuLaF ships a language model
(fastText's lid.176) inside the extension, and asks it, with Chrome's built-in
`chrome.i18n.detectLanguage` as a second opinion, what language a title is in.
Titles, channel names and comments are passed to them in memory and never leave
your device; no text is sent
anywhere, including in the oEmbed request described above, which sends only a
video ID.

---

## 7. Children's Privacy

YuLaF does not knowingly collect data from children under the age of 13.  
Since no user data is collected, the extension is safe for users of all ages.

---

## 8. Policy Updates

This privacy policy may be updated if extension functionality or legal requirements change.  
Any updates will be reflected by a revised effective date at the top of this document.

Users will be notified of significant changes through:

- Extension update notes
- Chrome Web Store listing updates

---

## 9. Contact

For questions or concerns regarding this privacy policy:

- **GitHub Issues**: https://github.com/vakkaskarakurt/YuLaF-Privacy/issues

---

## 10. Data Security

YuLaF implements security best practices:

- All language detection occurs locally, on your device
- No external servers process user data
- Settings are stored securely using Chrome's official Storage API
- Network requests go only to youtube.com, and carry only public video IDs

---

## 11. User Rights

Users have full control over their data:

- **Access**: View your settings at any time through the extension popup
- **Modify**: Change language preferences and filter settings instantly
- **Delete**: Uninstalling the extension removes all stored data
- **Opt-out**: Disable the extension at any time without data retention

---

## 12. Intellectual Property

YuLaF is proprietary software. All rights reserved.

---

**YuLaF is committed to user privacy, transparency, and local-only processing.**

**Last Updated:** December 18, 2026
