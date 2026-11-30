# Card Time Capsule OAuth pages

Public home and privacy policy pages for the CTC Shorts Uploader Google OAuth app.

Live site (GitHub Pages, account `jackmarsh2011-web`):

- Home: https://jackmarsh2011-web.github.io/
- Privacy policy: https://jackmarsh2011-web.github.io/privacy/
- Authorized domain to enter in Google Cloud Console: `jackmarsh2011-web.github.io`

This folder is the local copy. The public repository is `jackmarsh2011-web/jackmarsh2011-web.github.io`. Do not put tokens, keys or other secrets here.

Google Search Console ownership is still needed before the Cloud Console will accept the domain. Use a URL-prefix property for `https://jackmarsh2011-web.github.io/` and the HTML-file method (github.io is a public suffix, so a DNS domain property will not work). Place the verification file in this folder (site root) and publish it with the rest of the site. The Google account that verifies the property must be an Owner or Editor of Cloud project `ctc-shorts` (jackmarsh2011@gmail.com).
