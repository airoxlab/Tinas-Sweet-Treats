# Tina's Sweet Treats: sample site

A one-page sample website for **Tina's Sweet Treats**, Tina Pitman's home bakery in Piqua, Ohio. Phone and text: (937) 541-8101.

Live URL: https://tinas-sweet-treats.apps.airoxlab.com/

## What's here

- `index.html`: the whole site in one file (inline CSS and JS, Google Fonts Cookie + Be Vietnam Pro). Mobile-first and dark-mode aware, with a sticky Call/Text bar on phones. Sections: hero, at-a-glance strip, Christmas menu (treat boxes, bake stand menu, preorder details), what Tina bakes, photo band, reviews, about Tina, order form, contact.
- The order form opens the visitor's texting app with a message to (937) 541-8101 (name, phone, what they'd like, how many, date needed, notes). If the texting app doesn't open, it shows the message to copy, plus an email option.
- `img/`: WebP photos of Tina's own bakes, her logo, icons, and `og.jpg` (1200x630 share image).
- Sendra tracking: the tracker script, `data-section` / `data-track` names, and a `Quote request sent · <item>` event on the form.

## Sources

Everything comes from the business's own Facebook page: https://www.facebook.com/people/Tinas-Sweet-Treats/100063497413506/

- Owner name, "Home baker of cakes, cookies and other sweet treats", phone, email, Instagram and curbside pickup: the page's Intro and About sections.
- Christmas 2026 menu, prices, treat box contents, preorder rules and pickup days (Monday, December 21 and Tuesday, December 22): Tina's Christmas Menu post of December 8, 2026.
- Photos: Tina's own posts (October and December 2026) and her logo. No stock photos.
- Reviews: four Facebook recommendations, quoted word for word with first name and last initial.
- The site shows the town only, no street address. Hours aren't public, so none are shown.

## Time-sensitive content

The Christmas section and the hero's Christmas box note refer to pickup on December 21 and 22, 2026. Replace them with the regular or next seasonal menu after that.

## Deploy

Static files only. Upload the folder to any static host (GitHub Pages, Netlify, nginx) with `index.html` at the root. No build step. Canonical, Open Graph and JSON-LD already point at the live URL above.
