# final (2026-11-03)

Supersedes `radio-first` and includes everything in it: $10 auto Antenna Adapter, customer picks the radio before the dash kit, DIN-matched kits, and black-only kit colours.

What changed since radio-first:
- **Black-only kit fix.** A bare root SKU counts as the black kit only when its description says black (list in `HW_BARE_BLACK`). A swap only happens when the black SKU is listed for that same vehicle row. This stops 95-7605A from becoming the silver kit, 99-7807T from becoming the gray kit, TOYK972S from swapping, and 99-5825S from swapping to a different Fiesta kit.
- **Fallback catalog rebuilt.** The built-in fallback CATALOG was rebuilt from data/catalog/catalog.json (commit 4ad7c67), 789 items. It is used only if the CDN fails.
- **Data is already live on the CDN.** Commit 4ad7c67 carries the 2026-11-03 install-part prices, AXSWC replaced by AXSWC-2, the dropped discontinued and unpriced kits, and the hidden speaker adapters, reverse antenna adapters and additional parts.

| File | md5 | Bytes | Destination |
|---|---|---|---|
| index.html | 041595124a376939c187da3fea49b9b5 | 804600 | public/quote/index.html |
| Hotwired-Quote-Builder.html | 041595124a376939c187da3fea49b9b5 | 804600 | public/quote/Hotwired-Quote-Builder.html |

The two files are byte-identical twins. Tested in headless Chrome with Web3Forms intercepted: no page errors, all data loaded from the CDN-style base, 14-key payload, 10-digit phone check, SEO tags present.
