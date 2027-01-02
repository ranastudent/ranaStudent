<p align="center"><img src="assets/banner.svg" alt="Reduanul Islam, Full-Stack Developer" width="100%"></p>

# Hi, I'm Reduanul Islam 👋

**Full-Stack Developer** · Dhaka, Bangladesh · B.Sc. in CSE, Sonargaon University

**[See my portfolio](https://reduanul-islam.onrender.com)**

I build APIs where money, security and correctness matter, and I prove they work with automated tests.

---

## ⭐ Featured project: Banking Demo Project

A full-stack, multi-currency online banking platform. It is a portfolio project, not a real bank: all money is pretend.

**[Live demo](https://fintech-portfolio-demo.onrender.com)** · [Backend code](https://github.com/ranastudent/banking-platform-backend-dockerized) · [Frontend code](https://github.com/ranastudent/banking-platfrom-frontened)

**Problems it solves**

- **Double spending:** row-level locks and idempotency keys keep balances exact, even when the same transfer is sent twice at once.
- **Stolen codes and sessions:** one-time codes are tied to the exact amount and recipient, and users can sign in with phishing-resistant passkeys (WebAuthn).
- **Hidden security holes:** attack-style tests on every money API found and closed a payout route that skipped the one-time code.
- **Fraud and insider risk:** six staff roles, maker-checker approvals, risk holds, a full audit log and a machine-learning fraud model.

**Built with:** Node.js, TypeScript, Express, PostgreSQL, Prisma, Redis, React, a Python ML service and Docker, with 1,500+ automated tests.

> The demo runs on free servers that sleep when idle, so the first page can take about a minute to load.

---

## 🤖 Featured project: AI Support Agent

A customer support agent for small businesses. A business uploads its documents and adds a chat to its website with one script tag. The agent answers customers from those documents, in English or Bengali, and shows its sources.

**[Live site](https://ai-support-agent-web.onrender.com)** · **[Chat in the demo shop](https://ai-support-agent-web.onrender.com/shop.html)** · [Android app (APK)](https://ai-support-agent-web.onrender.com/download/ai-support-agent.apk) · [Backend code](https://github.com/ranastudent/ai-support-agent-backend) · [Frontend code](https://github.com/ranastudent/ai-support-agent-frontend)

<a href="https://ai-support-agent-web.onrender.com/#tour"><img src="https://raw.githubusercontent.com/ranastudent/ai-support-agent-frontend/main/public/guide.jpg" alt="Watch the two-minute guide to the AI Support Agent" width="640"></a>

**Problems it solves**

- **Made-up answers:** the code checks that every quote really stands in the documents. When there is no proof, a person takes over.
- **Data leaks between businesses:** PostgreSQL row-level security keeps the data of each business apart, even if the application code has a mistake.
- **Tricked AI:** 16 of 16 prompt injection attacks were stopped in tests on the live API.
- **Slow support:** the chat answers questions, takes cash-on-delivery orders, checks order status and opens tickets for the team.

**Measured:** 48 of 50 test questions answered correctly (AI-graded), with a median answer time of 3.6 seconds. [See the full report](https://github.com/ranastudent/ai-support-agent-backend/blob/main/eval/reports/README.md).

**Built with:** Node.js, TypeScript, Express, PostgreSQL with pgvector, Prisma, Gemini API (RAG), React and Docker, with 500+ automated tests.

> This demo also runs on a free server that sleeps when idle, so the first answer can take about a minute.

---

## 📦 Featured project: StockSathi

An inventory, POS and accounting app for small shops and pharmacies in Bangladesh. One account per shop, in Bangla or English, on a phone, a computer or as an Android app.

**[Live site](https://stocksathi-4jy0.onrender.com)** · [Open the app](https://stocksathi-web.onrender.com) · [Backend code](https://github.com/ranastudent/inventory-backend) · [Frontend code](https://github.com/ranastudent/inventory-frontend) · [Android app (APK)](https://github.com/ranastudent/inventory-frontend/releases/latest)

<a href="https://stocksathi-4jy0.onrender.com/#guide"><img src="https://raw.githubusercontent.com/ranastudent/inventory-frontend/main/public/videos/stocksathi-guide-poster.jpg" alt="Watch the four-minute guide to StockSathi" width="640"></a>

**Problems it solves**

- **Lost stock and wrong counts:** every change is a stock movement, with batches and expiry (first-expiry-first-out), serial/IMEI numbers, several warehouses and stock counts with a barcode scanner.
- **Unpaid dues (baki):** customer and supplier ledgers, credit limits, payments and SMS reminders.
- **Slow billing:** a POS with barcode or camera scanning, Bangla voice sales, coupons, loyalty points and A4 or 80 mm invoices.
- **No time for numbers:** AI on the free Gemini API writes a daily summary, suggests what to reorder, forecasts demand and turns a photo of a supplier's memo into a draft purchase.
- **Staff and security:** owner, manager and staff roles (staff never see cost or profit), two-step login, Sign in with Google and alerts for unusual actions.

**Built with:** Node.js, TypeScript, Express, Prisma, PostgreSQL (Neon), Next.js 16, React 19, Tailwind CSS, Gemini API, PWA and Android (TWA), with 200+ automated tests and CI that blocks a broken deploy.

> This demo also runs on a free server that sleeps when idle. The app wakes it up and shows a countdown, which can take about a minute.

---

## 🛠️ Skills

- **Backend:** TypeScript, Node.js, Express, PostgreSQL, pgvector, Prisma, Redis, REST APIs
- **AI:** RAG, Gemini API
- **Frontend:** React, Next.js, Tailwind CSS, PWA, Android (TWA)
- **Security:** JWT, role-based access, one-time codes, passkeys (WebAuthn)
- **Testing and DevOps:** Vitest, k6, Docker, GitHub Actions, Git
- **Also exploring:** Python, machine learning

---

## 📫 Contact

[Portfolio](https://reduanul-islam.onrender.com) · [LinkedIn](https://www.linkedin.com/in/reduanul-islam-801363295/)
