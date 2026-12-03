# Mobile Comparison — Data Sources

Generated 17 Nov 2026. Dataset: `phones.json` (40 phones, 12 brands).
No website was built and nothing was pushed to GitHub in this task.

## 1. Free APIs tested — none worked as a live data source

| API | Result | Evidence |
|---|---|---|
| azharimm/phone-specs-api — `https://api-mobilespecs.azharimm.dev/v2/` | DOES NOT WORK from here | `curl` to `/v2/`, `/v2/brands` and `/v2/apple_iphone_14-11861` (correct GSMArena ID, verified on GSMArena) all returned empty, 17 Nov 2026. `browser.open` on the same URL also failed. Open-source, no key, live-scrapes GSMArena — but the public instance appears down/dead. |
| FonoAPI — `https://fonoapi.freshpixl.com/v1/getdevice` | DOES NOT WORK from here | Token page `https://fonoapi.freshpixl.com/token/generate` and `getdevice?device=Galaxy S23&token=demo` both returned empty. Also its database was last updated **29 Mar 2019** — no iPhone 17, Galaxy S25, Pixel 10, etc. — so it is unusable for current phones even if it worked. |
| thechandrakant15/mobile-specs-api (GitHub) | NO LIVE INSTANCE | Open-source scraper (Node/TypeScript, 7 endpoints, no key). No public demo URL found — self-host only (default `localhost:4000`). |
| Sanjeevu-Tarun/gsmarena-dxomark-mobile-specs-api (GitHub) | NO LIVE INSTANCE | README states "No public API instance is provided — self-hosting is required". Adds DXOMark scores + press renders. |
| Railway demo — `phone-specs-api-production.up.railway.app` (200 phones, from a dev.to article, Aug 2026) | DEAD | `curl` to `/` and `/api/v1/specs/apple_iphone16promax` both returned `{"status":"error","code":404,"message":"Application not found"}`. |
| Smartphone DB (RapidAPI, 14,000+ devices) | NEEDS KEY | RapidAPI key required; free-tier limit not verified. Not callable without a key. |
| Mobile Phone Specs Database (RapidAPI) | NEEDS KEY | Basic free plan: **30 requests/month**; Pro $19/mo (150/day). Too low for a live site. |
| MobileAPI.dev | NEEDS KEY | Search/autocomplete/specs/images; API key required after signup; free-tier limits unverified. Site itself returns HTTP 200. |
| phonespecapi.com | NEEDS KEY | Free tier for development/low traffic; key required. Not tested (no key). |

**What was used instead:** specs were read directly from each phone's GSMArena spec page
(`https://www.gsmarena.com/<slug>-<id>.php`, fetched 17 Nov 2026 with a browser
User-Agent; brand pages + pagination used to find correct slugs — e.g. iPhone 17 Pro Max
is `apple_iphone_17_pro_max-13964`, NOT 14447 as guessed in the task brief).
Review summaries are the opening 1–2 sentences of the linked GSMArena review page.
**Caveat:** scraping GSMArena violates its Terms of Service. This dataset is a seed for
the site — verify/attribute it, and do not present it as an official feed. GSMArena
itself offers no official API.

**Other datasets checked:** `sksalapur/gsmarena-scraper` (`all_devices.json`, 2,751 phones,
scraped Aug 2025) — fields are misaligned (display_size holds contrast ratio, battery is
null, camera is "Photo / Video"), so it was used only to cross-check URLs, not as the
spec source. Kaggle GSMArena dataset is from 2017 and stale.

## 2. Per-phone sources

Specs + image + review for every phone come from its GSMArena spec page
(`specs_source_url` in `phones.json`) and its GSMArena review page
(`review.url`). Prices are US launch/list prices per storage tier, verified by web
search on 17 Nov 2026 — see `price_source_url` per phone. Full list:

