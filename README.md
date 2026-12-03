# HVAC Flow Solutions

A lead-generation and contractor-matching platform for HVAC repair in the San Antonio, Texas metro. Homeowners with a broken AC or heater submit a short request, the system scores it and forwards it to one local contractor, and contractors buy exclusive lead packages online.

Live site: **[boosthvacleads.com](https://boosthvacleads.com)**

| Homeowner page | Contractor page |
|---|---|
| <img src="docs/screenshots/homepage-desktop.jpg" alt="Homepage: free San Antonio HVAC matching with a request form" width="480"> | <img src="docs/screenshots/contractors-desktop.jpg" alt="Contractors page: exclusive HVAC leads, pricing and application form" width="480"> |

<img src="docs/screenshots/homepage-mobile.jpg" alt="Homepage on a phone, with the sticky call button" width="220">

## What this project demonstrates

A complete small-business web platform running in production: a public site, automated lead handling, payments and messaging, and the analytics to judge ad spend. It shows work across the whole stack:

- **Full-stack JavaScript:** a static front end and a serverless backend (Google Apps Script) with Google Sheets as the data store.
- **Third-party integrations:** Stripe Checkout, Twilio SMS, Vapi voice AI, Google Analytics 4 and Google Ads conversion tracking.
- **Business logic:** rules-based lead scoring, cap-aware round-robin routing, and fail-safe payment activation.
- **Analytics:** campaign attribution that ties ad spend to lead quality, not just form fills.
- **Web fundamentals:** responsive layouts, accessibility (pinch-zoom allowed, labelled forms), small fast pages, and SEO (structured data, canonical URLs, sitemap).
- **Security and compliance:** secrets kept out of the code, token-protected endpoints, and consent-first SMS.

## What it does

- **For homeowners:** a free request form (service, urgency, ZIP, optional SMS updates). Each request goes to a single vetted local contractor, who reaches out directly.
- **For contractors:** an application form with lead packages (5 to 100 leads) and Stripe checkout. Each lead goes to one contractor only and is never resold.
- **For the owner:** a lead dashboard to review lead quality, pause or resume contractors, and edit the keyword lists, plus a sales-demo mode that sends a sample lead to a prospect's phone without touching live data.
- **Also:** AI-answered phone calls are logged and routed with the same rules as web leads, and four San Antonio HVAC guides plus a city-page template feed organic search.

## How it works

```mermaid
flowchart LR
    A[Google Ads and organic search] --> B[Static site on GitHub Pages]
    B -- "attribution.js keeps campaign and search term" --> B
    B -- form POST --> C[Google Apps Script web app]
    V[AI phone calls via Vapi] -- end-of-call webhook --> C
    S[Stripe Checkout] -- payment polling and webhook --> C
    C <--> D[(Google Sheets: leads, contractors, keywords)]
    C -- score, then route --> E[Contractor email and SMS via Twilio]
    D --> F[dashboard.html]
```

1. A visitor lands from an ad or search. `attribution.js` records the campaign and search term in `localStorage` for 30 days.
2. The form posts to a Google Apps Script web app, which writes a row to Google Sheets and scores the lead.
3. Good and Review leads go to the eligible contractor with the fewest leads so far (round-robin). Bad leads are recorded but not sent anywhere.
4. The contractor gets an email and, if they opted in, a text. The homeowner gets a confirmation text only if they opted in.
5. Contractors start as *Pending Payment* and become *Active* only after Stripe confirms payment.

## Engineering decisions worth a look

- **Lead quality scoring that protects paying customers.** Every lead is scored against good and bad keyword lists, an urgency signal and a phone-number check. Bad leads never consume a contractor's paid lead count. The keyword lists live on a sheet tab, so they can be edited without redeploying code.
- **Attribution that survives the whole funnel.** Google Ads counts junk form fills as conversions. `attribution.js` carries the campaign and search term from the ad click to the sheet row, so spend can be judged against lead *quality*. It uses a last-non-direct-touch model with a 30-day window, `localStorage` only, with no cookies or third parties.
- **Fair, cap-aware routing.** Contractors are picked by fewest leads sent, skipping anyone who is paused, unpaid or at their package cap. Service-area matching understands the suburbs on the signup form, and the phone-call path tolerates mis-heard city names ("San Antone").
- **Payments that fail safe.** Stripe activation uses polling and a webhook protected by a secret token. If the token is not configured, the endpoint rejects everything. The handler can only mark a row Active, never move money.
- **Consent-first texting.** Homeowners and contractors are texted only if they tick an opt-in box, and consumer-facing messages include STOP and HELP opt-out language, in line with carrier A2P rules.
- **A demo path sealed off from production.** The sales demo cannot write to the live lead tab, touch contractors or use up anyone's lead count.
- **Lightweight, no build step.** Plain HTML, CSS and JavaScript. The homepage loads in four requests and about 100 KB on first load, using system fonts, inline-SVG icons and compressed photos (the second is lazy-loaded).
- **SEO basics done properly.** One H1 per page, canonical URLs, JSON-LD structured data, a sitemap, and `noindex` on private pages.

## Tech stack

- **Front end:** HTML5, CSS (hand-written plus a Tailwind-generated stylesheet on some pages), vanilla JavaScript
- **Backend:** Google Apps Script (JavaScript) with Google Sheets as the datastore
- **Integrations:** Stripe Checkout, Twilio SMS, Vapi voice AI, Google Analytics 4, Google Ads conversion tracking
- **Hosting:** GitHub Pages with a custom domain

## Repository layout

| Path | Purpose |
|---|---|
| `index.html` | Homeowner landing page and request form |
| `contractors.html` | Contractor landing page, pricing, application and checkout |
| `get-quotes.html`, `homeowner-form.html`, `contractor-form.html`, `contractor-trial.html`, `pricing.html`, `thanks.html` | Standalone forms and flow pages (private ones are `noindex`) |
| `dashboard.html`, `demo.html` | Owner lead dashboard and sales-demo console |
| `blog/` | San Antonio HVAC guides |
| `templates/city-landing-template.html` | Template for city-specific landing pages |
| `attribution.js`, `payment-links.js` | Campaign attribution and Stripe link helpers |
| `automation/` | The Apps Script backend (`contractor-automation.gs`) and setup guides |
| `images/`, `docs/screenshots/` | Site photos and README screenshots |
| `sitemap.xml`, `robots.txt`, `privacy.html`, `terms.html` | SEO and legal pages |
| `.claude/` | Notes and skill definitions used with Claude Code for ad and SEO workflows |

## Running it

**The site** is static. Serve the folder with any static server:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

**The backend** runs inside Google Apps Script, so it cannot run locally. The form pages post to a deployed web app and need your own deployment to work end to end. Follow [`automation/SETUP.md`](automation/SETUP.md) for the full walkthrough: Stripe links, Twilio, Script Properties, deployment and triggers.

## Secrets

No keys or tokens are stored in this repository. Twilio, Stripe and the dashboard password live in Apps Script's private Script Properties, and the dashboard password is typed into the page at runtime and kept only in the browser.
