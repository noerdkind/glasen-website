# Glasen website

Static pages for the iPhone app Glasen: start page, support, privacy policy and legal notice (German). Plain HTML and CSS, no build step, no scripts, no external requests.

## Before going online

1. Fill in every placeholder. They are wrapped in `<mark>`; this must print nothing:

   ```bash
   grep -n "<mark>" *.html
   ```

2. Make the repository public. GitHub Free serves Pages only from public repositories.
3. Turn on Pages under Settings → Pages: deploy from a branch, `main`, `/ (root)`.
4. Enter the URLs of `support.html` and `datenschutz.html` in App Store Connect.

## Fonts

`fonts/` holds DM Sans and Montserrat (SIL Open Font License, texts alongside), subset to the Latin characters that German needs.
