# Deploy and admin setup
1. Create a GitHub repository and upload everything in this folder (index.html at the top level).
2. In admin/config.yml set `repo:` to yourname/yourrepo.
3. Netlify: Add new project > Import from GitHub. No build command; publish directory is the root.
4. Netlify: Forms > enable form detection, then redeploy.
5. GitHub: Settings > Developer settings > OAuth Apps > New. Callback URL: https://api.netlify.com/auth/done
6. Netlify: Project configuration > Access & security > OAuth > Install provider > GitHub; paste the Client ID and Secret.
7. Open https://yoursite.netlify.app/admin, log in with GitHub, and edit. Publish, then wait about a minute.

## Fill in first (Admin > Store)
Brand, logo, WhatsApp number (with country code, e.g. 8801XXXXXXXXX), social links, every [bracketed] text, and your own photos. Replace all [Sample] products and prices.
- Stock is edited by hand; orders do not reduce it.
- Add reviews only from real customers.
- Product id must be unique. Category names must stay as they are.

Local preview: `python3 -m http.server` in this folder.
