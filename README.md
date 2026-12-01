# TechFusion Consulting – website

Single-page company website in Slovak (default) and English, published with GitHub Pages:
https://techfusionconsulting.github.io/TechFusionConsulting/

Plain HTML and CSS with no build step and no framework. Edit a file, commit it to `main`, and GitHub Pages republishes the site within a minute or two.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Slovak page (the default) |
| `en/index.html` | English page |
| `assets/css/style.css` | All styles. The colours at the top come from the logo |
| `assets/js/menu.js` | The menu button on phones (the only script) |
| `assets/img/` | Logo, favicon and home-screen icon |
| `assets/fonts/` | IBM Plex Sans and IBM Plex Mono, hosted with the site (SIL Open Font License, see `OFL.txt`) |

## Common edits

- **Text:** change it in `index.html` and make the same change in `en/index.html`. The two pages have the same structure, section by section.
- **Email or phone:** each appears in several places on each page (hero buttons, contact section, and the structured data in `<head>`). Search for the old value and replace every match in both files.
- **Company details:** in the `<footer>` of both pages, and in the structured data in `<head>`.
- **Copyright year:** in the footer of both pages.

## If the site moves to its own domain

Several addresses in `<head>` point to `techfusionconsulting.github.io/TechFusionConsulting/`: the canonical link, the language alternates, the Open Graph tags and the structured data. Replace them with the new domain in both pages, and add the domain in the repository's Settings → Pages.

## Legal details shown in the footer

Slovak law (§ 3a of the Commercial Code) requires the company name, registered office, IČO and commercial register entry on the company website. Keep the footer up to date if any of these change.

## Previous version

The previous template-based site is kept on the `legacy-template` branch.
