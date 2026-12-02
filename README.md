# security-test-services-site

Source for [securitytestservice.com](https://securitytestservice.com), the marketing site for Security Test Service.

It is a single static page (`index.html`) with inline CSS and JavaScript. There is no build step and no framework.

## Structure

```
index.html                  the whole site
CNAME                       custom domain for GitHub Pages
.well-known/security.txt    security contact (RFC 9116)
.nojekyll                   stops GitHub Pages from hiding .well-known/
```

## Local preview

Open `index.html` directly in a browser, or serve the folder so paths behave the same as production:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The site is served by GitHub Pages from the `main` branch. Pushing to `main` publishes the change. The `CNAME` file sets the custom domain, so do not delete or rename it.

## Editing

- Contact links use `hello@securitytestservice.com` for enquiries and `security@securitytestservice.com` for disclosure. Update both the page and `.well-known/security.txt` if either address changes.
- `.well-known/security.txt` has an `Expires` date. Renew it before that date or scanners will treat it as stale.
- Fonts load from Google Fonts. Everything else is inline.

## Reporting a security issue

Email security@securitytestservice.com.
