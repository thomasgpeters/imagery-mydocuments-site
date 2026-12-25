# The Imagery MyDocuments site

One page: what MyDocuments does, and the free Mac download. Plain files, served by GitHub Pages; nothing to build.

| | |
|---|---|
| `index.html` | the page |
| `js/try.js` | "What would it do with yours?": the fifteen starting rules of MyDocuments (its `database/starter_rules.sql`); change them there first |
| `css/themes.css` | the colours of each theme: Base (follows the computer), Light, Dark, Colorful |
| `css/site.css` | layout and type; uses the themes' tokens, holds no colours |
| `js/contact.js`, `css/contact.css` | the contact form, also asked before a DMG download; copied from `imagery-business-systems-site`, change it there |
| `vendor/bootstrap/` | Bootstrap 5.3.3 (MIT) |
| `fonts/` | Space Grotesk, Inter (SIL Open Font License) |

Look at it locally: `python3 -m http.server` in this folder, then http://localhost:8000.

To offer a release: `python3 tools/set_download.py <the signed DMG> --version 0.1.0 --mac "Apple Silicon"`, look at the page, commit.
A DMG of 100 MB or more goes into a GitHub release of this repository (tag `v<version>`): the tool says so and points the button there.
Only a DMG that passed `scripts/make-mac-dmg.sh` in the MyDocuments repository belongs here.

If the site moves to another address, change the `og:url` and `og:image` lines in `index.html`.
