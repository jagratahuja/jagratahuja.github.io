# Portfolio redirect

This GitHub Pages site forwards the original `jagratahuja.github.io` address to Jagrat Ahuja's developer portfolio.

- [GitHub Pages entry point](https://jagratahuja.github.io/)
- [Current portfolio](https://www.jagrat.tech/)

## How it works

[index.html](index.html) sends browsers to `https://jagratahuja.vercel.app` using a zero-delay HTML meta refresh and `window.location.replace()`. The Vercel address forwards to the current portfolio domain. The redirect page is plain HTML with no dependencies or build step.

Open `index.html` in a browser to check the client-side redirect. An HTTP client that does not process HTML or JavaScript will see the redirect page itself.

## Maintenance

Update both targets in `index.html` together if the destination changes. Pointing both directly at the portfolio's canonical URL would remove the extra hop.

## Author

Jagrat Ahuja.
