# J A Embroidery Portal

The portal is a standalone static site in `index.html`. The GitHub Actions workflow deploys it to Pages on every push to `main`.

The site is available at:

https://mdaqdas965-cell.github.io/md.aqdas/

In Chrome, open the site and choose **Install app** (or **Install page as app**)
from the browser menu. The portal opens in its own app window and is available
offline after its first successful visit. New files are published when changes
are pushed to `main`.

Google can discover the site through `robots.txt` and `sitemap.xml`. To request indexing and monitor search results, add the site as a URL-prefix property in Google Search Console, verify ownership, then submit `/md.aqdas/sitemap.xml`.

Customer, worker, and billing data is stored in each visitor's browser and is not shared or synchronized between devices. The PIN lock is not server-side authentication; anyone can open the public website.