- Apple iPhone 17 Pro Max — https://www.gsmarena.com/apple_iphone_17_pro_max-13964.php — prices $1,199/$1,399/$1,599/$1,999 (256GB/512GB/1TB/2TB)
- Apple iPhone 17 Pro — https://www.gsmarena.com/apple_iphone_17_pro-14049.php — $1,099/$1,299/$1,499
- Apple iPhone 17 — https://www.gsmarena.com/apple_iphone_17-14050.php — $799 (256GB only verified)
- Apple iPhone Air — https://www.gsmarena.com/apple_iphone_17_air-13502.php — $999 (256GB launch only verified)
- Apple iPhone 16 Pro Max — https://www.gsmarena.com/apple_iphone_16_pro_max-13123.php — $1,199 (256GB only verified)
- Apple iPhone 16 Pro — https://www.gsmarena.com/apple_iphone_16_pro-13315.php — $999/$1,099/$1,299 (128/256/512GB)
- Apple iPhone 16 — https://www.gsmarena.com/apple_iphone_16-13317.php — $799 (128GB only verified)
- Apple iPhone 15 Pro Max — https://www.gsmarena.com/apple_iphone_15_pro_max-12548.php — $1,199 (256GB only verified)
- Apple iPhone 15 — https://www.gsmarena.com/apple_iphone_15-12559.php — $799 (128GB only verified)
- Apple iPhone 14 — https://www.gsmarena.com/apple_iphone_14-11861.php — price unverified
- Samsung Galaxy S25 Ultra — https://www.gsmarena.com/samsung_galaxy_s25_ultra-13322.php — $1,299.99/$1,419.99/$1,659.99
- Samsung Galaxy S25 — https://www.gsmarena.com/samsung_galaxy_s25-13610.php — $799 (128GB only verified)
- Samsung Galaxy S24 Ultra — https://www.gsmarena.com/samsung_galaxy_s24_ultra-12771.php — $1,299.99 (256GB only verified)
- Samsung Galaxy S24 — https://www.gsmarena.com/samsung_galaxy_s24-12773.php — $799 (128GB only verified)
- Samsung Galaxy S23 Ultra — https://www.gsmarena.com/samsung_galaxy_s23_ultra-12024.php — $1,199 (256GB only verified)
- Samsung Galaxy S23 — https://www.gsmarena.com/samsung_galaxy_s23-12082.php — $799 (128GB only verified)
- Samsung Galaxy A56 — https://www.gsmarena.com/samsung_galaxy_a56-13603.php — $499.99/$549.99 (128/256GB)
- Samsung Galaxy A55 — https://www.gsmarena.com/samsung_galaxy_a55-12824.php — price unverified (not sold in US)
- Google Pixel 10 Pro — https://www.gsmarena.com/google_pixel_10_pro_5g-13987.php — $999/$1,099/$1,219/$1,449
- Google Pixel 10 — https://www.gsmarena.com/google_pixel_10_5g-13979.php — $799 (128GB only verified)
- Google Pixel 9 Pro — https://www.gsmarena.com/google_pixel_9_pro-13218.php — $999/$1,099/$1,219/$1,449
- Google Pixel 9 — https://www.gsmarena.com/google_pixel_9-13219.php — $799/$899 (128/256GB)
- Google Pixel 8a — https://www.gsmarena.com/google_pixel_8a-12937.php — $499 (128GB only verified)
- Xiaomi 15 Ultra — https://www.gsmarena.com/xiaomi_15_ultra-13657.php — price unverified (not sold in US)
- Xiaomi 15 — https://www.gsmarena.com/xiaomi_15-13472.php — price unverified (not sold in US)
- Xiaomi Redmi Note 13 Pro — https://www.gsmarena.com/xiaomi_redmi_note_13_pro-12581.php — price unverified
- OnePlus 13 — https://www.gsmarena.com/oneplus_13-13477.php — $899/$999 (256/512GB)
- OnePlus 12 — https://www.gsmarena.com/oneplus_12-12725.php — price unverified (sources conflict: $799 vs $899)
- Oppo Find X8 Pro — https://www.gsmarena.com/oppo_find_x8_pro-13467.php — price unverified (not sold in US)
- Oppo Find X8 — https://www.gsmarena.com/oppo_find_x8-13407.php — price unverified (not sold in US)
- Vivo X200 Pro — https://www.gsmarena.com/vivo_x200_pro-13410.php — price unverified (not sold in US)
- Vivo X200 — https://www.gsmarena.com/vivo_x200-13433.php — price unverified (not sold in US)
- Realme GT 7 Pro — https://www.gsmarena.com/realme_gt_7_pro-13470.php — price unverified (not sold in US)
- Realme GT 7 — https://www.gsmarena.com/realme_gt_7_5g-13863.php — price unverified (not sold in US)
- Huawei Pura 70 Ultra — https://www.gsmarena.com/huawei_pura_70_ultra-12940.php — price unverified (not sold in US)
- Motorola Edge 50 Ultra — https://www.gsmarena.com/motorola_edge_50_ultra-12919.php — $649 (512GB, single secondary source — re-verify)
- Motorola Edge 50 — https://www.gsmarena.com/motorola_edge_50-13231.php — price unverified
- Nothing Phone 3 — https://www.gsmarena.com/nothing_phone_(3)_5g-13969.php — $799/$899 (256/512GB)
- Nothing Phone 2 — https://www.gsmarena.com/nothing_phone_(2)-12386.php — price unverified
- Sony Xperia 1 VI — https://www.gsmarena.com/sony_xperia_1_vi-13003.php — price unverified in USD (€1,399 MSRP per PhoneArena)

