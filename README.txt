ELEA ACCESSORIES WEBSITE - PUBLISHING GUIDE
==========================================

WHAT IS IN THIS FOLDER
  index.html        the website (open it in any browser to preview)
  p/                shareable product pages (none yet: products you add in Admin share the main shop link)
  og/               preview pictures shown when the link is shared
  sitemap.xml, robots.txt   help Google find the website

1) EDIT YOUR DETAILS (top of the <script> in index.html)
  SHOP_NAME, WHATSAPP_NUMBER, CURRENCY, GPAY_NUMBER, GPAY_NAME, PRODUCTS
  Optional: QR_IMAGE, SHOP_EMAIL, SHOP_ADDRESS, SHOP_HOURS, INSTAGRAM

2) PUBLISH ON GITHUB PAGES (free)
  - Create a GitHub repository (use a short, professional name, e.g. eleaaccessories).
  - Upload EVERYTHING from this folder, keeping the p/ and og/ folders.
  - Settings > Pages > Branch: main, folder: / (root) > Save.
  - Your link: https://YOUR-USERNAME.github.io/REPO-NAME/

3) IMPORTANT - LINK PREVIEWS
  Link previews (the picture and text shown in WhatsApp, Facebook, etc.) need the
  real website address inside the files. These files currently contain:
      https://elea-acs.github.io/elea/
  Once your real link is known, send it to Claude to regenerate the files, or
  replace that text everywhere with your real link.
  If a preview does not show straight away, WhatsApp may have cached an older
  version: add ?v=2 to the end of the link and share again.
  To make Facebook / Instagram / WhatsApp forget an old preview: open
  https://developers.facebook.com/tools/debug/ , paste your link, press Debug, then
  "Scrape Again". Then share the link again.
  What the preview shows: the main link shows the Elea logo card. Each product link
  (see 5 below) shows that product's own picture, name, price and short description.

4) A MORE PROFESSIONAL LINK
  Option A (free): name the GitHub repository after the brand, e.g. eleaaccessories
        -> https://username.github.io/eleaaccessories/
  Option B (free, shortest): create a repository named exactly  USERNAME.github.io
        -> https://username.github.io/   (choose a brand-like username)
  Option C (best for clients): buy your own domain, e.g. eleaaccessories.com or
        eleaaccessories.ae (about AED 40-150 per year at any domain seller).
        1. GitHub repository > Settings > Pages > Custom domain: enter the domain > Save.
        2. At your domain seller's DNS settings add four A records with name @ :
              185.199.108.153
              185.199.109.153
              185.199.110.153
              185.199.111.153
           and a CNAME record with name www pointing to USERNAME.github.io
        3. Wait for DNS to update (can take up to 24 hours), then tick
           "Enforce HTTPS" in Settings > Pages.
        Then send the domain to Claude so the link previews can be updated.
  You can also make a QR code of the final link for your shop, cards and posters.

5) SHARING
  - Share the main link for the full shop.
  - Each product has its own link: https://elea-acs.github.io/elea/p/<product-name>.html
    (for example https://elea-acs.github.io/elea/p/gentle-baby-wash.html). It shows the product picture,
    name, price and description in the preview, and opens the product in the shop.
  - Inside the shop, the Share button in each product popup shares that link.

6) ACCOUNTS SYSTEM (optional)
  The accounting Google Sheet (orders, reports, dashboard) and its setup guide are in
  the separate file elea-accounts-system.zip. After setting it up, copy two values into
  index.html (top of the script):
      const SHEET_URL = '...';   the Web app URL from Google Apps Script
      const SHEET_KEY = '...';   the SiteKey shown in the Sheet's Settings tab
  Then product names, prices and stock come from the Sheet, and every paid order is
  written to the Sheet automatically.
