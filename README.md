# Raibagi Finserv — Official Website

A fast, SEO-first, mobile-responsive lead generation website for **Raibagi Finserv** by **Manjunath Raibagi** — serving **Bengaluru (Bangalore), Hubballi (Hubli), and Gajendragad**.

Zero build step required: pure HTML5, CSS3, and modular JavaScript ready to host directly on **GitHub Pages**.

---

## Features Built In
- **Modern Fintech Clean Design**: Crisp white & deep slate palette with emerald growth accents, indigo insurance accents, smooth scroll reveals, floating cards, and dual-row AMC/Insurer marquee.
- **WhatsApp-First Lead Generation**: Every calculator, product card, hero CTA, floating button, and consultation form builds a clean, pre-filled WhatsApp message.
- **4 Interactive Planning Tools**:
  1. **SIP & Step-Up SIP Calculator** (with interactive SVG growth chart & hover tooltips)
  2. **Goal / Crorepati Planner** (inflation toggle + flat vs. 10% step-up SIP + donut chart)
  3. **Insurance Cover Estimator** (Term Life + Family Health + city-tier logic for Bangalore / Hubli / Gajendragad)
  4. **Quick Risk Profile Checkup** (4-question visual quiz with illustrative asset mix)
- **Searchable Partner Directory**: Filter 50+ leading Mutual Fund AMCs and Life / Health / General Insurers.
- **SEO-Ready**: Semantic HTML5, Open Graph / Twitter Card tags, `JSON-LD` (`FinancialService`, `Person`, `FAQPage`), `robots.txt`, and `sitemap.xml`.
- **AMFI / SEBI Compliant Language**: Avoids restricted terms (*Advisor*, *Advisory*, *Wealth Manager*) and displays the mandatory *"AMFI-Registered Mutual Fund Distributor"* tagline & risk disclaimers.

---

## Quick Setup: Update Your Real Details Later
Open **`assets/js/config.js`** and update these fields — the entire website refreshes automatically:
1. **`contact.whatsappNumber`**: e.g. `"919876543210"` (country code + 10 digits, no `+` or spaces), and change **`contact.isPlaceholder`** to **`false`**.
2. **`contact.phoneDisplay`** & **`contact.email`**.
3. **`compliance.arn`**, **`compliance.euin`**, and **`compliance.irdaiCode`** once issued.
4. **`founder.photoUrl`**: Drop your headshot into `assets/img/manjunath.jpg` and set `photoUrl: "./assets/img/manjunath.jpg"`.
5. **Before connecting a custom domain**: replace `https://manjunathraibagi.github.io/raibagi-finserv` in `index.html`, `robots.txt`, `sitemap.xml`, and `assets/js/config.js` with your custom domain (e.g. `https://raibagifinserv.in`).

---

## Preview Locally on Mac
Run this in Terminal from the project folder:
```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

---

## Host Free on GitHub Pages (2 Minutes)
1. Create a new **public repository** on GitHub named `raibagi-finserv`.
2. Push or upload all files in this folder to the `main` branch.
3. Go to **Repository → Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. Your site will be live within ~60 seconds at `https://<your-username>.github.io/raibagi-finserv/`.
6. Later, when you buy **`raibagifinserv.in`** (and optionally `.com`), add it under **Custom domain** in GitHub Pages settings and enable **Enforce HTTPS**.

> **Compliance Reminder**: Remember to check the **IP India Trademark Portal (Class 36)** and publish your real **AMFI ARN / EUIN** and **IRDAI / PoSP** details before running paid ads or distributing links widely.
