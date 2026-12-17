# VulaFlow website

The public site at https://vulaflowsa.co.za. Plain HTML, CSS and a little JavaScript. No build step.

## Pages

- `index.html` is the home page. It plays a short scroll story, then offers two doors: buyers and suppliers
- `buyers.html` is the corporate buyer page
- `suppliers.html` is the SME supplier page
- `signup.html` is the early access sign-up, with separate fields for buyers and suppliers
- `privacy.html` is the privacy notice (POPIA)
- `terms.html` is the terms and conditions
- `404.html` is shown for any address that does not exist. Search engines are told not to list it

## Styles and scripts

- `styles.css` holds the shared colours and base styles
- `landing.css` styles the home page and its scroll story
- `polish.css` holds finishing touches for the buyer, supplier, sign-up, privacy and terms pages
- `landing.js` runs the home page scroll story, and loads the buyer and supplier pages early when a visitor is about to open one
- `motion.js` fades sections in as you scroll the buyer, supplier and sign-up pages, and handles the transition from one page to the next

Both scripts do nothing if the visitor has asked their device for reduced motion, or if JavaScript is off. The pages then show as plain stacked sections, with nothing hidden.

## Other files

- `fonts/` holds the Jost and Caprasimo fonts, served from this site, with their licences (`OFL-*.txt`)
- `favicon.svg` is the browser tab icon, `logo-512.png` is the logo search engines show, and `og-image.png` is the preview image shown when a link is shared
- `sitemap.xml` and `robots.txt` tell search engines which pages to index
- `vercel.json` sends `/index.html` to `/` and lets browsers keep the fonts for a year

## Editing text

Open the file on GitHub, click the pencil icon, change the words and press Commit changes. Vercel redeploys on its own within about a minute.

If you change `privacy.html` or `terms.html`, update the "Last updated" date at the top of that page.

If you add a page, add it to `sitemap.xml` and copy the head tags from an existing page (title, description, canonical link and share preview), changing them to suit.

## The sign-up form

Sign-ups go to Web3Forms, which emails them on. The Access Key is set in `signup.html` (the line `var WEB3FORMS_KEY` near the bottom). The key is meant to be visible in the page, so this is safe.

- If sending fails, the form shows an error and asks the visitor to try again or write to hello@vulaflowsa.co.za
- If the key is ever emptied, the form instead opens a pre-filled email to hello@vulaflowsa.co.za, so no sign-up is lost
- A hidden field catches spam bots, and visitors must tick the consent box before sending

If you change what the form asks for, update section 3 of `privacy.html` ("What we collect") to match.

## Putting changes live

Every commit to the repository's main branch redeploys the site on Vercel.
