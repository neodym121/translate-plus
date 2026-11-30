<h3 align="left"><img src="extension/icons/logo.svg" width="48" height="48" alt="Translate+ logo" align="absmiddle" /> Translate+</h3>

<p align="left">
  <a href="https://github.com/neodym121/translate-plus"><img src="https://img.shields.io/badge/chromium-manifest%20v3-blue?logo=googlechrome" alt="chromium" /></a>
  <a href="https://github.com/neodym121/translate-plus/blob/main/LICENSE"><img src="https://img.shields.io/github/license/neodym121/translate-plus" alt="license" /></a>
</p>

<p align="left">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

Translate+ is a browser translator extension. Select text on any page and get the translation right away, from Google, Bing or an AI model (Groq, Gemini, Polza). It works in Chromium-based browsers.

## Features

### Translating

- **Translate a selection.** Select text and a small logo appears at its end; click it, or the extension's toolbar button, and the window opens with the text already translated.
- **Translate in place.** Hold Shift and click the logo: the translation replaces the selected text right on the page. Paragraphs, list items and table cells keep their places; links and bold text inside a translated paragraph become plain text.
- **Plain translator.** Type or paste text into the window and the translation appears a moment later.

### Providers

- **Five providers:** Google and Bing need no key; Groq, Gemini and Polza use your own API key and let you pick any model that takes and returns text.
- **Privacy.** API keys are stored only in this browser's `chrome.storage.local` and are sent only to the chosen provider. Text goes only to the provider you picked.

## Installation

1. Download **`translate-plus-chromium.zip`** from the [latest release](https://github.com/neodym121/translate-plus/releases/latest) and unzip it. Keep the `translate-plus-chromium` folder somewhere permanent: the browser loads the extension from it.
2. Open the extensions page: `chrome://extensions` in Chrome, `edge://extensions` in Edge, `brave://extensions` in Brave, `opera://extensions` in Opera, `vivaldi://extensions` in Vivaldi.
3. Turn on **Developer mode**
4. Click **Load unpacked** and choose the `translate-plus-chromium` folder

**Updating:** download the new release, replace the contents of the folder, and press the reload button (↻) on the extension's card.

## Translation providers

| Provider | Key                                           | Notes                                                                             |
| -------- | --------------------------------------------- | --------------------------------------------------------------------------------- |
| Google   | not needed                                    | Google Translate's public endpoint                                                |
| Bing     | not needed                                    | Bing's web translator; long text is split into 1000-character parts automatically |
| Groq     | [needed](https://console.groq.com/keys)       | fast open models (gpt-oss, Qwen…)                                                 |
| Gemini   | [needed](https://aistudio.google.com/apikey)  | Gemini and Gemma models                                                           |
| Polza    | [needed](https://polza.ai/dashboard/api-keys) | 300+ text models from every developer in one service                              |

## Development

The extension is plain JavaScript with no build step: `extension/` is the extension itself, loaded unpacked as is.

```bash
node --test tests/lib.test.mjs          # text splitting and the providers against a mock server
LIVE=1 node --test tests/lib.test.mjs   # plus real requests to Google and Bing
node tests/dev-server.mjs               # the window in an ordinary tab: http://localhost:5173/popup/popup.html
                                        # the selection icon and in-place translation: http://localhost:5173/__page
node tools/make-icons.mjs               # rebuild extension/icons/icon*.png from the logo geometry
```

Fonts: [Inter](https://rsms.me/inter/) and [Source Serif 4](https://github.com/adobe-fonts/source-serif), SIL Open Font License (`extension/popup/fonts/`).

AI tools were used in the development of this software.

## Screenshot

<p align="left">
  <img src="assets/screenshot-en.png" width="720" alt="Translate+ window: a translation and the settings" />
</p>

## License

[MIT](LICENSE)
