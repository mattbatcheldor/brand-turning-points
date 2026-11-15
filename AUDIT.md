# Portfolio link and image audit

Audit date: 15 November 2026.

## Coverage

- Checked all seven editions, the Edition 01 redirect and the searchable index on each site.
- Checked 688 distinct external URLs across the two sites, including destination titles and redirects.
- Downloaded and decoded all 225 published raster images across the two sites. All were valid; four SVG flags were checked separately.
- All 18 published archive pages matched the current source before editing.
- No missing local image paths or broken internal anchors were found.
- Thumbnail URLs now include a fingerprint of the image bytes. Replacing an image changes its URL automatically and avoids stale browser caches.
- Added `python3 src/audit.py` to check generated internal links, anchors, case counts and image fingerprints before publication.

## Corrected destinations

| Case | Field | Previous destination | Replacement |
| --- | --- | --- | --- |
| British Airways | impact_source | https://dandad.org/en/d-ad-ba-magic-of-flying-case-study-insights | [See the D&AD record](https://www.dandad.org/insights/awards/ba-magic-of-flying-case-study-insights) |
| ING | impact_source | https://sites.wpp.com/wppedcream/2016/dim/the_next_rembrandt | [See the agency case study · VML](https://www.vml.com/work/next-rembrandt) |
| Gap | impact_source | https://money.cnn.com/2010/10/12/news/companies/gap_logo/index.htm | [Read Gap’s announcement restoring the classic logo](https://www.gapinc.com/en-us/articles/2010/10/gap-listens-to-customers-and-will-keep-classic-blu) |
| MINI | impact_source | https://www.press.bmwgroup.com/global/article/detail/T0259508EN/mini-celebrates-15-years-of-premium-driving-fun-made-in-oxford | [Read the 15-year milestone · BMW release via British Built Cars](https://www.britishbuiltcars.co.uk/News/article/624/April%202016/MINI%20celebrates%2015%20years%20of%20successful%20production%20at%20Plant%20Oxford) |

## Verification limits

HTTP success alone does not prove that every publisher page still contains the expected media. YouTube oEmbed checks verify video identity and availability, not playback in every country or permission to embed.

The following external URLs returned an access restriction, server failure or timeout during the audit. These are recorded separately from confirmed broken links; publisher restrictions are not evidence that the destination is wrong. Sources with confirmed replacement destinations are omitted.

| URL | Automated result |
| --- | --- |
| https://www.patagonia.com/blog/wp-content/uploads/2016/07/nyt_11-25-11.pdf | 403 |
| https://community.apg.org.uk/fileUploads/2015/Always_59.pdf | 503 |
| https://adage.com/article/special-report-cannes-lions/microsofts-xbox-adaptive-controller-wins-cannes-grand-prix-brand-experience-and-activation/2179131/ | 403 |
| https://telephonicyouth.co.uk/exhibitions/ | 403 |
| https://telephonicyouth.co.uk/wp-content/uploads/2024/07/018.mp4 | 403 |
| https://www.cnbc.com/2018/02/23/kfc-issues-tongue-in-cheek-apology-after-uk-chicken-shortage-causes-restaurant-closures.html | 403 |
| https://monocle.com/magazine/issues/4/top-of-the-flops | 403 |
| https://www.businessoffashion.com/news/china/how-singles-day-in-china-became-the-biggest-shopping-spree/ | 403 |
| https://www.freemalaysiatoday.com/category/business/2018/11/11/a-look-back-at-singles-day-how-shopathon-has-grown-since-2009 | 403 |
| https://japantoday.com/category/business/nestle-japan-post-to-launch-kit-kat-postage-for-university-candidates | 403 |
| https://www.bloomberg.com/news/articles/2015-05-14/swedish-oat-milk-producer-benefits-from-dairy-industry-lawsuit | 403 |
