# CollectiveMB website

The CollectiveMB site, ready for GitHub and Netlify. No build step: it's plain files.

## What's inside

| File | What it is |
|---|---|
| `index.html` | The main site (home page with services, work, team and contact) |
| `details.html` | Detail pages: Websites & packages, Video branding, Marketing, Events |
| `support.js` | The small script that renders the pages (loads React from a public CDN) |
| `assets/` | All photos, logos and icons |
| `netlify.toml` | Netlify settings: caching, security headers, redirects from old WordPress addresses |
| `robots.txt`, `sitemap.xml` | Help Google find and index the site |
| `404.html` | Friendly “page not found” page |
| `site.webmanifest` | Icon and colors for phones (“Add to Home Screen”) |

## Put it on GitHub

1. Go to github.com → **New repository** → name it `collectivemb-site` → **Create**.
2. Click **uploading an existing file**, drag in **everything inside this folder** (not the folder itself), then **Commit changes**.

## Put it live on Netlify

1. Go to app.netlify.com → **Add new site → Import an existing project → GitHub** → pick `collectivemb-site`.
2. Leave the build command empty and the publish directory as `.` → **Deploy**.
3. **Domain:** Site configuration → Domain management → **Add a domain** → `collectivemb.com`, then follow Netlify’s DNS steps at your domain registrar. HTTPS turns on automatically.

## Turn on contact form emails (important)

The site has two contact forms (`project-inquiry` on the home page and `contact` on the details page). Netlify collects them automatically once the site is live.

1. In Netlify: **Forms** → enable form detection if asked, then redeploy once.
2. **Forms → Form notifications → Add notification → Email notification** → enter the email address where you want to receive messages. Do this for both forms.
3. Send yourself a test message from the live site to confirm it arrives.

The free plan includes about 100 form submissions a month.

## After launch

- Submit `https://collectivemb.com/sitemap.xml` in **Google Search Console** so Google indexes the new site quickly.
- To update the site later: replace the files in GitHub; Netlify redeploys automatically.
