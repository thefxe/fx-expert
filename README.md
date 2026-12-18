# FX Expert — broker review site (preview build)

A static website built with [Astro](https://astro.build): every page is plain, pre-built HTML, which is what search
engines and AI crawlers read best. Six languages: English (root), Japanese (`/ja/`), Spanish for Latin America (`/es/`),
Brazilian Portuguese (`/pt-br/`), Arabic (`/ar/`, right to left) and Korean (`/ko/`). All languages are equal.

The site is live: `previewMode` is off (since 3 Dec 2026), so search engines may index every page.

## Put it online (GitHub + Cloudflare)

The site runs on Cloudflare Workers: the pages are static files, and one small script (`worker/index.js`) answers
`/api/geo` (the visitor's country, for Find a broker). Settings are in `wrangler.jsonc`; security headers in `public/_headers`.

1. Unzip the folder.
2. On GitHub, create a new **private** repository (no README, no .gitignore).
3. On the empty repository page, click **uploading an existing file**, then drag in everything inside the unzipped folder
   (the folders and all the files next to them). Click **Commit changes**.
4. The ZIP holds hidden files whose names start with a dot: the `.github` folder (daily rebuild), `.node-version` and
   `.gitignore`. Some computers hide them, so they may not be dragged in. If one is missing on GitHub, click
   **Add file → Create new file**, type its name (for example `.github/workflows/daily-rebuild.yml`) and paste in its contents.
5. On Cloudflare (a free account is enough): **Workers & Pages → Create application → Import a repository**, connect
   GitHub and choose the repository. Use these settings:
   - Project name: `fx-expert` (it must match `"name"` in `wrangler.jsonc`)
   - Build command: `npm run build`
   - Deploy command: `npx wrangler deploy`
6. Click **Deploy**. When it finishes, open the `.workers.dev` link. Every later change committed to GitHub redeploys automatically.
7. Check that `https://<your link>/api/geo` shows your country, for example `{"country":"CY"}`.

### Domain and security settings (Cloudflare dashboard)

1. **Add the domain:** Add a domain → `fxexpert.com` → Free plan, then change the nameservers at the registrar to the two
   Cloudflare gives you.
2. **Connect it:** Workers & Pages → fx-expert → Settings → Domains & Routes → Add → Custom domain → `fxexpert.com`.
3. **www:** Rules → Redirect Rules → create from the template **Redirect from WWW to root** (it shows the DNS record
   `www` needs).
4. **SSL/TLS → Edge Certificates:** turn on **Always Use HTTPS**.
5. **Security → Settings:**
   - **Bot Fight Mode:** on. It challenges simple bots; Google, Bing and other known crawlers are let through.
   - **Block AI bots:** leave **off**, and leave Cloudflare's managed robots.txt off. The site has its own `robots.txt`
     and `llms.txt`, and wants to appear in ChatGPT, Copilot and other AI search answers.
   - **Under Attack Mode:** only while an attack is happening. Visitors see a short check before the page loads.
6. **Rate limit for the country check:** Security → WAF → Rate limiting rules → one rule: URI path equals `/api/geo`,
   more than 30 requests per 10 seconds from the same IP → Block.
7. **Notifications:** add the DDoS attack alert, so you get an email if Cloudflare blocks an attack.

Costs: pages, images and fonts are served free and without a limit. Only `/api/geo` counts towards the free Workers
allowance (100,000 requests a day). If that is ever used up, the country check stops for the rest of the day and Find a
broker uses the visitor's time zone instead; nothing is billed on the free plan.

## Run it on your computer (optional)

Needs Node.js 22.23 or newer.

```
npm install
npm run dev
```

Then open http://localhost:4321.

## Where things live

| To change… | Edit |
| --- | --- |
| Real brokers with an FX Expert rating (global site) | `src/data/listed/<slug>.json` |
| Sample brokers (Japan, Latin America, Brazil until their data arrives) | `src/data/brokers/<slug>.json` |
| Category weights, safety cap, "best for" list rules | `src/lib/scoring.ts` |
| Any interface text, in any language | `src/i18n/ui.ts` |
| Articles (Learn section) | `src/content/learn/<language>/<slug>.md`, images in `src/assets/learn/` |
| Learn categories | `src/data/categories.ts` (a category can have `sections`, e.g. Choosing a broker: Start here, Broker costs, Broker safety; each lists its guides by plan reference, in reading order, and new guides are added there) |
| Article authors and reviewers | `src/data/authors.ts` |
| Currency rates for ¥ and R$ prices | `src/data/fx-rates.json` |
| Site name, preview mode, contact email | `src/config/site.ts` |
| Search titles and descriptions (all pages, all languages) | `src/i18n/seo.ts` |
| Colors, fonts, layout (brand tokens at the top) | `src/styles/global.css` |
| Logo files | `public/brand/` |
| Broker logos | `public/brand/brokers/<slug>.svg` or `.png` |

Pages are generated automatically from the data:

- one review per broker, per language where that broker accepts clients;
- a comparison page for every pair of brokers in each market;
- "best for" lists (beginners, lowest cost, fastest withdrawals, and fairest bonus in Japan);
- methodology, about, learn, sitemap, `robots.txt` and `llms.txt`.

## Languages

- Every language lives in `src/i18n/locales.ts` (URL prefix, market, number and money format, text direction) and has
  its interface text in `src/i18n/ui.ts`, its title and description templates in `src/i18n/seo.ts` and its trust pages
  in `src/i18n/trust.ts`. A missing interface key falls back to the English text, so check new pages for English
  words before publishing.
- **Arabic** is right to left: `<html dir="rtl">` flips the whole layout, because the CSS uses logical properties
  (`margin-inline-start` and so on, never left or right). Keep it that way in new CSS. Arabic pages use Noto Kufi
  Arabic for everything (Latin words and numbers too) and Readex Pro for the reading text of Learn articles, both loaded
  only on Arabic pages; numbers stay in Western digits.
- **Affiliate disclosure:** the full text lives in `src/content/legal/<language>/affiliate-disclosure.md`, one file per
  language. Change all six together and update the `updated:` date, which the page shows as "Last updated".
  Links use `route:methodology`, `route:editorial` and `route:contact`; `{email}` becomes the contact email.
- **Korean** uses the visitor's system Korean font and breaks lines between words (`word-break: keep-all`).
- **Adding a language:** add it to `LOCALES` and `LOCALE_META`, give it a market (new or existing), then add its
  dictionary, SEO templates, trust pages, category names, its profiles in `src/data/listed/*.json`, its folder in
  `src/content/learn/` and its image suffix in `src/lib/articles.ts`. Run `npm run build` and fix what the audit reports.

## Design

The design follows the **FX Expert Complete Brand Guidelines 2026**:

- **Logo:** built from the master logo FX Expert supplied (`tools/brand/fxexpert-logo-master.png`: the gradient X mark
  and the navy FXEXPERT wordmark, transparent background). `python3 tools/brand/make_brand.py` writes every file:
  - `public/brand/fxexpert-logo.png`: as supplied, for light backgrounds; also the logo Google sees in the structured data.
  - `public/brand/fxexpert-logo-on-dark.png`: the same logo with the wordmark in white, for the navy header and footer.
  - The favicon, app icons (`favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `brand/fxexpert-icon.png`) and the
    social sharing card (`og-image.png`): the X mark or the white-wordmark logo on navy.
  To change the logo, replace the master (same layout, transparent background) and run the script. Never redraw it.
- **Color:** solid, dominant surfaces (white, Deep Navy, FX Blue, Mint). No gradients. Amber and red appear only for
  score and risk states, always with text. All tokens live at the top of `src/styles/global.css`.
- **Type:** Red Hat Display everywhere: headlines, text, menus, buttons, labels and forms. The one exception is the
  reading text of Learn articles (and their FAQ answers), which stays in Helvetica (`--font-read`). Japanese, Korean and
  Arabic words use each language's own font, since Red Hat Display only has Latin letters. The language menu looks the
  same on every page: each language's name in its own type, العربية always in Noto Kufi Arabic (other pages load a tiny
  copy of the font with just those letters). Arabic pages use Noto Kufi Arabic, with Readex Pro for article reading text.
  All fonts are served from the site itself (`public/fonts/`, set up in `src/components/Fonts.astro`), not from Google
  Fonts: faster first paint and no visitor data sent to Google. The Arabic file is trimmed to the letters the site uses
  (`tools/fonts/subset_arabic.py`).
- **Layout:** one focal point per page, nothing overlapping, generous spacing, mobile first.

## Assets still needed

| Ref | Asset | Where it goes |
| --- | --- | --- |
| L01 | Optional: SVG versions of the logo (sharper at every size than the PNG master) | `tools/brand/`, then run the script |
| P01–P05 | Lifestyle photos (next section) | `public/images/people/` |

## Lifestyle photos

Five numbered slots. Save each photo in `public/images/people/` with the file name below and it appears on the next
build. Market versions are optional and replace the shared photo on that language's site.

| Ref | File | Size | Category / treatment | Where it shows |
| --- | --- | --- | --- | --- |
| P01 HERO | `p01-hero.webp` (+ `-en`, `-ja`, `-es`, `-pt-br`, `-ar`, `-ko`) | 1200 × 1500 | 01 Portraits / Framed | Not shown at the moment: the homepage hero uses the coins (see below) |
| P02 TESTING | `p02-testing.webp` | 1600 × 1200 | 03 Everyday contexts / Framed | Homepage "Reviewed from the customer’s side" |
| P03 LEARNING | `p03-learning.webp` | 1600 × 1200 | 03 Everyday contexts / Framed | Homepage "New to forex?" and the Learn page |
| P04 COMMUNITY | `p04-community.webp` | 2400 × 1350 | 02 Community and dialogue / Full bleed | About page |
| P05 RESEARCH | `p05-research.webp` | 1800 × 1200 | 02 Community and dialogue / Framed | Methodology page |

- Arabic and Korean have their own version of all five photos (`p01-hero-ar.webp`, `p02-testing-ko.webp` and so on).
- WebP under ~250 KB (P04 under ~400 KB). Sizes are minimums; larger is fine at the same proportions.
- After adding a photo, update its alt text (`img.p01.alt` and so on) in `src/i18n/ui.ts` so it describes the real image.
- These are lifestyle images: never caption the people as FX Expert testers.

### Homepage hero

- Background: `public/images/hero/hero-background.webp`, a soft pastel blur stretched to fill the hero at any size.
- Coins: `public/images/hero/fxexpert-forex-broker-review.webp` (transparent background, cropped to the coins). On wide
  screens the row runs off the page edge so the last coin is cut about in half; on phones it sits under the text; in
  Arabic it runs off the left edge. Alt text: `home.heroArt` in `src/i18n/ui.ts`.
- The hero always fills the screen below the header, in every language, with its content centred (Japanese, Korean and
  Arabic headlines are shorter, so without this the hero would end early).
- To swap either image, save a new file under the same name. Keep the coins file transparent.
- While a slot is empty, preview mode shows a placeholder with its reference; on the live site it is hidden.

## Real brokers (FX Expert ratings)

The global site (English) lists HFM, Exness, XM, XTB and Pepperstone from `src/data/listed/`. The Arabic site (market
`mena`) and the Korean site (market `korea`) list the same five with the global ratings, in US dollars. Each file holds the
broker's FX Expert rating per market and the facts supplied by the FX Expert team: regulated entities, accounts,
advertised pricing, leverage, deposits, platforms, support, promotions and eligibility.

- **Logos:** drop `<slug>.svg` or `<slug>.png` into `public/brand/brokers/` (for example `hfm.svg`). It replaces the letter badge everywhere on the next build. Use the square icon from the broker's affiliate media kit.
- **Affiliate links:** set `"affiliateUrl"` in a broker's file. Until then, buttons go to the broker's website.
- **Ratings:** change `"rating": { "global": 4.9 }`. Rankings, comparisons and titles update on the next build.
- **Another market:** add it to `"markets"`, `"rating"` and `"profile"`. That market then switches from sample brokers
  to rated brokers automatically.
- **Demo and swap-free:** `"demo"` and `"swapFree"` in each market's profile switch on the "beginners" and "Islamic
  accounts" lists (a list appears once 3 brokers qualify in a market). `"swapFree": true` means an account-level
  swap-free (Islamic) account is offered to clients in that market; swap-free on selected instruments only does not count.

### Demo and swap-free check (4 December 2026)

All eight brokers offer a free demo account. Swap-free, from each broker's own pages where they could be read:

| Broker | Swap-free account | Basis |
|---|---|---|
| HFM | Yes, all markets | Swap-free trading page on hfm.com; Islamic account requested at sign-up or in the client portal |
| XM | Yes, all markets | XM Global Islamic account terms: for clients who cannot use swaps because of religious beliefs, on request |
| Exness | Global only | Automatic for accounts in 33 Islamic countries; elsewhere only a swap-free status on listed instruments, which Exness can cancel |
| XTB | Global only | XTB International offers Islamic accounts only to clients from 13 countries (Gulf, North Africa, Jordan, Lebanon, Malaysia) |
| Pepperstone | No | The Bahamas entity's pages don't offer one; swap-free accounts are run by other Pepperstone entities for residents of listed countries |
| XMTrading | No | Swap-free only on selected instruments in the KIWAMI account |
| FXGT | No | Swap-free only on selected instruments (majors and minors up to 6 days on the Pro account) |
| BigBoss | No | Swap-free only on selected instruments; no swap-free account |

Re-check these when a broker changes its account range; eligibility rules for swap-free accounts change often.

## Single-file preview

`tools/preview/build_preview.py` turns the built site into one shareable HTML file (every page, CSS, photos and logos
embedded; outbound broker links blocked). Run `npm run build`, then `python3 tools/preview/build_preview.py`.
It writes `fx-expert-preview.html` in the project folder. `tools/` is not part of the website.

## Best forex brokers page

`/best/` (and `/ja/best/`, `/es/best/`, `/pt-br/best/`, `/ar/best/`, `/ko/best/`) ranks every rated broker in that market by FX Expert rating,
then shows the lists by need (MT4, MT5, and beginners, cTrader, Islamic and copy trading once 3 brokers qualify),
the country pages (Arabic and Spanish), how we choose, and FAQs. It targets "best forex brokers"; `/brokers/` stays the
reviews hub.

- **Copy trading list** (`/best/copy/`): brokers whose market profile in `src/data/listed/*.json` has a `copyTrading`
  list (the service names, shown on each row). Filled in for the Global, Latin America, Brazil and Middle East profiles
  of HFM (HFM Copy Trading), XM (XM Copy Trading), Exness (Exness Social Trading) and Pepperstone (CopyTrading by
  Pepperstone, cTrader Copy). XTB doesn't offer copy trading. Japan and Korea have no list until 3 brokers are confirmed
  for those markets.
- **Country pages** (`/ar/best/saudi-arabia/`, `/ar/best/uae/`, `/ar/best/egypt/`, `/es/best/mexico/`,
  `/es/best/colombia/`, `/es/best/chile/`): the market's rated brokers, the company each broker names for that market,
  what local regulators say, taxes or payments where relevant, an FAQ and the sources. All text and sources are in
  `src/data/countries.ts`; add a country there and its page, menu item and tile appear by themselves. Re-check the
  regulator statements every six months and update each page's `updated` date. UAE also lists the group companies
  licensed in the UAE (DFSA and CMA, formerly SCA).

## Tools section

`/tools/` (and the same path under each language) lists nine free tools; each has its own page at
`/tools/<slug>/`, the same slug in every language: pip, position size, margin and profit/loss calculators, a currency
converter, an economic calendar, pivot point and Fibonacci, drawdown and risk of ruin, and compounding and volatility.

- **Text:** one file per language in `src/i18n/tools/` (`en.ts`, `ja.ts`, `es.ts`, `pt-br.ts`, `ar.ts`, `ko.ts`): the
  menu label, every field and result label, and each tool's name, intro, "How it works", FAQs, titles and descriptions.
  Change all six together.
- **Maths:** `src/lib/fx/calc.ts`, separate from the page code. A standard lot is 100,000 units; a pip is 0.01 on pairs
  quoted in yen and 0.0001 on the rest; position size rounds down to 0.01 lot; the risk of ruin runs 10,000 simulated
  sequences; volatility uses 252 trading days.
- **Live rates:** the calculators and converter read daily mid-market rates in the visitor's browser from the free
  ExchangeRate-API feed (`https://open.er-api.com/v6/latest/USD`, no key, updated once a day, kept for 6 hours in the
  browser). Its terms require the credit line "Rates By Exchange Rate API" linking to exchangerate-api.com: it is shown
  under every calculator, in English in every language. Keep it.
- **Saved rates:** if the feed can't be reached, the tools use `src/data/fx-snapshot.json` and say so with its date.
  Refresh it now and then (the `asOf` date and the rates, in units per US dollar).
- **Economic calendar:** TradingView's free events widget, loaded in the visitor's browser in the page's language, with
  the countries for each market. TradingView asks for the credit link under the widget; keep it. The calendar only
  appears once the site is online (it doesn't load in the single-file preview).
- **Menu:** "Tools" is a drop-down in the header and a list in the phone menu. The header switches to the menu button
  earlier in Spanish and Portuguese, whose labels are longer (rules at the end of the header section in
  `src/styles/global.css`).

## Menu and compare page

- **Menu:** Best brokers (drop-down: top brokers, then each "best" list the language has, in the order beginners,
  MT4, MT5, Islamic accounts, cTrader; set in `LIST_ORDER` in `src/components/Header.astro`, and a list only appears
  once its page exists), Reviews (drop-down: all broker reviews, compare brokers), Tools (drop-down in two columns),
  Learn, How we rate. On narrower desktops the "Find a broker" button hides first and then the menu button takes
  over, at widths measured per language (see the header media queries in `src/styles/global.css`). The Tools columns are set in `TOOL_COLUMNS` in `src/components/Header.astro`: pip, margin,
  position size, profit/loss and the economic calendar on the left; the currency converter and the analysis tools on
  the right (mirrored on Arabic pages). The phone menu lists the same links.
- **Broker boxes** (`src/components/CompareForm.astro`, on the home page and every compare page): they start on the
  market's #1 and #2 broker. Clicking a box selects the name, so typing replaces it and the matching brokers are listed
  with their logo and rating; arrow keys, Enter and Escape work.
- **All comparisons** (`/compare/`): one line of broker pairs drifting slowly sideways. It stops on hover, on keyboard
  focus and with the Pause button, and stays still (scrollable) for visitors who turn off animations on their device.

## Broker directory, any-pair comparison and Find a broker

- **Data:** `src/data/directory/brokers.json`: 88 forex and CFD brokers (the 8 live ones plus 80 more) with founding
  year, headquarters, regulators across the group, minimum deposit, maximum leverage, platforms, markets, features
  and which FX Expert markets they serve. Public information as of mid-2026; `null` or an empty list means "not
  filled in yet" and the site shows "Not listed yet". Three brokers have no regulators filled in (LiteFinance,
  Weltrade, AMarkets). **Have the team check every row before launch.** `python3 tools/directory/export_csv.py`
  writes `broker-directory.csv` for that check; make corrections in the JSON.
- **All broker reviews** (`/brokers/`): under the reviewed brokers, "All forex brokers A–Z" lists every broker with
  search, quick filters (platforms, copy trading, swap-free, top-tier regulator, deposit up to US$100) and a details
  panel. Ticking two brokers opens their comparison.
- **Review pages for every broker:** each directory broker has a page at `/brokers/<slug>/` in all six languages
  (`src/views/DirReviewView.astro`), built from the directory facts: regulation, platforms and markets, account
  features, who it may suit, common questions and links to compare it with this market's reviewed brokers. They say
  clearly that FX Expert hasn't tested the broker and carry no rating. Brokers reviewed in a market keep their full
  review there. When the team tests a broker, add it to `src/data/listed/` and its full review replaces this page.
- **Compare any two brokers:** the compare boxes list every broker (this market's reviewed brokers first). A pair with
  a full comparison page goes there; any other pair opens `/compare/?a=…&b=…`, which shows the key facts side by side.
- **Find a broker** (`/find-a-broker/`, the header button): 8 questions on the left; on the right the top 10 brokers
  for the reader's country, re-ranked after every answer: up to 5 from the Best Brokers list for that country's market
  first, then the best matches of the rest. Submit shows the top 3: #1 is the best match from the Best Brokers list,
  #2 and #3 the best matches of all the others. Scoring and the country rules are in `src/lib/directory/shared.ts`;
  the text in `src/i18n/finder/<language>.ts`.
- **Country rules:** a broker is shown only where it can take clients, by simple rules: the US needs NFA/CFTC, Canada
  CIRO, the UK FCA, Australia ASIC, the EU/EEA an EU regulator; Japan shows the brokers that serve Japanese traders;
  everywhere else, brokers that serve that region. Iran, North Korea, Syria and Cuba are not in the country list.
- **Location:** on Cloudflare, `worker/index.js` answers `/api/geo` with the visitor's country from their IP address, and
  nothing is stored. Without it (another host, or the single-file preview) the page uses the visitor's time zone, then
  the page language. Check after the first deploy that `/api/geo` answers with a country.
- **Flags:** every country in the picker has its flag, in the list and in the box once chosen. They are small WebP files in
  `public/images/flags/` made from the open-source flag-icons set (MIT licence, copy in that folder). To rebuild them:
  `npm pack flag-icons`, unpack it, then `node tools/flags/make_flags.mjs <unpacked>/package/flags/4x3`.

## Articles (Learn section)

Each article is one Markdown file per language: `src/content/learn/en/how-to-choose-a-forex-broker.md`,
`src/content/learn/ja/how-to-choose-a-forex-broker.md`, and so on. The folder sets the language, the file name sets the
URL (`/ja/learn/how-to-choose-a-forex-broker/`), and the shared `ref:` (the content-plan number, `C_0304`) links the
language versions together for hreflang.

Front matter: `ref`, `title`, `seoTitle` (optional, shorter title for Google), `description`, `category` (an id from
`src/data/categories.ts`), `author` and `reviewer` (ids from `src/data/authors.ts`; the default author is the
FX Expert editorial team), `publishDate`, `updated` (optional), `image` (the featured image's file name, e.g.
`C_0304-EN-F`, or `C_0245-F` when one photo is shared by every language), `imageAlt`, and `faq` (questions and answers, shown on the page and as FAQ structured data).

In the text:

- `[anchor](ref:C_0241)` links to another article by its plan number. Until that article is live in the same
  language, the anchor shows as plain text, so there are never broken links.
- `[anchor](route:best)` links to a site page (`best`, `compare`, `methodology`, `brokers`, `learn`...).
- `![alt text](fig:D1)` places a diagram: `src/assets/learn/C_0304-EN-D1.webp` (language codes EN, JA, ES, PT).
- Sources are footnotes: `text.[^1]` and, at the end, `[^1]: [Official page title](https://...)`. The page shows
  them as a numbered "Sources" list.

The page adds the featured image, table of contents, FAQ, a "compare brokers" box, the sources, a risk warning,
related guides, and `Article`, `FAQPage` and `BreadcrumbList` structured data. Category pages (`/learn/<category>/`)
appear once a category has an article in that language. Author pages (`/authors/<id>/`) appear for named people.

**Scheduling.** An article goes live when its `publishDate` has passed at build time. In preview mode every article
shows, with a "Scheduled" note. After launch, `.github/workflows/daily-rebuild.yml` rebuilds the site every morning
so scheduled articles appear on their date (one-time setup is written at the top of that file).

**Safety net.** The build fails if a page still contains an editor marker (`[TEAM INPUT]`, `[CHECK]`, `[SOURCE]`,
`[KEYWORD CHECK]` or their translations), a citation leftover pasted from an AI chat (a line like `FCA+1`), or a link
to a page of this site that doesn't exist.

Converting a delivery into this format:

- `tools/articles/normalize_md.py` for an article delivered as Markdown (the master prompt's output).
- `tools/articles/import_text.py` for one pasted as plain text (headings and tables lost).

Both take a small JSON config (publish date, alt text, source URLs) and print what they changed.

## Titles and descriptions (every page, now and future)

Every page's `<title>` and meta description come from one file, `src/i18n/seo.ts`, with templates per page type and
language. Nothing is typed into individual pages.

**How it works**
1. Each template gives a short list of title options and description options, best first, filled with the page's own
   data (verdict, winner, top pick, score, regulator, test date).
2. `src/lib/seo.ts` picks the first option that fits the limits, adding " | FX Expert" only when there's room and the
   title doesn't already name FX Expert.
3. After every build (locally and on Cloudflare), `integrations/seo-audit.mjs` checks all pages. Missing or duplicate titles
   or descriptions **fail the build**; length problems show as warnings.
4. For a full check, run `python3 tools/seo/deep_audit.py dist` after a build. It covers titles and descriptions (also
   that they are in the page's language), canonical, hreflang (self, x-default, targets exist, both ways), Open Graph,
   one H1, heading order, image alt text, structured data, the sitemap, and the internal links (broken links, missing
   anchors, links to another language, orphan pages, clicks from the home page). It prints "No issues found." when clean.
   Every page also carries structured data with its breadcrumb trail (`pageLd` in `src/lib/seo.ts` for simple pages).

**Limits** (Japanese counts half-width characters as half)

| | Title | Description |
| --- | --- | --- |
| English, Spanish, Portuguese, Arabic | up to 60 | 110–158 |
| Japanese | up to 32 | 50–100 |
| Korean | up to 34 | 45–95 |

Japanese and Korean are counted in width units (a full-width character counts as 2), the way search results cut them.

**Writing rules**
- Use how each market searches: EN "{broker} review", JA "{broker}の評判", ES "{broker} opiniones … ¿es confiable?",
  PT "{broker} é confiável? Análise", AR "مراجعة {broker}", KO "{broker} 리뷰". Don't translate keywords; research them.
- Titles never carry fast-changing numbers (spreads, costs). Descriptions may carry test results.
- Years come from the page's own "last updated" date.
- No hype or promises ("guaranteed", profit claims). "Best" only where a published ranking rule backs it.
- Japanese: avoid 口コミ (it implies user reviews; ours are expert ratings).
- Keep the page's H1 close to its title.

**Adding a new page type** (for example the planned "Is [broker] safe?" or "Best brokers in [country]" pages,
whose templates already exist as `safety` and `country`)
1. Add the type to `PageType` in `src/i18n/seo.ts` and write its templates for all six languages.
2. In the page's view, call `pageMeta(locale, 'your-type', { ...data })` and pass the result to `BaseLayout`.
3. Run `npm run build` and fix anything the audit reports.

## Advertising spaces (media kit placements)

All the paid placements from the media kit are built in but switched off. Nothing shows on the site until
`"enabled": true` in `src/data/ads/campaigns.json` **and** a campaign there is active and within its dates.

| Slot | Where it appears |
|---|---|
| `site` | "This site is sponsored by …" bar under the header, every page of that edition |
| `featured` (position 1–5) | "Sponsored partners" strip on All broker reviews, and a block on the broker profile pages |
| `native` (position 1–3) | Broker card inside guides: after the introduction (1), mid-guide (2), before the last section (3) |
| `home-banner` | 970 × 250 banner on the home page (300 × 250 on phones) |
| `sidebar-profiles` | 300 × 250 under Key facts on broker profiles (after the content on phones) |
| `sidebar-guides` | 300 × 250 under "In this article" in guides |
| `in-article` | 728 × 90 banner mid-guide (300 × 250 on phones) |
| `calendar` / `tool` | "Calendar/Calculator sponsored by …" line under the economic calendar or one tool |
| `article-sponsor` | "Presented by …" under the byline of one guide (its text stays unchanged) |
| `recommendation` | A sponsored card in "Keep reading" under every guide |

To start a campaign:
1. Copy the block in `src/data/ads/example-campaign.json` into the `campaigns` list and change every value:
   editions, dates, destination link, the placements bought and, for each edition, the headline, text, button and
   the broker's own risk warning (required). Guides are named by their plan reference (`C_0241`) or `"*"` for all.
2. Put banner images in `public/ads/` (970 × 250, 728 × 90 and 300 × 250, ideally WebP at twice that size) and
   the broker's logo in `public/brand/brokers/`.
3. Set `"enabled": true`, then rebuild. The build stops with a clear message if two campaigns claim the same
   exclusive space, if a guide would get two paid units in its text, or if an edition is missing its risk warning.

Every paid item is labelled ("Sponsored", "Advertisement") in the edition's language, links use
`rel="sponsored nofollow noopener"`, and `?utm_source=fxexpert.com` is added automatically. Paid placements never
appear in Top brokers, best-broker lists, comparisons or Find a broker results. Campaign dates are checked when
the site is built, so turn on the daily rebuild (below) for campaigns to start and stop on their own.

## Outbound links (UTM)

Every link that leaves the site carries `?utm_source=fxexpert.com` (added to existing query strings as
`&utm_source=fxexpert.com`; links that already have a `utm_source` keep it). Built pages are tagged after every build
by `integrations/utm-links.mjs`, including links inside articles; links created in the browser (Find a broker, the
any-two-brokers table, the rates credit line) use `withUtm` from `src/lib/utm.ts`. Use `withUtm` for any new link a
script creates.

## Legal pages

Privacy policy, cookie policy, terms of use and risk disclaimer (drafted 14 Dec 2026), plus the affiliate disclosure,
live in `src/content/legal/<language>/` as Markdown, one file per page and language, and are linked from the footer.
`[text](route:finder)` links to a site page by its route key; `{email}` becomes the contact email. Update the
`updated:` date at the top of a file whenever its text changes. If analytics or cookies are added later, update the
privacy and cookie policies first.

## SEO built in

- Canonical link and `hreflang` tags on every page, linking only language versions that exist, plus `x-default`.
- Sitemap at `/sitemap-index.xml`. After each build, `integrations/sitemap-details.mjs` copies every page's own language
  links (all six languages) into it and adds `<lastmod>` for articles and broker reviews, so the sitemap and the pages
  always agree.
- Structured data: `Review`, `FAQPage`, `BreadcrumbList`, `ItemList`, `Article`, `CollectionPage`, `WebPage`,
  `AboutPage`, `ContactPage`, `WebApplication` (the tools), `Organization`, `WebSite`.
- `robots.txt` (`src/pages/robots.txt.ts`): everything open to search engines, except the any-two-brokers comparison
  links (`/compare/?a=…&b=…`, which all show the Compare page), `/api/` and `/learn-search/`. Points to the sitemap.
- **Advertise with us / media kit:** `/advertise/` (English only; `src/views/AdvertiseView.astro`) for brokers and
  partners, linked from the footer, About and Contact pages in every language. Its numbers are counted from the site's
  data at build time, and its starting prices and founding rates come from `tools/media-kit/pricing.json`.
- **Prices and commercial documents:** every advertising price lives in `tools/media-kit/pricing.json` (launch, growth
  and established prices, what's live, packages and competitor benchmarks). `python3 tools/media-kit/build.py` checks
  the maths and builds two 16:9 PDFs in British English:
  - `public/media/fx-expert-media-kit.pdf`: the client media kit (13 pages: products with placement examples, then
    one rate page and one package page). It is the download on the Advertise page. Its prices follow the approved
    specification of 11 December 2026; `build.py` stops if a price on the rate page differs from it (`SPEC_RATES`).
  - `tools/media-kit/private/fx-expert-pricing-appendix.pdf`: internal only (benchmarks, growth prices, negotiation
    floors, margins). Never share it with clients.
  The placement pictures come from `node tools/media-kit/mockups.cjs`, which needs the built site served on port 4321.
  Re-run `build.py` after changing prices or adding brokers, reviews or guides, then rebuild the site.
- **Learn search:** the Learn hub has a search box (`src/components/LearnSearch.astro`) that searches that language's
  guides as you type: titles, headings, FAQ questions, summaries and full text. Each language's index is built with the
  site at `/learn-search/<lang>.json` and loads the first time someone uses the box. Popular-topic buttons are set
  per language in `learn.search.topics` in `src/i18n/ui.ts`; check each still finds a guide when articles change.
- `/llms.txt`: a plain-text map of the site for AI assistants.
- Affiliate links carry `rel="sponsored nofollow"`.

The site address used in canonical links, the sitemap and share images is `https://fxexpert.com` (set in
`astro.config.mjs`). To build a test copy for another address, set an environment variable `SITE_URL`.

## Before launch

- [x] Real brokers live (`src/data/listed/`). The sample brokers in `src/data/brokers/` are no longer shown anywhere.
- [x] Set `previewMode: false` and `showSampleBanner: false` in `src/config/site.ts` (done 3 Dec 2026).
- [ ] Affiliate links for each broker (`affiliateUrl` in `src/data/listed/*.json`), waiting for the links.
- [ ] Hosting on fxexpert.com (on hold). Then, in this order:
  1. In Cloudflare: connect `fxexpert.com`, redirect `www.fxexpert.com` to it, and set the security settings
     (see "Domain and security settings" above).
  2. Google Search Console: add a **Domain** property for fxexpert.com (verified with a DNS record at the domain
     registrar), then submit `https://fxexpert.com/sitemap-index.xml` under Sitemaps.
  3. In Search Console's URL Inspection, request indexing for the six home pages (`/`, `/ja/`, `/es/`, `/pt-br/`, `/ar/`, `/ko/`).
  4. Bing Webmaster Tools: sign in and import the site from Search Console (one click). Bing also feeds Yahoo,
     DuckDuckGo, Copilot and ChatGPT search.
  5. Naver Search Advisor (searchadvisor.naver.com): add the site, verify it, and submit the sitemap. Naver is a major
     search engine in Korea and doesn't use Google's index. Yahoo! Japan uses Google's results, so Search Console covers Japan.
  6. After 1–2 weeks: check Search Console → Pages (what's indexed and why anything isn't) and Core Web Vitals.
- [ ] Turn on the daily rebuild for scheduled articles (setup steps at the top of `.github/workflows/daily-rebuild.yml`).
- [x] Bylines: articles stay credited to the FX Expert editorial team (decided 7 Dec 2026). Named authors can be added
  later in `src/data/authors.ts`.
- [x] Native, FX-literate review of the Japanese, Spanish, Portuguese, Arabic and Korean text (approved 7 Dec 2026).
- [x] Real currency rates and date in `src/data/fx-rates.json` (3 Dec 2026: 160 yen and 5.55 reais per US dollar). Update them when the market moves.
- [x] Contact email `hello@fxexpert.com` in `src/config/site.ts` (confirmed 7 Dec 2026).
- [x] Real broker logos in `public/brand/brokers/`.
- [x] Team check of the 88-broker directory, in all languages (approved 14 Dec 2026). Corrections go in `src/data/directory/brokers.json`.
- [ ] After the first deploy, open `/api/geo` and check it answers with your country (Find a broker uses it).
