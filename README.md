<div align="center">

<a href="https://blackpirat888.github.io/SafePacket/">
  <img src="./readme-assets/hero.svg" alt="SafePacket v1.0 by Colibri Labs" width="100%">
</a>

<br><br>

<a href="https://blackpirat888.github.io/SafePacket/"><img src="./readme-assets/btn-web.svg" alt="Open SafePacket Web" height="50"></a>&nbsp;&nbsp;<a href="https://blackpirat888.github.io/SafePacket/ru/"><img src="./readme-assets/btn-ru.svg" alt="Открыть на русском" height="50"></a>&nbsp;&nbsp;<a href="https://blackpirat888.github.io/"><img src="./readme-assets/btn-hub.svg" alt="All Apps · Colibri Labs" height="50"></a>

<img src="./readme-assets/btn-android-soon.svg" alt="Google Play — In Development" height="48">&nbsp;&nbsp;<img src="./readme-assets/btn-ios-soon.svg" alt="App Store — In Development" height="48">&nbsp;&nbsp;<a href="https://blackpirat888.github.io/SafePacket/legal/"><img src="./readme-assets/btn-legal.svg" alt="Privacy & Terms" height="48"></a>

<br><br>

**7 Languages Live in Browser:**
[**English**](https://blackpirat888.github.io/SafePacket/) · [**Русский**](https://blackpirat888.github.io/SafePacket/ru/) · [**Deutsch**](https://blackpirat888.github.io/SafePacket/de/) · [**Español**](https://blackpirat888.github.io/SafePacket/es/) · [**日本語**](https://blackpirat888.github.io/SafePacket/ja/) · [**한국어**](https://blackpirat888.github.io/SafePacket/ko/) · [**繁體中文**](https://blackpirat888.github.io/SafePacket/zh/)

</div>


## Visual Workflow / Как работает SafePacket

<div align="center">
  <img src="./readme-assets/screens.svg" alt="SafePacket 3-Step Workflow" width="100%">
</div>

**SafePacket** is an offline-first document hygiene studio by [**Colibri Labs**](https://blackpirat888.github.io/) for applicants, freelancers, and everyday users who share PDFs, CVs, and identity document copies online. After the static page loads, strict Content Security Policy rules (`connect-src 'none'`) and locked Web Workers (`fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `importScripts` disabled) ensure your files never leave your device.

**SafePacket** — локальный инструмент цифровой гигиены документов от [**Colibri Labs**](https://blackpirat888.github.io/ru/). После открытия статической страницы все проверки PDF, сборка чистого резюме и наложение масок на копии удостоверений выполняются исключительно внутри вашего браузера (`connect-src 'none'`), без серверов, аккаунтов и аналитики.


## Key Capabilities / Основные возможности

| Module / Модуль | What It Does (EN) | Что делает (RU) |
| :--- | :--- | :--- |
| **1. PDF Trap Inspector & Cleaner** | Independent raw-stream scanner (`<= 20 MiB`, `<= 50` pages, `64 MiB` Flate bomb guard) detects `/Info`, `XMP`, JPEG `EXIF/APP13`, `/JavaScript`, `/AcroForm`, micro-font & `CropBox` hidden text, distinguishes scan `OCR` layers, and rebuilds a flat metadata-free PDF. | Независимый сканер потоков PDF находит метаданные `/Info`, `XMP`, `EXIF`, скрипты, формы, микрошрифты и текст за пределами `CropBox`, показывает реальный порядок чтения и собирает чистую копию без свойств файла. |
| **2. Clean 7-Language CV & Packet** | Generates clean `A4` / `US Letter` PDFs with subsetted Latin, Cyrillic, Japanese, Korean, and Traditional Chinese fonts (`hb-subset.wasm`), fits multi-photo packets strictly under `< 1 / 2 / 2.5 MB`, and exports `AES-256-GCM` `.spprofile` backups. | Собирает чистое текстовое резюме (`A4` / `US Letter`) на 7 языках с подмножеством CJK-шрифтов, упаковывает пакет «Резюме + до 4 фото» строго под лимит портала и сохраняет шифрованный профиль `.spprofile`. |
| **3. OneCopy ID Watermark & Redaction** | 4-corner perspective alignment (`ID-1` / `ID-3`), `16×16` JPEG MCU-snapped solid black masks with RGB pixel read-back verification (`<= 18` JPEG, `0` PNG), diagonal recipient/purpose/expiry watermark, and post-mask QR/PDF417 barcode re-scan. | Выравнивание перспективы по 4 углам, необратимые чёрные маски с выравниванием по блокам `16×16` MCU, диагональный водяной знак с получателем, целью, кодом и сроком действия + повторная проверка на остаточные QR/штрихкоды. |
| **4. Job Listing Scam & Keyword Check** | Offline 7-language check for advance-fee, reshipping, and upfront-ID red flags linked to official consumer-protection advisories, plus missing CV keyword diff. | Локальная проверка текста вакансии на признаки предоплаты и раннего сбора паспортов со ссылками на официальные памятки регуляторов, плюс сверка ключевых навыков с вашим резюме. |


## Mobile Apps (Android & iOS) / Мобильные приложения

Native offline-first **SafePacket** apps for **Android** (`Google Play`) and **iOS** (`App Store`) are currently **in active pre-release QA & store preparation**:

- **Android (`API 28–36`, 16 KB page-aligned native libraries):** `FLAG_SECURE` screenshot protection, `AndroidKeyStore` hardware key wrapping, `SQLCipher` local encrypted vault & sharing ledger, `PDFBox`, and `ZXing` multi-scale barcode detection.
- **iOS (`iOS 15.0+`):** `Keychain` (`WhenUnlockedThisDeviceOnly`) + `FileProtectionType.complete` + `SQLCipher` vault, privacy app-switcher shield, `PDFKit`, and Apple `Vision` barcode verification.
- **Cross-Platform `.spprofile` Compatibility:** Encrypted CV profiles (`SPP1`, `PBKDF2-HMAC-SHA512` 220,000 iterations + `AES-256-GCM`) are 100% interchangeable between SafePacket Web and SafePacket Mobile.


## Privacy Policy & Terms of Use / Конфиденциальность и условия

Full standalone legal page: [**https://blackpirat888.github.io/SafePacket/legal/**](https://blackpirat888.github.io/SafePacket/legal/) · Third-party open-source notices: [**NOTICE.txt**](./NOTICE.txt)

### Privacy & Terms (EN)
- **Local Processing:** When loading the static web page, GitHub Pages may receive standard HTTP request metadata (such as IP address). Once loaded, all PDFs, photos, CV drafts, and verification checks run locally in your browser under `connect-src 'none'`. SafePacket uses zero analytics, zero cookies, zero trackers, and zero accounts. Closing the browser tab clears the in-memory session.
- **User Responsibility & Scope:** Only process documents you are authorised to handle. SafePacket checks selected technical properties and assists with manual redaction; it does not provide legal advice and cannot guarantee confidentiality, regulatory compliance, or hiring outcomes. Text beneath vector shapes or unmasked regions may remain readable — always visually inspect every page, mask, and text layer before sharing. Keep original files and passwords safe; encrypted `.spprofile` files have no password recovery.

### Конфиденциальность и условия (RU)
- **Локальная обработка:** При загрузке статической страницы хостинг (GitHub Pages) получает стандартные технические метаданные HTTP-запроса (включая IP-адрес). После загрузки страницы все PDF-файлы, фотографии, тексты резюме и маски обрабатываются исключительно локально в вашем браузере при `connect-src 'none'`. Сайт не использует аналитику, cookies, трекеры и аккаунты. Закрытие вкладки очищает оперативную сессию.
- **Ограничения и ответственность:** Обрабатывайте только те документы, на работу с которыми у вас есть право. Инструмент проверяет отдельные технические свойства файлов и помогает накладывать ручные маски, но не является юридической консультацией и не гарантирует конфиденциальность или прохождение отбора. Обязательно проверяйте каждую страницу, маску и текстовый слой глазами перед отправкой. Храните оригиналы и пароли: восстановление пароля для файлов `.spprofile` невозможно.


<div align="center">
  <sub>Built with care by <a href="https://blackpirat888.github.io/"><b>Colibri Labs</b></a> · <a href="https://blackpirat888.github.io/">All Apps / Все приложения ↗</a></sub>
</div>
