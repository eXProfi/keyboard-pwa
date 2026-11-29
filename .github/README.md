# Patient Keyboard

**▶ Open the online version: <https://exprofi.github.io/keyboard-pwa/>**

### Install it as an app on iPad or iPhone

1. Open the link above in **Safari** while you are online.
2. Tap the **Share** button (a square with an arrow pointing up). On iPad it
   is at the top right; on iPhone it is at the bottom.
3. Scroll down and tap **Add to Home Screen**, then tap **Add**.
4. Start the keyboard from its new **Keyboard** icon on the Home Screen. It
   opens full screen without the browser bars, like a normal app, and it
   works without the internet after the first start.

On Android or a computer, open the link in Chrome or Edge and choose
**Install app** from the browser menu.

---

A large on-screen keyboard for people who cannot use an ordinary keyboard
because of limited hand movement. You can type by tapping, with a single switch,
or hands-free: move the highlight by turning your head and press the highlighted
key with your lips, a blink or a Bluetooth button.

It runs as an installable web app (PWA) and works well on iPad and iPhone, as
well as on computers and Android devices.

## Features

- **Very large keys, one press per letter.** There is no Shift, long press or
  hidden menu. Accented and special letters have their own keys.
- **Alphabetical layout.** Letters follow the alphabet instead of QWERTY, so
  they are easy to find for people who do not touch-type.
- **Simple screen.** The typed text is at the top, with Backspace and Clear
  beside it. Below are a 0–9 number row and the letters. There are two
  Space keys, one above and one below the letters, so a space is always close
  to the highlight.
- **20 interface languages and 20 keyboard layouts.** You choose the interface
  language and the keyboard layout separately. For example, the menus can be
  in English while you type in Ukrainian.
- **Works offline.** After the first visit the whole app, including the face
  tracking model, is stored on the device.
- **Private.** There is no account, no analytics and no server. The camera
  turns on only when you press its button, and the video is processed on the
  device and is never uploaded or recorded. Settings are stored only in the
  browser on this device.

## How to control it

### Touch or mouse

Tap a key to type it.

### Arrow keys

The arrow keys of a hardware keyboard or a switch interface move the highlight
to the next key in that direction. To press the highlighted key, use one of the
press methods below, for example a bound Bluetooth button.

### Head control with the camera

1. Press **Camera** above the keyboard and allow camera access.
2. Look at the keyboard and keep your head still for a few seconds. The app
   saves this as your comfortable **neutral pose**. Press
   **Neutral head pose** any time to set it again.
3. Turn your head **right, left, up or down** to move the highlight one key.
4. Return to the neutral pose. The indicator shows when the next move is
   allowed, so the highlight never runs on by itself.
5. **Double step** (optional, in Settings): a larger turn moves the highlight
   two keys at once.

### Pressing the highlighted key

Open **Settings → Input source** and choose one method:

| Input source | How to press | Notes |
|---|---|---|
| **Lips** (default) | Pucker your lips | Opening your mouth wide deletes the last character. |
| **Blink** | Blink deliberately | Mouth gestures are turned off in this mode. |
| **Bluetooth camera button** | Press the button | Pair a Bluetooth camera shutter remote (or another key device) in the system Bluetooth settings, then press **Bind** in Settings and press the button. Head turns still move the highlight. |

### Sensitivity

**Settings → Sensitivity** has these options:

- the head-turn angle needed for one step;
- the time to return your head after a step;
- blink strictness (how fully the eyelids must close);
- separate angles for sideways and up/down double steps;
- **Invert left/right**, for when the camera image is mirrored.

**Reset** restores the defaults.

## Languages and keyboards

| Language | Native name | Letter keys | Notes |
|---|---|---:|---|
| Arabic | العربية | 38 | Right-to-left |
| Czech | Čeština | 41 | Á Č Ď É Ě Í Ň Ó Ř Š Ť Ú Ů Ý Ž |
| Dutch | Nederlands | 26 | |
| English | English | 26 | Default for new users |
| French | Français | 40 | À Â Ç É È Ê Ë Î Ï Ô Œ Ù Û Ü |
| German | Deutsch | 30 | Ä Ö Ü ß |
| Greek | Ελληνικά | 24 | |
| Hebrew | עברית | 27 | Right-to-left, final letter forms |
| Indonesian | Bahasa Indonesia | 26 | |
| Italian | Italiano | 32 | À È É Ì Ò Ù |
| Japanese | 日本語 | 49 | Hiragana. The ゛゜小 key changes the previous character (voiced marks, small kana). |
| Korean | 한국어 | 33 | Jamo keys combine into Hangul syllables automatically. |
| Polish | Polski | 35 | Ą Ć Ę Ł Ń Ó Ś Ź Ż |
| Portuguese | Português | 39 | Á À Â Ã É Ê Í Ó Ô Õ Ú Ü Ç |
| Romanian | Română | 31 | Ă Â Î Ș Ț |
| Russian | Русский | 33 | |
| Spanish | Español | 35 | Ñ Á É Í Ó Ú Ü, plus ¿ and ¡ keys |
| Swedish | Svenska | 29 | Å Ä Ö |
| Turkish | Türkçe | 29 | Ç Ğ İ Ö Ş Ü (no Q, W, X) |
| Ukrainian | Українська | 34 | Ґ Є І Ї, plus the apostrophe ’ key |

Every layout also has the 0–9 number row, Space, Backspace and Clear. Chinese
and Hindi are not included, because typing them needs more than one press per
character.

## Updates

Updates are downloaded in the background and never interrupt someone who is
typing. To get a new version, close the app completely and open it again.

## For developers

The app is plain HTML, CSS and JavaScript in [`site/`](../site), with no build
step. A push to `main` publishes it to GitHub Pages. To run it locally, serve
`site/` over `localhost`, for example `python -m http.server 8000 -d site`. The
camera and the offline cache need `localhost` or HTTPS.

Face tracking uses Google MediaPipe Face Landmarker. Its runtime and model are
included in the repository and run in the browser.

## Credits

- Author: **eXProfi**, <https://github.com/eXProfi>

Help and feedback are welcome. Please
[open an issue](https://github.com/eXProfi/keyboard-pwa/issues).

## License

This project is source-available, not open source. Noncommercial use is
allowed under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate agreement with the author. Third-party
components keep their own licenses (MediaPipe and the model use Apache 2.0).
See [`LICENSING.md`](../LICENSING.md) for details.
