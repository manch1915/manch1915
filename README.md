<a href="https://narcisbin.com/en"><img src="./header.webp" width="100%" alt="Levon Oganesian, full-stack developer. Telegram bots and Mini Apps, marketplaces with payments, LLM features."></a>

Full-stack developer in Yerevan, working remotely. Six years of Laravel, Vue and React, plus a lot of Python lately.

Most of my recent work is Telegram bots and Mini Apps with TON payments, marketplaces with Stripe and PayPal, and LLM features that people use after the demo is over. I usually take a project from the database schema to deploy.

[narcisbin.com](https://narcisbin.com/en) · [Telegram](https://t.me/narcisbin) · [LinkedIn](https://www.linkedin.com/in/levon-oganesian-00858821b/) · [PeoplePerHour](https://www.peopleperhour.com/freelancer/technology-programming/levon-oganesian-full-stack-web-developer-ai-zxnazyzz)

## My own products

Each one has open code and a live demo you can click through.

| Project | What it does | Stack | Demo |
|---|---|---|---|
| [Relay](https://github.com/manch1915/site-ai-assistant) | AI chat for a website. Answers from the company's pages and PDFs, says so when it has no answer and hands the chat to a manager in Telegram. | FastAPI, pgvector, Next.js | [demo](https://relay.narcisbin.com/demo/) |
| [Booking Bot](https://github.com/manch1915/tg-booking-bot) | Salon booking inside Telegram: bot, Mini App and a web admin. Deposits in Stars or by card. PostgreSQL rules out double bookings. | aiogram 3, FastAPI, Vue 3 | [demo](https://booking.narcisbin.com) |
| [TON Checkout](https://github.com/manch1915/ton-checkout) | Non-custodial payments in Gram, USDT on TON and Telegram Stars. The server holds no private keys and sends the merchant a signed webhook. | FastAPI, React, TON Connect | [demo](https://checkout.narcisbin.com) |
| [Claim & Gate](https://github.com/manch1915/multichain-claim-gate) | Airdrop claims and token gating on EVM and Solana testnets. Claims are gasless through an ERC-4337 paymaster. | Solidity, Anchor, Next.js | [demo](https://claim.narcisbin.com) |
| [Invoice Extractor](https://github.com/manch1915/invoice-extractor) | Reads invoices and receipts from PDFs, scans and phone photos, checks totals, VAT and duplicates, exports to Excel, 1C, Google Sheets and Xero. | Laravel, Vue 3, FastAPI, Tesseract | [demo](https://invoices.narcisbin.com) |
| [Shop Sync](https://github.com/manch1915/shop-accounting-sync) | Sends WooCommerce and Shopify orders to MoySklad or Xero and brings stock and prices back. Failed jobs retry on their own. | TypeScript, BullMQ, PostgreSQL | [demo](https://sync.narcisbin.com) |
| [Supplier Sync](https://github.com/manch1915/woo-supplier-sync) | WooCommerce plugin that keeps the catalog in step with several suppliers: YML, XML, CSV, Excel, JSON APIs. A dry run shows every change first. | PHP, WordPress, React | [demo](https://supplier-sync.narcisbin.com) |
| [Local Landings](https://github.com/manch1915/local-landings) | Three landing pages for local businesses. Leads go to Telegram and a CRM. About 3 KB of JavaScript per page. | Astro, Tailwind, Node.js | [demo](https://remont.narcisbin.com) |

Smaller things: [Vestige Bot](https://github.com/manch1915/vestige-bot) keeps deleted, edited and view-once messages for Telegram Business accounts, and [Grabby](https://github.com/manch1915/grabby-bot) saves videos from TikTok, Instagram and other sites.

## Client work

Most of it lives in private repos, so here is the short version.

- **ArmadaBoost**, a game-boosting marketplace with about 100k monthly users, rated 4.8 on Trustpilot from almost 5,000 reviews. I moved checkout to Stripe PaymentIntents, added Apple Pay and Google Pay, PayPal invoices through the API and a public API with scoped keys.
- **Nox Market** at Yavvi.ai, a marketplace for in-game items on Laravel 12 and Nuxt 4. Elasticsearch search, Reverb notifications, Stripe Connect payouts.
- **Telegram Mini App games** for about 50k users: wheel of fortune, crash and case openings in real time, paid through TON Connect, Telegram Gifts and Crypto Pay.
- **A vehicle rental platform in the UK**: payments, deposits and bookings covered by 485 API tests. The release passed an external audit.

## Stack

- Backend: PHP 8, Laravel, Python, FastAPI, Node.js
- Frontend: TypeScript, Vue 3, Nuxt, React, Next.js, Tailwind
- Data: PostgreSQL, MySQL, Redis, Elasticsearch, pgvector
- Telegram and Web3: Bot API, Mini Apps, TON Connect, Crypto Pay, Solidity
- Ops: Docker, GitHub Actions, GitLab CI, Nginx, Linux

Got a project? Message me on [Telegram](https://t.me/narcisbin). I usually reply within a couple of hours.
