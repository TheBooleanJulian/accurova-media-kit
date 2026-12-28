# Accurova media kit

The page to send when a company asks for the Accurova logo: https://media-kit.accurova.com.

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
[![Accurova](https://img.shields.io/badge/part%20of-Accurova-00E5FF)](https://accurova.com)
<!-- tbj:badges:end -->

A static site on Cloudflare Workers. Everything served is in `public/`, committed, with no build on deploy.
Cloudflare Workers Builds deploys every push to `main`. Work on `feature/*`, PR into `dev`, then PR `dev` into `main`.

## What is in it

Horizontal, stacked, icon and wordmark logos, each black or white, on transparent, white or black. Plus a 16:9 screen
version. PNG, SVG and PDF for all of them, JPG for the solid ones, one ZIP of everything, usage notes and company text.

Link straight to a section with `#horizontal`, `#stacked`, `#icon`, `#wordmark`, `#screen`, `#using` or `#text`.

## Screenshots

![Media kit page with light and dark logo downloads and a download everything button](docs/screenshots/media-kit.png)

## Changing it

| To change | Edit |
|---|---|
| Page wording, company text, styling | `tools/page.html` |
| Sizes, margins, lockup descriptions, a new lockup | `LOCKUPS` in `tools/build.py` |
| The logo artwork | `source/*.svg` (one black path each) |

Then rebuild and commit `public/` too:

```
python -m pip install -r tools/requirements.txt
python tools/build.py
```

`public/index.html`, `public/logos/`, the ZIP, `og.png` and `favicon.svg` are generated. Don't edit them by hand.

## Where the artwork comes from

`logos/` holds the original files. `source/` holds clean vectors rebuilt from them in December 2026:

| Original | Used for |
|---|---|
| `Accurova RTB Banner v1.png` | Horizontal layout and tagline |
| `Accurova_RTB_Logo_v1_500.png` | Stacked layout |
| `Red Thinker Bold 01.png` | Wordmark, redrawn as exact lines and arcs |
| `accurova_path.svg` | Camera only. **Its lettering is a faulty auto-trace: don't send this file out.** |
| The rest | Duplicates, small JPGs or older transparent cut-outs. Not used |

The tagline is Inter, converted to outlines. The wordmark typeface is Red Thinker Bold, a commercial font, so the font
file is not included.

The Accurova name and logos belong to Accurova. They are here so that others can refer to Accurova, not for reuse.
Site fonts (Chakra Petch, IBM Plex Sans, JetBrains Mono) are under the SIL Open Font License.

<!-- tbj:license:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>An <a href="https://accurova.com">Accurova</a> tool · Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
