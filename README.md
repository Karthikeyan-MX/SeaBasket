# Sea Basket – website

Fresh & frozen fish shop website for Sea Basket, Bangalore. Customers browse fish, pick the cut and
weight, add to a basket (with coupons and delivery or self-pickup) and send the order on **WhatsApp**.
No login, no online payment, no server: it's a single static page.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website (design, products, offers, basket logic) |
| `sea-basket-logo.png` | Logo, also used as the browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `owner-files/` | Product & offers sheet (Excel) and the update guide. Not used by the website itself |

## Test it on GitHub Pages

1. Create a new repository on GitHub (e.g. `sea-basket`) and upload the contents of this folder
   (`index.html`, `sea-basket-logo.png`, `.nojekyll`, `README.md`, `owner-files/`).
2. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   choose branch `main` and folder `/ (root)`, then **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/sea-basket/`.

Every time you upload a new `index.html`, the site updates within a minute or two.

## Going live on your own domain (later)

- **GitHub Pages:** Settings → Pages → Custom domain → `seabasket.in`, then add the DNS records
  GitHub shows at your domain registrar. Tick **Enforce HTTPS**.
- **Or Cloudflare Pages (free):** Workers & Pages → Create → Pages → Connect to Git → pick this repo
  (no build command, output folder `/`). Then add the custom domain.

After the domain works, edit the `og:image` line near the top of `index.html` to the full link
(e.g. `https://seabasket.in/sea-basket-logo.png`) so WhatsApp shows the logo when the link is shared.

## Settings to edit in `index.html`

Search for `SEA BASKET – SETTINGS` near the bottom of the file:

```js
phone: "+91 89035 12982",
whatsapp: "918903512982",     // country code + number, digits only
email: "karthikeyanpmbe@gmail.com",
address: "Bangalore · full address coming soon",
hours: "10:00 AM – 10:00 PM", openHour: 10, closeHour: 22,
sheetCsvUrl: "",              // Google Sheet "Products" tab, published as CSV
offersCsvUrl: "",             // Google Sheet "Offers" tab, published as CSV
isSample: true                // set to false when real products & prices are in
```

## Updating products, prices and offers (no code)

See `owner-files/HOW TO UPDATE PRICES.txt`. In short: upload the Excel file to Google Drive, save it
as a Google Sheet, **File → Share → Publish to web** the *Products* and *Offers* tabs as CSV, and paste
the two links into `sheetCsvUrl` and `offersCsvUrl`. After that, changes in the sheet show on the site
within about 5 minutes.

## Notes

- Product and cut photos are temporary free-licence photos from Wikimedia Commons (credited in the
  footer). Replace them with your own via the *Photo link* column in the sheet.
- The basket is stored only in the customer's own browser. Orders reach you only as WhatsApp messages.
- Prices, delivery fee (₹49, free above ₹499) and the FRESH10 coupon are sample values. Set your own
  in the sheet.
