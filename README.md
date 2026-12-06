# Stefano Savino — multilingual personal website

English is the default at `/`, Italian at `/it/`, French at `/fr/`. Each version is a one-page site, with a language switcher and alternate-language metadata. Translations are in `i18n/`; profile URLs are in `hugo.toml`. The original SEIR CSS, SVG and painting are unchanged; `css/language.css` styles only the language switcher. `css/research.css` arranges the original emblem with the three Greek values from SEIR (ἦθος, σοφία, φιλία) alongside the academic profile links. The labelled composition is new; the original emblem SVG is unchanged. EB Garamond is loaded from Google Fonts.

## Preview
Open `preview/index.html` locally; the language links work across all three local pages.

## Publish
Back up the existing repository. Copy these files (including `.github`) to the root of `etiennestefa/etiennestefa.github.io` on `main`. In Settings → Pages select GitHub Actions. Disable any competing deployment workflows. The workflow targets Hugo 0.147.9. Run `hugo server` locally if Hugo is installed.

The academic profiles are configured. The personal email is retained from the previous draft and should be confirmed. Teaching assumes `main/teaching/`. The source archive did not include a personal portrait or font files.

## Contacts
Both email addresses are displayed as text using `at` and `dot`, with no mailto links or JavaScript. This may deter basic email harvesters but not scrapers that recognize these patterns. It does not remove addresses already published elsewhere or in Git history. The personal address is retained from the earlier draft. The LinkedIn URL is a likely match; confirm before publishing. The displayed brand is uppercase in the header and footer; URLs and the explanation of the username are unchanged.
