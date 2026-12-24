# AGENTS.md

Guidance for anyone, human or agent, editing codersfarm.org.

## What this is

The static site for codersfarm.org, served by Render from this repo's `main` branch. Merging to `main` publishes the site, so work on a branch and get the owner's review first.

It's built on a ThemeForest template (jQuery, Bootstrap, the template's `js/main.js`). There is no build step.

| Page | File |
|---|---|
| Home | `index.html` |
| Domovoi download page | `domovoi/index.html` |
| About and press kit | `about/index.html` |
| Domovoi plugins catalog | `domovoi/plugins/index.html` |
| Privacy policy | `privacy/index.html` |
| Not found (Render serves it for missing paths) | `404.html` |

## Rules

- **Leave the template files alone**: `css/vendors.min.css`, `css/icon.min.css`, `css/style.css`, `css/responsive.css`, `css/elearning.css`, `js/jquery.js`, `js/vendors.min.js`, `js/main.js`. Put overrides in `css/site.css` and behavior in `js/site.js`.
- **The header and footer are copied into all six pages.** Change one, change all six. Inner pages use root-absolute paths (`/css/...`, `/images/...`); `index.html` uses relative ones.
- **Link to pages with a trailing slash**: `/domovoi/`, `/about/`, `/privacy/`.
- **In-page section links use `class="smooth-link"`**, not the template's `section-link`, whose scroller lands short on these pages. `js/site.js` also handles landing links such as `codersfarm.org/#domovoi`: the page loads at the top, then scrolls there.
- **Menu links must not use `/#section` for a section on the same page.** The template's `main.js` passes menu hrefs to jQuery as selectors, and `/#domovoi` throws, which stops every scroll animation on the page.
- **Template classes are not a full utility set.** Check that a class exists in the template CSS before using it (for example there is no `pt-180px`; use `inner-page-top` from `site.css`).
- **Images**: WebP for photos and screenshots, with `width`, `height` and `alt` set. Share images are 1200 × 630 JPGs in `images/`.
- **Placeholders** the owner must fill before launch use `class="owner-todo"` and an `<!-- OWNER: ... -->` comment. Search for `owner-todo` before going live.
- **Domovoi copy**: lead with the home (a server you own, a voice in every room), then the phone app. Check every claim against the domovoi repo's `main` (README, `docs/`, `android/`) before writing it. Don't announce unreleased features, except in the "What's next" section of `/domovoi/` (see below); don't name third-party media brands; credit Coders Farm, never a person. "Hey Domovoi" is fine; releases are signed, so say so, but describe how to verify one the way the repo's root `SECURITY.md` ("Verifying a release") does, and keep that separate from the Windows installer's missing code-signing certificate; no emoji in Domovoi sections; amber `#F2A618` is the only accent there.

## The plugins catalog

`/domovoi/plugins/` lists Coders Farm's public Domovoi plugins as plain HTML cards; `setupPluginCatalog()` in `js/site.js` adds the search box and filter buttons, so the list still shows without JavaScript.

- **To add a plugin**, copy a `plugin-col` card. Check every line against that plugin's own README, `domovoi-plugin.toml` and LICENSE. Give the column `data-tags` from `offline`, `internet`, `ai` and `gpu` (the filter buttons), and the matching tag pills on the card. Update the count line's starting number ("4 plugins") too.
- **Card shape**: a tagline, two or three plain bullets, one "Good to know" line with anything a household could trip on (internet, the AI, a graphics card, disk space, licences), any credit a licence requires, and "Install from your Domovoi dashboard → Plugins".
- **Only plugins the owner has said to list, and only once the repo is public under coders-farm-official with a release.** A public repo is not enough: the Jellyfin plugin is being held back, so it is not listed. Each card links its repo and shows the address to paste into the dashboard, copied from the plugin README's "Install" section. Never list the downloader plugin, and never mention yt-dlp anywhere on the site.
- **Third-party names are allowed on this page only** (Kiwix, Wikipedia, MET Norway, OpenStreetMap, ComfyUI): the plugins are built on them, and several licences require the credit. Keep jargon such as model names off the cards.
- **Plugins and the internet**: say "what a plugin asks Domovoi to fetch follows the internet setting", not that every plugin does. Some fetch on their own, and the domovoi repo's `docs/INTERNET.md` ("What the answer can't reach") names them.

## What's next (the roadmap section)

The "What's next" section of `/domovoi/` is the only place the site talks about unreleased work. It mirrors the domovoi repo's `docs/ROADMAP.md` ("Now" and "On their own tracks"): plans, not promises, and never a date. Say only what the roadmap says, keep "In design" on anything the roadmap calls still being designed, and link the full roadmap. When something ships, take it out of this section and write it into the page proper, checked against the release.

## On each Domovoi release

Nothing to edit for an ordinary release. The pages hold no versions, file sizes or checksums: the Windows button uses `releases/latest/download/DomovoiSetup.exe`, the Android app links Google Play first and the GitHub releases page for APKs, and checksums live in each release's `SHA256SUMS`.

The Linux install command on `/domovoi/` is copied from `docs/LINUX_HOST.md` ("One command"); if that changes, copy it again rather than retyping it. The Domovoi app section of `/privacy/` is `docs/PRIVACY_POLICY.md` on the repo's `main`, converted to HTML: when the repo file changes, sync the section from it, with its effective date, and write no policy wording of your own. Check the "What's next" section against `docs/ROADMAP.md`, and the iPhone answer in the FAQ against the roadmap's "On their own tracks": when the iPhone app is in the App Store, the FAQ comment lists every place to update.

## Preview

```bash
python -m http.server 9922
```

Run it from this folder, then open http://localhost:9922. Port 8090 is reserved for something else on the owner's machine.

Python's server answers a missing path with its own plain error page; Render serves `404.html` instead. So a missing path looks different locally than on the live site; open /404.html to check the page itself.
