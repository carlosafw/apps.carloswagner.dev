# Codebooth

Corporate website for Codebooth, served at <https://apps.carloswagner.dev>.

The `public` directory contains the complete website and can be served without a build. To preview it locally, run `python3 -m http.server --directory public` from the repository root.

The website is deployed as Cloudflare Workers Static Assets. To publish an update, run `npx wrangler deploy` from the repository root while authenticated to the Cloudflare account that hosts the domain.

For each published application, add its pages under `public/apps/<app-slug>/` and link them from the Applications section in `public/index.html`. Use `privacy/index.html` for the app’s privacy policy and `account-deletion/index.html` for its account deletion instructions. Both pages can use `/styles.css` and the `layout document` classes.
