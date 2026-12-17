# VulaFlow website

This is the code for vulaflowsa.co.za. It's a simple site made of plain HTML and CSS files with a bit of JavaScript. There's nothing to install or build. What you see in these files is what goes live.

## What's here

The site has seven pages:

- `index.html` is the home page. As you scroll, the VulaFlow name breaks apart into documents, and those turn into two doors: one for buyers and one for suppliers.
- `buyers.html` is for companies looking for suppliers.
- `suppliers.html` is for small businesses who want to sell to those companies.
- `signup.html` is where people join the early access list. Buyers and suppliers get different questions.
- `privacy.html` explains how we handle people's information.
- `terms.html` has the terms and conditions.
- `404.html` is what people see if they type an address that doesn't exist.

The look of the site comes from three stylesheets. `styles.css` sets the colours and basics for every page. `landing.css` is only for the home page. `polish.css` adds small finishing touches to the other pages.

There are also two small scripts. `landing.js` runs the scroll animation on the home page. `motion.js` makes sections fade in gently as you scroll the other pages, and smooths the move from one page to the next. If someone has turned on reduced motion on their phone or computer, or JavaScript is switched off, neither script does anything and the pages simply show as normal.

Everything else is supporting material. The `fonts` folder holds the two typefaces we use, Jost and Caprasimo, along with their licences. `favicon.svg` is the small icon in the browser tab. `logo-512.png` is the logo Google may show, and `og-image.png` is the picture that appears when someone shares a link on WhatsApp or LinkedIn. `sitemap.xml` and `robots.txt` help search engines find the pages. `vercel.json` holds a couple of settings for the hosting.

## Changing words on the site

Open the page you want on GitHub, click the pencil icon, make your change and press Commit changes. The live site updates by itself in about a minute.

A few things are easy to forget:

- If you change the privacy or terms page, change the "Last updated" date at the top of it too.
- If you add a new page, add its address to `sitemap.xml` so search engines know about it. It's easiest to copy the top section of an existing page and change the title and description to suit.
- If you change the questions on the sign-up form, update the "What we collect" part of the privacy page so it still matches.

## How sign-ups reach us

When someone fills in the sign-up form, it goes to a service called Web3Forms, which sends it to us by email. The form's key is near the bottom of `signup.html`, on the line that starts with `var WEB3FORMS_KEY`. It's fine for this key to be visible, since that's how Web3Forms is meant to work.

If something goes wrong while sending, the visitor sees a message asking them to try again or email hello@vulaflowsa.co.za. And if the key is ever removed, the form opens the visitor's email app with their details already filled in, so we don't lose anyone.

The form also has a hidden trap for spam bots, and nobody can send it without ticking the consent box.

## Going live

Anything committed to the main branch goes live on its own. Vercel picks it up and updates the site, so there's nothing else to do.
