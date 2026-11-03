# dash-mod (2026-11-03)

Built on the live `final` page (md5 `041595124a376939c187da3fea49b9b5`, 804600 bytes).

This page adds a friendly customer note when the chosen dash kit needs dash modification. The note shows on the dash-kit card, on the quote summary line, and in the emailed and Web3Forms quote text, inside the existing `message` field. The payload still has 14 keys.

Data comes from the fitment flag `mod` in data/vehicles/vehicles.compact.json (commit 794023d, already live on the CDN):
- `required` shows: "Note: This dash kit requires minor dash modification for a proper fit. Our installers will handle this during install."
- `possible` shows: "Note: This dash kit may require minor dash modification depending on your radio. Our installers will handle this during install."

When the page swaps a colour variant to the black kit, the black kit's flag goes with it. No other logic changed.

| File | md5 | Bytes | Destination |
|---|---|---|---|
| index.html | e0915c4ad681b78d27cd9f8276efe66e | 805777 | public/quote/index.html |
| Hotwired-Quote-Builder.html | e0915c4ad681b78d27cd9f8276efe66e | 805777 | public/quote/Hotwired-Quote-Builder.html |

The two files are byte-identical twins. Tested headless with Web3Forms intercepted:
- Corvette 1990-96 (99-3051): required note shown.
- Escape 2013-18 4.2" (99-5833B): required note shown.
- Escape 8" (107-FD11): possible note shown.
- Camry 2015-17: no note.