Images: all 40 image URLs are GSMArena `fdn2.gsmarena.com/vv/bigpic/...` URLs taken from
each phone's spec page — real phone images, hotlinked from GSMArena's CDN. For production,
download and self-host them (hotlinking can break / is not ideal).

## 3. What is verified vs unverified

- **Fully verified (specs + image + review + at least one price tier): 24 of 40 phones.**
- **Specs + image + review, price unverified: 16 phones** — iPhone 14, Galaxy A55,
  Xiaomi 15 Ultra, Xiaomi 15, Redmi Note 13 Pro, OnePlus 12, Oppo Find X8 Pro,
  Oppo Find X8, Vivo X200 Pro, Vivo X200, Realme GT 7 Pro, Realme GT 7,
  Huawei Pura 70 Ultra, Motorola Edge 50, Nothing Phone 2, Sony Xperia 1 VI.
  Their `prices` arrays are empty and `prices_note` says why — never invent a price.
- **Reviews: 40 of 40** — every phone has a real GSMArena review URL and the opening
  1–2 sentences of that review. No star rating or score is included (GSMArena reviews
  do not give a single numeric score — none was invented).
- **Display refresh rate: 37 of 40** have a refresh rate extracted from the Display Type
  field; 3 are null (not stated on the spec page in that form).
