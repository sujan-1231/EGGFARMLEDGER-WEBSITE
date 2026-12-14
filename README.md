# Egg Farm Ledger Website

A small, static website for Egg Farm Ledger. It uses plain HTML, CSS, and JavaScript, with no build step, analytics, or third-party runtime dependencies. It is prepared for GitHub Pages and has not been published.

## Preview locally

Open `index.html` in a browser, or run a local static server from this folder:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000`. The home, privacy, and terms pages use relative links and work as a project site under a repository subpath.

## Before publishing

Replace the visible placeholders in `index.html`, `privacy.html`, and `terms.html`:

- `REPLACE_WITH_SUPPORT_EMAIL`
- App operator's full legal name
- Privacy contact and any postal address required for your operation
- Hosting provider and its applicable logging/privacy information
- Data deletion instructions and whether uninstall removes local records
- Confirmation that the listed data and token handling still match the released app
- Whether the app/site uses any analytics, crash reports, ads, or other third-party services
- Intended age range, jurisdiction, and legally reviewed terms
- Privacy policy and terms dates/effective dates

The privacy policy is based on the current app source. It states that ledger data lives in local IndexedDB, Google account details are kept in the local profile, Google Drive backup is user initiated, and the Google access token is held in memory. Review these statements against the exact release and deployment setup. The terms page is a draft, not legal advice.

## Publish with GitHub Pages (manual)

1. Create a **new** GitHub repository named `egg-farm-ledger-website`. Keep it separate from the Android app repository.
2. Upload the contents of this folder to the repository root. Include `index.html`, `privacy.html`, `terms.html`, `assets/`, `.nojekyll`, and `README.md`.
3. In GitHub, open the new repository and choose **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**. Select the branch you uploaded (commonly `main`) and folder **/(root)**, then select **Save**.
5. Wait for the Pages deployment to complete. GitHub will show its HTTPS address, usually `https://<GITHUB_USERNAME>.github.io/egg-farm-ledger-website/`. Replace the placeholder with your username and confirm the actual URL in Pages settings.
6. Open the home page, `/privacy.html`, and `/terms.html` in a private browser window to confirm each is public and uses HTTPS.
7. In Google Cloud Console → Google Auth Platform → Branding, enter the actual homepage URL as the application home page and the actual HTTPS policy and terms URLs in their fields. Do this only after replacing the placeholders and publishing the pages.

GitHub documents branch publishing from a repository root or `/docs` folder in its [Pages publishing-source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Optional custom domain

Use only a domain you own. First add the custom domain in the repository's **Settings → Pages**. At your DNS provider, add the record(s) GitHub specifies for the hostname you chose. For an apex domain GitHub generally uses A/AAAA records; for a subdomain it generally uses a CNAME to your GitHub Pages hostname. Do not copy sample values without checking GitHub's current instructions. Wait for DNS to resolve, then enable **Enforce HTTPS** in Pages settings. See [GitHub's custom-domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

To verify ownership in Google Search Console, add the exact domain or URL-prefix property you intend to use. For a Domain property, Search Console provides a DNS TXT value; add that exact value at your domain's DNS provider and then click **Verify**. Google explains this in [Search Console site verification](https://support.google.com/webmasters/answer/9008080?hl=en). No domain has been filled in here.

## Files

- `index.html` — product homepage
- `privacy.html` — privacy-policy draft with owner-confirmation placeholders
- `terms.html` — terms draft with legal-review placeholders
- `assets/logo.svg` — Egg Farm Ledger app logo
- `assets/site.css` — responsive visual design
- `assets/site.js` — mobile navigation and current footer year
- `.nojekyll` — serves static files without Jekyll processing
