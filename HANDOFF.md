# How this repo hands changes to the HW site (hotwiredcaraudio-site)

This repo is where the HW quote-builder bot leaves finished deliverables. The HW Grok Build chat pulls them from here, builds, and pushes to the site repo. Richard presses Publish.

## Flow

1. The bot commits the deliverable to this repo under `handoff/<YYYY-MM-DD>-<name>/`.
2. Richard pastes the prompt below into the HW Grok Build chat.
3. The chat pulls this repo, builds, and pushes to `hotwiredcaraudio-site`.
4. Richard presses Publish.
5. The bot verifies the live md5 and byte count.

## Current handoff

Pending: `dash-mod`, in `handoff/2026-11-03-dash-mod/` (see the README.md in that folder). Adds the dash-modification note on the kit card, the quote line and the quote text. md5 `e0915c4ad681b78d27cd9f8276efe66e`, 805777 bytes. Built on the live `final` page (md5 `041595124a376939c187da3fea49b9b5`, 804600 bytes).

Previous: final, `handoff/2026-11-03-final/`, md5 `041595124a376939c187da3fea49b9b5`, 804600 bytes, live.

Superseded (not published): radio-first, `handoff/2026-11-03-radio-first/`, md5 `dd24c5fb96f97465538bf973b345c59d`.

Superseded (not published): antenna-adapter, `handoff/2026-11-03-antenna-adapter/`, md5 `9cc6316ac42252216a68f79d519c05f6`.

Previous: rename-allsiterepos, md5 `57fe4dfe6d2ed8ec1fd7d3217055cf01`, 724,710 bytes, live. Folder `handoff/2026-10-28-rename-allsiterepos/`.

Before that: bundle8 (`handoff/2026-10-28-bundle8/`), bundle7 (`handoff/2026-10-28-bundle7/`).

The site repo is a full app. Static pages live under `public/`.

| Files (in `handoff/2026-11-03-dash-mod/`) | md5 | Bytes | Destination in `hotwiredcaraudio-site` | Status |
|---|---|---|---|---|
| `index.html` | `e0915c4ad681b78d27cd9f8276efe66e` | 805777 | `public/quote/index.html` | staged, waiting for PULL |
| `Hotwired-Quote-Builder.html` | `e0915c4ad681b78d27cd9f8276efe66e` | 805777 | `public/quote/Hotwired-Quote-Builder.html` | staged, waiting for PULL |

The two quote-builder files are byte-identical twins, so both rows carry the same md5 and byte count.

## Ready-to-paste prompt for the HW Grok Build chat

````markdown
Pull the latest main from allsiterepos/hotwired-car-audio-quote-catalog.

Copy these files from handoff/<folder>/ into hotwiredcaraudio-site, byte-for-byte (no editing, merging, or regenerating):
- handoff/<folder>/<file 1>  ->  <destination path 1>
- handoff/<folder>/<file 2>  ->  <destination path 2>

Confirm the md5 of each copied file matches:
- <file 1>: <md5 1> (<bytes 1> bytes)
- <file 2>: <md5 2> (<bytes 2> bytes)

Commit and push to hotwiredcaraudio-site, then say "ready to publish".
````

## Rules

- The catalog data (`data/catalog/`, `img/products/`) is NOT part of handoffs. It keeps going live through jsDelivr.
- Keep the SEO tags, the fixed step bar, the 10-digit phone check, and the 14-key Web3Forms payload.
- The bot never pushes into the site repo itself.
- Always list md5 and bytes for every file.
- Test with Web3Forms intercepted. Never send a real quote.
