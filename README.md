<div align="center">

# Igor Zatochniy

### SEO Automation Engineer · Go Developer

**Technical SEO · AI Search · Go · Web Crawling · Search Console · GA4 · PostgreSQL**

<p>
  <a href="https://igor-zatochniy.github.io/portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-00ADD8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio">
  </a>
  <a href="https://t.me/zatochniy">
    <img src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="mailto:igor.zatochniy@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

</div>

---

## Про мене

Маю 10 років досвіду в цифровому маркетингу та SEO. Розробляю на Go інструменти, які допомагають SEO-командам знаходити технічні проблеми, визначати пріоритети й перевіряти зміни перед релізом.

## Що виправити насамперед?

У демомагазині на одній із 500 сторінок помилково додали `noindex`. За часткою сторінок ця проблема посідає [10-те місце](https://igor-zatochniy.github.io/portfolio/seo-revenue-tracker/fixes-by-pages.html). Якщо врахувати дохід сторінок, вона виходить [на перше місце](https://igor-zatochniy.github.io/portfolio/seo-revenue-tracker/fixes.html).

**SEO Auditor** знаходить проблему, а **SEO Revenue Tracker** зіставляє результати аудиту з даними Search Console та GA4. Так команда бачить, які сторінки варто перевірити першими.

## SEO та e-commerce

| Проєкт | Що робить | Engineering Highlights | Proof |
|---|---|---|---|
| **SEO Auditor** | Виконує 51 технічну перевірку, складає план виправлень і [PDF-звіт для клієнта](https://github.com/igor-zatochniy/seo-auditor/blob/main/docs/sample-report.pdf). Показує [AI-видимість](https://igor-zatochniy.github.io/portfolio/seo-auditor/#ai): які боти ChatGPT, Perplexity, Claude та Google можуть читати сайт і яка сторінка відповідає на запит. | Bounded worker pool · PostgreSQL leases/fencing · per-host rate limiting · SSRF protection | [Windows Release](https://github.com/igor-zatochniy/seo-auditor/releases/latest) · [Демо](https://igor-zatochniy.github.io/portfolio/seo-auditor/) · [GitHub](https://github.com/igor-zatochniy/seo-auditor) |
| **SEO Revenue Tracker** | Показує дохід з органічного пошуку для кожної сторінки та визначає пріоритет виправлень. | Search Console API · GA4 Data API · OAuth 2.0 · PostgreSQL · CRM CSV import | [Демо](https://igor-zatochniy.github.io/portfolio/seo-revenue-tracker/) · [Windows Release](https://github.com/igor-zatochniy/seo-revenue-tracker/releases/latest) · [GitHub](https://github.com/igor-zatochniy/seo-revenue-tracker) |
| **SEO Release Guard** | Порівнює preview і production. Може заблокувати реліз через помилку в canonical або правилах індексації. | Go CLI · YAML rules · GitHub Actions · per-URL HTML report | [Звіт](https://github.com/igor-zatochniy/seo-release-guard/blob/main/docs/report.png) · [GitHub](https://github.com/igor-zatochniy/seo-release-guard) |
| **E-commerce Feed Auditor** | Звіряє товарний фід із сайтом. Перевіряє, чи збігається варіант товару, перш ніж порівнювати ціни. | CSV/XML parsing · SKU/GTIN matching · JSON-LD Offers | [Демо](https://igor-zatochniy.github.io/ecom-feed-auditor/) · [GitHub](https://github.com/igor-zatochniy/ecom-feed-auditor) |

[SEO Auditor у Telegram](https://t.me/seoauditor_ua_bot?start=github) сповіщає, якщо на головній сторінці з’явився `noindex` або `robots.txt` заблокував доступ до неї для Google. [Код бота](https://github.com/igor-zatochniy/seo-auditor-telegram-bot)

## Інші проєкти на Go

| Проєкт | Що робить | Engineering Highlights | Proof |
|---|---|---|---|
| **CryptoPulse Telegram Bot** | Telegram-бот для відстеження цін на криптовалюти й надсилання персональних сповіщень | Durable Telegram inbox · transactional reply outbox · leased/fenced delivery · graceful shutdown | [Live Bot](https://t.me/btc_eth_usdt_bot) · [Runbook](https://github.com/igor-zatochniy/cryptopulse-telegram-bot/blob/main/docs/operations.md) · [Repository](https://github.com/igor-zatochniy/cryptopulse-telegram-bot) |
| **Site Checker** | Щохвилини перевіряє сайти, пише в Telegram про збої та 1-го числа складає PDF-звіт для клієнта: що зроблено, оцінка до і після, збої та наступні кроки. Звіт входить у [щомісячну підтримку сайту](https://igor-zatochniy.github.io/portfolio/site-support/). | PostgreSQL job leases/fencing · RabbitMQ confirms/DLQ/retries · transactional alert outbox · Kubernetes manifests with optional KEDA worker scaling | [Приклад звіту](https://igor-zatochniy.github.io/site-checker/example-report-uk.pdf) · [Сторінка проєкту](https://igor-zatochniy.github.io/site-checker/) · [API](https://igor-zatochniy.github.io/site-checker/api/) · [GitHub](https://github.com/igor-zatochniy/site-checker) |
| **Folio** | Читає книжки й статті вголос у Windows, підсвічує поточне речення та запам’ятовує, де ви зупинилися. | Streaming UTF-8 chunking · token-protected loopback REST/SSE API · coverage-guided fuzzing · validated progress recovery | [Windows Release](https://github.com/igor-zatochniy/tts-reader/releases/latest) · [API](https://github.com/igor-zatochniy/tts-reader#local-rest-api) · [Fuzz Tests](https://github.com/igor-zatochniy/tts-reader#fuzzing) · [GitHub](https://github.com/igor-zatochniy/tts-reader) |

## Ключові навички

**Technical SEO:** `Crawling` · `HTTP & Redirects` · `Canonical` · `robots.txt` · `XML Sitemaps` · `Metadata` · `Internal Link Analysis` · `Structured Data`

**AI Search (GEO):** `AI Crawler Access` · `Query-to-Page Mapping` · `Content Gaps` · `Citation Tracking` · `AI Bot Log Analysis`

**SEO Automation:** `HTML Parsing` · `Search Console API` · `GA4 Data API` · `Scheduled Jobs` · `HTML/CSV Reports`

**Backend:** `Go` · `net/http` · `REST APIs` · `context.Context` · `Concurrency` · `PostgreSQL` · `SQL`

**Reliability & Quality:** `Unit Testing` · `Integration Testing` · `Race Detector` · `Error Handling` · `Structured Logging` · `Graceful Shutdown`

## Технології

**Applied in Projects:** `Docker` · `RabbitMQ` · `Kubernetes` · `KEDA` · `Prometheus` · `OpenAPI` · `Testcontainers` · `GitHub Actions`

**Tools:** `Git` · `Linux` · `CLI`

## Контакти

- Portfolio: [igor-zatochniy.github.io/portfolio](https://igor-zatochniy.github.io/portfolio/)
- Telegram: [@zatochniy](https://t.me/zatochniy)
- Email: [igor.zatochniy@gmail.com](mailto:igor.zatochniy@gmail.com)

---

<div align="center">

Шукаю віддалену роботу як **SEO Automation Engineer** або **Go Developer** у команді, що створює інструменти для SEO та аналітики.

</div>
