# Handoff 2026-11-03: auto $10 Antenna Adapter

Built on the live /quote page (md5 57fe4dfe6d2ed8ec1fd7d3217055cf01, 724,710 bytes, verified 2026-11-03).

## What changed
- Whenever an aftermarket head unit is on the quote (want-new radio, upgrade from aftermarket, Vinland/RDV vehicle screens, or any Stereos/Headunits item) and the customer is not on the keep-factory path, the quote auto-adds one line: "Antenna Adapter", SKU ANT, $10.00, qty 1. Mirrors how the factory path adds the LOC.
- It is removed automatically if the radio comes off the quote or the customer switches to keep-factory.
- Only one ever: any other line named "antenna adapter" is folded into the $10 auto line. Qty stays 1.
- It flows through the on-page summary, totals and the Web3Forms message like the LOC. Payload is still 14 keys.
- Code: new hwIsHeadUnitItem / hwSyncAntennaAdapter (called at the top of renderQuote); addItem tags radio lines with hwRadio.
- SEO tags, fixed step bar, 10-digit phone check unchanged.

## Files
| File | md5 | Bytes | Destination |
|---|---|---|---|
| index.html | 9cc6316ac42252216a68f79d519c05f6 | 726368 | public/quote/index.html |
| Hotwired-Quote-Builder.html | 9cc6316ac42252216a68f79d519c05f6 | 726368 | public/quote/Hotwired-Quote-Builder.html |
