# Handoff 2026-11-03 — radio-first (supersedes 2026-11-03-antenna-adapter)

Both files are identical: `index.html` and `Hotwired-Quote-Builder.html`
md5 `dd24c5fb96f97465538bf973b345c59d` · 732192 bytes · built on the antenna-adapter handoff (9cc6316a…), which was built on live 57fe4dfe…

## Included changes
1. **$10 auto Antenna Adapter** (from antenna-adapter handoff): any aftermarket radio / vehicle screen on the quote adds one $10 Antenna Adapter line; it comes off on keep-factory (LOC path unchanged).
2. **Radio first, then dash kit** (want-new + have-aftermarket → upgrade):
   - Old order: radio question → [early-Ford 4.2/8 ask] → kit ask → kit offer → [GM/F-150 screen ask] → radios → add path.
   - New order: radio question → [early-Ford ask / GM / F-150 screen ask] → **radios** → kit ask → kit offer → add path. Keep-factory card still goes to the LOC step.
   - Kit offer filters dash kits to the picked radio: 1-DIN radio → Single DIN / ISO kits (and kits that do both); 2-DIN radio → Double DIN kits (and both). Unlabeled kits always stay; oversize/floating/unknown radio → all kits; never filtered to empty.
   - Best fit (exact DIN size first) is pre-selected; Continue adds the ticked kit. Other fitting kits stay as options.
   - Vinland/RDV vehicle screens: dash-kit question still skipped (harness still optional). Fixed skip detection now that the screen is on the quote before the kit ask.
   - Changing the radio and coming back re-matches: earlier kit-step dash kits are dropped.
3. **Black-only dash kits**: a kit sold in colours suggests only the black version when that black SKU is on file (e.g. TOYK973MG → TOYK973, 108-TO2CHG → 108-TO2B, 99-xxxxHG/S/G/T/A/CHG → 99-xxxxB). Price follows the black kit. If no black exists, the row stays. Variants whose black twin lacks a built-in feature (climate / interface / info-center) are not swapped. 41 colour SKUs map to black in current data.

## Tests (headless, Web3Forms intercepted, 0 sends, 0 page errors)
- 2012 Tacoma Matte Black, 1-DIN JVC → only TOYK973 ($49.99) pre-selected; 2-DIN JVC → 108-TO2B ($61.99) pre-selected + TOYK973 option.
- 2012 Tacoma Charcoal Gloss → same black kits (TOYK973 / 108-TO2B), no MG/CHG.
- 2020 Silverado 8″ → RDV screen → kit ask hides dash kit (harness only).
- 2012 Tundra Vinland 10″ → dash kit skipped.
- Factory path → LOC; want-new keep-factory card → LOC; upgrade path → radios; back from radios → keep/upgrade.
- Antenna adapter $10 added with every aftermarket radio.

SEO tags, fixed step bar, 10-digit phone check, 14-key Web3Forms payload untouched. No prices in data/ changed.
