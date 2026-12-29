# Glasen website

Static pages for the iPhone app Glasen: start page, support, privacy policy and legal notice (German). Plain HTML and CSS, no build step, no scripts, no external requests.

The timer on the start page is CSS only: one animated number holds the position in the workout, and everything shown is computed from it (`style.css`). With "reduce motion" switched on, and in browsers without the CSS functions it needs, it shows a still.

`images/` holds screenshots of the app without captions, 640 px wide. Replace them when Setup or the run screen changes.

## Before going online

1. Fill in every placeholder. They are wrapped in `<mark>`; this must print nothing:

   ```bash
   grep -n "<mark>" *.html
   ```

2. Make the repository public. GitHub Free serves Pages only from public repositories.
3. Turn on Pages under Settings → Pages: deploy from a branch, `main`, `/ (root)`.
4. Check that the pages load, then enter their URLs in App Store Connect:
   - Support URL: <https://noerdkind.github.io/glasen-website/support.html>
   - Privacy policy URL: <https://noerdkind.github.io/glasen-website/datenschutz.html>

## When the app is in the App Store

In `index.html`, replace "Bald im App Store." in the hero with a link to the store page, and repeat the link as the last paragraph of the closing section (`.band.get`).

## Fonts

`fonts/` holds DM Sans and Montserrat (SIL Open Font License, texts alongside), subset to the Latin characters that German needs.
