<h3 align="left"><img src="extension/icons/logo.svg" width="48" height="48" alt="Логотип Translate+" align="absmiddle" /> Translate+</h3>

<p align="left">
  <a href="https://github.com/neodym121/translate-plus"><img src="https://img.shields.io/badge/chromium-manifest%20v3-blue?logo=googlechrome" alt="chromium" /></a>
  <a href="https://github.com/neodym121/translate-plus/blob/main/LICENSE"><img src="https://img.shields.io/github/license/neodym121/translate-plus" alt="license" /></a>
</p>

<p align="left">
  <a href="README.md">English</a> · <b>Русский</b>
</p>

Translate+ — браузерное расширение-переводчик. Выделите текст на любой странице и сразу получите перевод от Google, Bing или ИИ-модели (Groq, Gemini, Polza). Работает в браузерах на Chromium.

## Возможности

### Перевод

- **Перевод выделенного.** Выделите текст — у его конца появится маленький логотип. Клик по нему или по кнопке расширения на панели открывает окно, текст в нём уже переведён.
- **Перевод на месте.** Зажмите Shift и кликните по логотипу — перевод встанет прямо на страницу вместо выделенного текста. Абзацы, пункты списков и ячейки таблиц остаются на своих местах; ссылки и жирный текст внутри переведённого абзаца становятся обычным текстом.
- **Обычный переводчик.** Введите или вставьте текст в окно — перевод появится через долю секунды.

### Провайдеры

- **Пять провайдеров:** Google и Bing работают без ключа; Groq, Gemini и Polza — с вашим API-ключом, модель можно выбрать любую из тех, что принимают и выдают текст.
- **Приватность.** API-ключи хранятся только в `chrome.storage.local` этого браузера и уходят только выбранному провайдеру. Текст тоже уходит только выбранному провайдеру.

## Установка

1. Скачайте **`translate-plus-chromium.zip`** из [последнего релиза](https://github.com/neodym121/translate-plus/releases/latest) и распакуйте. Папку `translate-plus-chromium` положите туда, где она останется: браузер загружает расширение прямо из неё.
2. Откройте страницу расширений: `chrome://extensions` в Chrome, `edge://extensions` в Edge, `brave://extensions` в Brave, `opera://extensions` в Opera, `vivaldi://extensions` в Vivaldi.
3. Включите **«Режим разработчика»**
4. Нажмите **«Загрузить распакованное расширение»** и выберите папку `translate-plus-chromium`

**Обновление:** скачайте новый релиз, замените содержимое папки и нажмите кнопку обновления (↻) на карточке расширения.

## Провайдеры перевода

| Провайдер | Ключ                                         | Заметки                                                                  |
| --------- | -------------------------------------------- | ------------------------------------------------------------------------ |
| Google    | не нужен                                     | публичный эндпоинт Google Translate                                      |
| Bing      | не нужен                                     | веб-переводчик Bing; длинный текст сам режется на части по 1000 символов |
| Groq      | [нужен](https://console.groq.com/keys)       | быстрые открытые модели (gpt-oss, Qwen…)                                 |
| Gemini    | [нужен](https://aistudio.google.com/apikey)  | модели Gemini и Gemma                                                    |
| Polza     | [нужен](https://polza.ai/dashboard/api-keys) | 300+ текстовых моделей всех разработчиков в одном сервисе                |

## Разработка

Расширение написано на чистом JavaScript без сборки: папка `extension/` — это и есть расширение, оно загружается распакованным как есть.

```bash
node --test tests/lib.test.mjs          # разбивка текста и провайдеры на mock-сервере
LIVE=1 node --test tests/lib.test.mjs   # плюс реальные запросы к Google и Bing
node tests/dev-server.mjs               # окно в обычной вкладке: http://localhost:5173/popup/popup.html
                                        # значок и перевод на месте: http://localhost:5173/__page
node tools/make-icons.mjs               # пересобрать extension/icons/icon*.png из геометрии логотипа
```

Шрифты: [Inter](https://rsms.me/inter/) и [Source Serif 4](https://github.com/adobe-fonts/source-serif), лицензия SIL Open Font License (`extension/popup/fonts/`).

При разработке этого программного обеспечения использовались ИИ-инструменты.

## Скриншот

<p align="left">
  <img src="assets/screenshot-ru.png" width="720" alt="Окно Translate+: перевод и настройки" />
</p>

## Лицензия

[MIT](LICENSE)
