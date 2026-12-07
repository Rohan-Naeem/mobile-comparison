# Batch 8 — sources (phones 151–170), 7 Dec 2026

All specs from GSMArena spec pages, scraped 7 Dec 2026 with a stdlib-only
scraper (bs4 is not installed in this VM; `scrape_batch8.py` uses
html.parser — output shape identical to batches 6/7). Review summaries are
the opening 1–2 sentences of the linked GSMArena review. US launch prices
hand-verified by web search 7 Dec 2026; empty prices[] = not officially
sold in the US, nothing invented. 20/20 images HEAD 200 (fdn2.gsmarena.com).
20/20 with GSMArena reviews. Spec spot-checks (chipset/battery/display
size) passed for all 20 against known values.

## Phones

| # | Phone | GSMArena spec page | GSMArena review | US price (verified) |
|---|-------|--------------------|-----------------|---------------------|
| 151 | Apple iPhone XR | apple_iphone_xr-9320.php | iphone_xr-review-1842.php | 64GB $749 / 128GB $799 / 256GB $899 (MacRumors preorder article, Oct 2018) |
| 152 | Apple iPhone XS | apple_iphone_xs-9318.php | iphone_xs-review-1827.php | 64GB $999 / 256GB $1149 / 512GB $1349 (MacRumors, Sep 2018) |
| 153 | Apple iPhone XS Max | apple_iphone_xs_max-9319.php | iphone_xs_max-review-1829.php | 64GB $1099 / 256GB $1249 / 512GB $1449 (MacRumors, Sep 2018) |
| 154 | Samsung Galaxy S21 5G | samsung_galaxy_s21_5g-10626.php | samsung_galaxy_s21-review-2218.php | 128GB $799.99 / 256GB $849.99 (AndroidCrunch, Jan 2021) |
| 155 | Samsung Galaxy S21 Ultra 5G | samsung_galaxy_s21_ultra_5g-10596.php | samsung_galaxy_s21_ultra-review-2219.php | 128GB/12GB $1199.99 / 256GB/12GB $1249.99 / 512GB/16GB $1379.99 (AndroidCrunch, Jan 2021) |
| 156 | Samsung Galaxy Note 20 Ultra 5G | samsung_galaxy_note20_ultra_5g-10261.php | samsung_galaxy_note20_ultra_5g-review-2149.php | 128GB/12GB $1299.99 / 512GB/12GB $1449.99 (Android Authority, Aug 2020; US has no 256GB) |
| 157 | Samsung Galaxy A53 5G | samsung_galaxy_a53_5g-11268.php | samsung_galaxy_a53_5g-review-2406.php | 128GB/6GB $449.99 (XDA, Apr 2022; only US config) |
| 158 | Samsung Galaxy Z Fold 3 5G | samsung_galaxy_z_fold3_5g-10906.php | samsung_galaxy_z_fold3_5g-review-2303.php | 256GB $1799.99 / 512GB $1899.99 (PhoneArena MSRP, Aug 2021) |
| 159 | Google Pixel 5 | google_pixel_5-10386.php | google_pixel_5-review-2185.php | 128GB $699 (Android Central, Oct 2020) |
| 160 | Google Pixel 4a | google_pixel_4a-10123.php | google_pixel_4a-review-2148.php | 128GB $349 (Android Central, Aug 2020) |
| 161 | OnePlus 9 Pro | oneplus_9_pro-10806.php | oneplus_9_pro-review-2241.php | 128GB/8GB $969 / 256GB/12GB $1069 (PhoneArena, Mar 2021) |
| 162 | OnePlus 8 Pro | oneplus_8_pro-9919.php | oneplus_8_pro_review-review-2106.php | 128GB/8GB $899 / 256GB/12GB $999 (PhoneArena, Apr 2020) |
| 163 | Xiaomi 12 | xiaomi_12-11285.php | xiaomi_12-review-2393.php | — not sold in the US |
| 164 | Xiaomi Poco F5 | xiaomi_poco_f5-12258.php | poco_f5-review-2568.php | — not sold in the US |
| 165 | Oppo Find X6 Pro | oppo_find_x6_pro-12105.php | oppo_find_x6_pro-review-2551.php | — not sold in the US |
| 166 | Vivo X90 Pro | vivo_x90_pro-11989.php | vivo_x90_pro-review-2530.php | — not sold in the US |
| 167 | Sony Xperia 1 IV | sony_xperia_1_iv-11521.php | sony_xperia_1_iv-review-2419.php | 512GB/12GB $1599.99 (Notebookcheck, Sep 2022; only US config) |
| 168 | Realme GT 5 Pro | realme_gt5_pro-12646.php | realme_gt5_pro-review-2649.php | — not sold in the US |
| 169 | Xiaomi Redmi Note 12 Pro 5G | xiaomi_redmi_note_12_pro-11955.php | xiaomi_redmi_note_12_pro-review-2548.php | — not sold in the US |
| 170 | Motorola Razr 2024 | motorola_razr_2024-13214.php | motorola_razr_50_razr_2024-review-2735.php | 256GB/8GB $699.99 (Notebookcheck, Jul 2024; only US config; US Razr 2024 = international Razr 50) |

## Notes / caveats

- **Moto G Power 5G (2024) was DROPPED and replaced by the Razr 2024.**
  GSMArena lists it as "Moto G Power (2024)" (motorola_moto_g_power_5g_(2024)-12867.php,
  found via the compare page idPhone1=12867) and the spec page has NO review
  link — GSMArena never published a full review of it. Since every phone
  needs a review, it was swapped for the Razr 2024 (reviewed, US price
  verified). Its $299.99 US launch price had already been verified by search
  but was not used.
- **Redmi Note 12 Pro 5G:** GSMArena's canonical page is titled "Redmi Note
  12 Pro" (11955, announced Oct 2022 China) and covers the international 5G
  model too (International 4G/5G bands listed in its Network section). The
  review (2548) is of the global model. Display name kept as
  "Xiaomi Redmi Note 12 Pro 5G" (the global marketing name; a separate
  "Redmi Note 12 Pro 4G" page exists, so the 5G suffix disambiguates).
- **Realme GT 5 Pro:** GSMArena spells it "GT5 Pro" (no space) — that's why
  the brand-page search missed it. Direct URL realme_gt5_pro-12646.php
  (id from the GSMArena compare page).
- **iPhone XR / Xperia 1 IV review summaries:** the review pages open with a
  later "Update, ..." note; the summary was re-extracted from the first
  non-update paragraph (the genuine review opening).
- **S21 / S21 Ultra / Note 20 Ultra chipsets:** GSMArena lists dual chipsets
  (Exynos international / Snapdragon USA) concatenated in the Chipset cell;
  stored verbatim, not split or invented. Prices are the US (Snapdragon)
  launch prices.
- **OnePlus 8 Pro review URL** contains GSMArena's own slug quirk:
  oneplus_8_pro_review-review-2106.php (recorded as-is, returns 200).
- **Z Fold 3 / Razr 2024 cover displays:** cover-display info lives in
  display.size_raw (same known limitation as prior foldables — the Display
  row on phone pages shows the main display only).
- Price source URLs per phone are in `phones_batch8.json`
  (`price_source_url` / `prices_note`).