- **Prices are US launch/list prices, not current prices.** Several 2025 models have
  since been discounted or discontinued (e.g. iPhone 17 Pro/Pro Max discontinued by
  Apple on 9 Sep 2026; iPhone 17's price was raised $799 → $899 the same day).
  `gsmarena_price_listed` in the JSON is GSMArena's current retail snapshot on the
  spec page — it is NOT a launch price and should not be shown as one.
- **Coverage gaps:** only 40 phones (the most-compared 2023–2025 flagships/mid-range).
  No iPhone 18 series, Galaxy S26 series, or Pixel 11 series (released Aug–Sep 2026,
  after the Aug 2025 dataset and not in the target list). No Sony phones beyond Xperia 1 VI.
  Expanding to "every mobile" needs the same pipeline run over full brand lists
  (GSMArena brand pages paginate, e.g. Samsung has 29 pages) — or a paid API key.

## 4. Batch 2 — 10 new phones added 18 Nov 2026 (40 → 50 phones)

Same method as batch 1: specs read directly from each phone's GSMArena spec page
(brand pages + pagination to find correct slugs), review summary = opening 1–2
sentences of the linked GSMArena review, prices = US launch/list prices per storage
tier verified by web search on 18 Nov 2026. All 10 new image URLs were verified
live by GET (HTTP 200) on 18 Nov 2026.

- Apple iPhone 16e — https://www.gsmarena.com/apple_iphone_16e-13395.php — prices $599/$699/$899 (128/256/512GB, 8GB RAM); review https://www.gsmarena.com/apple_iphone_16e-review-2805.php — price source https://www.the-tech-guide.com/iphone-16e-review/ — note: discontinued by Apple 2 Mar 2026, replaced by iPhone 17e
- Samsung Galaxy S25 FE — https://www.gsmarena.com/samsung_galaxy_s25_fe_5g-14042.php — prices $649.99/$709.99 (128/256GB, 8GB RAM); review https://www.gsmarena.com/samsung_galaxy_s25_fe-review-2880.php
- Samsung Galaxy A36 — https://www.gsmarena.com/samsung_galaxy_a36-13497.php — prices $399.99 (128GB, 6GB RAM, launch Mar 2025) / $474.99 (256GB, 8GB RAM, later Samsung US listing, not launch price); review https://www.gsmarena.com/samsung_galaxy_a36-review-2814.php
- Samsung Galaxy Z Fold 7 — https://www.gsmarena.com/samsung_galaxy_z_fold7-13826.php — prices $1,999.99/$2,119.99/$2,419.99 (256/512GB 12GB RAM, 1TB 16GB RAM, launch Jul 2025); review https://www.gsmarena.com/samsung_galaxy_z_fold7-review-2856.php — note: Samsung later raised the 512GB/1TB US prices by $80 (Apr 2026); launch prices shown
- Google Pixel 9a — https://www.gsmarena.com/google_pixel_9a-13478.php — prices $499/$599 (128/256GB, 8GB RAM); review https://www.gsmarena.com/google_pixel_9a-review-2825.php
- OnePlus 13R — https://www.gsmarena.com/oneplus_13r-13548.php — price $599.99 (256GB, 12GB RAM — the only US configuration); review https://www.gsmarena.com/oneplus_13r-review-2778.php
- Xiaomi Redmi Note 14 Pro — https://www.gsmarena.com/xiaomi_redmi_note_14_pro-13355.php — price unverified (not officially sold in the US; Xiaomi Global suggested USD 399 for the global Pro 5G variant, but the GSMArena page used here is the Sep 2024 model, announced 26 Sep 2024, Dimensity 7300 Ultra / 5500 mAh — do not present $399 as its US launch price) — **no GSMArena expert review exists for this model** (spec page links only to the user-opinions page), so `review` is null
- Motorola Edge 60 — https://www.gsmarena.com/motorola_edge_60-13779.php — price unverified (not officially sold in the US; launch price €429 in Europe); review https://www.gsmarena.com/motorola_edge_60-review-2831.php — battery is market-dependent (5200 mAh global / 5500 mAh China, India); the global 5200 mAh figure is recorded
- Nothing Phone 3a — https://www.gsmarena.com/nothing_phone_(3a)-13672.php — price $379 (256GB, 12GB RAM only, sold in the US only through Nothing's Beta Program); review https://www.gsmarena.com/nothing_phone_3a-review-2811.php — note: the first brand-page lookup missed this phone because the scraper's URL regex did not allow parentheses in `nothing_phone_(3a)-13672.php`; fetched by direct verified URL instead
- Vivo X200 FE — https://www.gsmarena.com/vivo_x200_fe_5g-13847.php — price unverified (no confirmed official US retail launch; India from ₹54,999, Europe about €799; US listings conflict $537–$759 and are imports/estimates); review https://www.gsmarena.com/vivo_x200_fe-review-2850.php — battery is market-dependent (6500 mAh global / 5300 mAh Austria only); the global 6500 mAh figure is recorded

**Batch 2 totals: 10 of 10 added, 0 skipped. 7 of 10 have verified prices (16e, S25 FE, A36, Z Fold 7, Pixel 9a, 13R, Phone 3a); 3 have empty `prices[]` with a note (Redmi Note 14 Pro, Edge 60, X200 FE). 9 of 10 have a GSMArena review; Redmi Note 14 Pro has none. Overall dataset is now 50 phones, 12 brands; 31 of 50 have verified prices, 49 of 50 have a review. iPhone 16e display refresh rate is null (GSMArena does not state Hz in its Display Type field for this phone — 60 Hz was not invented).**

## 5. Batch 3 — 20 new phones gathered 2 Dec 2026 (50 → 70 phones, data only — NOT yet merged into phones.json, NOT rebuilt, NOT pushed)

Same method as batches 1–2, run in 4 parallel groups of 5 (data gathering only): specs read directly from each phone's GSMArena spec page, review summary = opening 1–2 sentences of the linked GSMArena review, prices = US launch/list prices per storage tier verified by web search on 2 Dec 2026. Output file: `phones_batch3.json` (20 phones, same schema as `phones.json`, all ids verified unique and not colliding with the existing 50). Verified by re-read + type checks on 2 Dec 2026: all 20 have a GSMArena image URL, integer battery/weight, and a spec-page URL.

- Apple iPhone 13 — https://www.gsmarena.com/apple_iphone_13-11103.php — prices $799/$899/$1,099 (128/256/512GB, 4GB RAM, launch Sep 2021); review https://www.gsmarena.com/apple_iphone_13-review-2325.php — price source https://swappa.com/blog/how-much-does-an-iphone-13-cost/ — refresh rate null (GSMArena states no Hz — 60 Hz not invented)
- Apple iPhone 14 Pro — https://www.gsmarena.com/apple_iphone_14_pro-11860.php — prices $999/$1,099/$1,299/$1,499 (128GB/256GB/512GB/1TB, 6GB RAM, launch Sep 2022); review https://www.gsmarena.com/apple_iphone_14_pro-review-2480.php — price source https://www.laptopmag.com/features/iphone-14-vs-iphone-14-pro
- Apple iPhone 15 Pro — https://www.gsmarena.com/apple_iphone_15_pro-12557.php — prices $999/$1,099/$1,299/$1,499 (128GB/256GB/512GB/1TB, 8GB RAM, launch Sep 2023); review https://www.gsmarena.com/apple_iphone_15_pro-review-2620.php — price source https://9to5mac.com/2023/09/15/iphone-15-and-iphone-15-pro-now-available-for-pre-order/
- Google Pixel 10 Pro XL — https://www.gsmarena.com/google_pixel_10_pro_xl_5g-13988.php — prices $1,199/$1,319/$1,549 (256GB/512GB/1TB, 16GB RAM, launch Aug 2025); review https://www.gsmarena.com/google_pixel_10_pro_xl-review-2881.php — price source https://www.phonearena.com/phones/Google-Pixel-10-Pro-XL_id12719
- Samsung Galaxy S25+ — https://www.gsmarena.com/samsung_galaxy_s25+-13609.php — prices $999.99/$1,119.99 (256/512GB, 12GB RAM, launch Jan/Feb 2025); review https://www.gsmarena.com/samsung_galaxy_s25_plus-review-2795.php — price source https://blog.rottenwifi.com/galaxy-s25-lineup-specs-u-s-launch-prices-and-what-changed/ (citing Samsung US MSRP)
- Samsung Galaxy Z Flip 7 — https://www.gsmarena.com/samsung_galaxy_z_flip7-13712.php — prices $1,099.99/$1,219.99 (256/512GB, 12GB RAM, launch Jul 2025); review https://www.gsmarena.com/samsung_galaxy_z_flip7-review-2857.php — note: AndroidHeadlines lists 512GB at $1,199.99; $1,219.99 chosen per Samsung's March 2026 MSRP sheet + 3 other sources — display protection null (no Protection row for main display; cover display is Gorilla Glass Victus 2, noted in size_raw)
- Google Pixel 9 Pro XL — https://www.gsmarena.com/google_pixel_9_pro_xl-13217.php — prices $1,099/$1,199/$1,319/$1,549 (128GB/256GB/512GB/1TB, 16GB RAM, launch Aug 2024); review https://www.gsmarena.com/google_pixel_9_pro_xl-review-2738.php
- Google Pixel 10 Pro Fold — https://www.gsmarena.com/google_pixel_10_pro_fold-14014.php — prices $1,799/$1,919/$2,149 (256GB/512GB/1TB, 16GB RAM, launch Oct 2025); **no GSMArena expert review exists for this phone** (no review link on spec page; only news/user opinions), so `review` is null — display protection null (no Protection row for main display; cover display is Victus 2, noted in size_raw)
- OnePlus 15 — https://www.gsmarena.com/oneplus_15_5g-14206.php — prices $899.99/$999.99 (12GB/256GB, 16GB/512GB — only US configs, launch Oct 2025); review https://www.gsmarena.com/oneplus_15-review-2898.php — note: US sales delayed by FCC hold during 2025 government shutdown (pre-orders Dec 4, 2025); spec page says OxygenOS 17 / 120W while review box says ColorOS 16 and some US coverage says 80W wired for US model — spec-page values used, discrepancy flagged in report only
- OnePlus 12R — https://www.gsmarena.com/oneplus_12r-12727.php — prices $499.99/$599.99 (8GB/128GB, 16GB/256GB — only US configs, launch Feb 2024); review https://www.gsmarena.com/oneplus_12r-review-2665.php — later permanently cut to $399/$499; launch prices recorded
- Xiaomi 15 Pro — https://www.gsmarena.com/xiaomi_15_pro-13473.php — price unverified (China-only model, not sold in the US; GSMArena lists "About 690 EUR") — **no GSMArena expert review exists for this phone** (no review link; only news/polls/user opinions), so `review` is null — note: real GSMArena ID is 13473 (not 13523 as guessed in the brief); display protection is "Shatterproof glass (2024 gen)"
- Xiaomi Redmi Note 14 Pro+ (Global) — https://www.gsmarena.com/xiaomi_redmi_note_14_pro+_5g_(global)-13612.php — price unverified (not officially sold in the US); review https://www.gsmarena.com/xiaomi_redmi_note_14_pro_plus-review-2788.php — global variant (model 24115RA8EG, announced 2025-01-10); spec page lists a 512GB/16GB variant the review's spec-glance omits — spec page used
- Xiaomi Poco F7 Pro — https://www.gsmarena.com/xiaomi_poco_f7_pro-13724.php — price unverified (not officially sold in the US; global launch $499/$549 recorded only in `prices_note`, not as a US price); review https://www.gsmarena.com/poco_f7_pro-review-2813.php
- Nothing Phone 3a Pro — https://www.gsmarena.com/nothing_phone_(3a)_pro-13649.php — price $459 (12GB/256GB, sold in the US only through Nothing's Beta Program, Mar 2025); review https://www.gsmarena.com/nothing_phone_3a_pro-review-2809.php — price source https://www.notebookcheck.net/Nothing-Phone-3a-series-makes-its-way-to-the-US-with-a-379-starting-price.972258.0.html (corroborated by PhoneArena)
- Motorola Edge 60 Pro — https://www.gsmarena.com/motorola_edge_60_pro-13815.php — price unverified (not officially sold in the US; US marketplace listings ~$490 are import/grey-market, not a launch price); review https://www.gsmarena.com/motorola_edge_60_pro-review-2829.php — spec page lists a 512GB/16GB variant the review's spec-glance omits — spec page used
- Motorola Razr 2025 — https://www.gsmarena.com/motorola_razr_2025-13824.php — price $699.99 (256GB/8GB, the only US config, launch May 2025); review https://www.gsmarena.com/motorola_razr_2025_razr_60-review-2842.php — price source https://www.tomsguide.com/phones/motorola-phones/motorola-razr-2025-review — US page used; also sold as Razr 60 outside North America (motorola_razr_60-13749.php) — display protection null (no Protection field for main display; cover display 3.6" AMOLED 90Hz noted in size_raw)
- Vivo X200 Ultra — https://www.gsmarena.com/vivo_x200_ultra-13762.php — price unverified (China-only launch Apr 2025, not sold in the US; grey-market ~$899 not a launch price); review https://www.gsmarena.com/vivo_x200_ultra-review-2835.php
- Oppo Find X9 Pro — https://www.gsmarena.com/oppo_find_x9_pro-14094.php — price unverified (not officially sold in the US — Oppo sells no phones in the US; import listings $721–$1,825 vary too widely); review https://www.gsmarena.com/oppo_find_x9_pro-review-2894.php
- Realme GT 8 Pro — https://www.gsmarena.com/realme_gt_8_pro-14245.php — price unverified (not officially sold in the US; aggregator "US prices" conflict $549–$1,159, all imports); review https://www.gsmarena.com/realme_gt_8_pro-review-2903.php
- Sony Xperia 1 VII — https://www.gsmarena.com/sony_xperia_1_vii_5g-13843.php — price $1,499.99 (512GB/12GB, sold unlocked by Sony US, Jun 2025); review https://www.gsmarena.com/sony_xperia_1_vii-review-2828.php — price source https://us.smartprix.com/mobiles/sony-xperia-1-vii-12gb-ram-512gb-ppd1g3yongjg — 256GB US price NOT verified (only an aggregator listing, out of stock), excluded and flagged in `prices_note`

**Batch 3 totals: 20 of 20 gathered, 0 skipped. 13 of 20 have verified US prices (iPhone 13, 14 Pro, 15 Pro, Pixel 10 Pro XL, S25+, Z Flip 7, Pixel 9 Pro XL, Pixel 10 Pro Fold, OnePlus 15, OnePlus 12R, Phone 3a Pro, Razr 2025, Xperia 1 VII); 7 have empty `prices[]` with a note (Xiaomi 15 Pro, Redmi Note 14 Pro+, Poco F7 Pro, Edge 60 Pro, X200 Ultra, Find X9 Pro, GT 8 Pro — all not officially sold in the US). 18 of 20 have a GSMArena review; Pixel 10 Pro Fold and Xiaomi 15 Pro have none (`review: null`). Once merged, the dataset will be 70 phones; 44 of 70 with verified prices, 67 of 70 with a review. Foldables (Z Flip 7, Pixel 10 Pro Fold, Razr 2025) have `display.protection: null` — GSMArena lists no Protection row for their main displays; cover-display glass is noted in `size_raw`. OnePlus 15 (165Hz) and Realme GT 8 Pro (144Hz) are the first non-120Hz refresh rates in the dataset.**
