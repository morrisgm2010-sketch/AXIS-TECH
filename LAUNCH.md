# AXIS website: launch checklist

Launch build: `live/index.html` (one self-contained file). Settings are in the `CONFIG` block near the top of the script.

## Fill in before going live
- `till` or `paybill`: your Lipa na M-Pesa number, shown to customers after they order.
- `form`: a form endpoint so orders, repair bookings and messages arrive by email (for example a free Formspree form pointed at info@axistechinnovations.co.ke). Without it, everything is still sent to AXIS on WhatsApp (0723 012 682).
- Real products and prices: replace the sample list (`const P=[...]`).
- Delivery zones and fees (`const zones=[...]`), maintenance plan prices, office address and hours, team.
- Review the privacy, terms and returns pages (drafts).

## What changed from the preview
- Preview labels removed; top bar shows phone and email.
- Checkout payment options: M-Pesa, pay on delivery, bank transfer or LPO. Each order gets a reference (AX-xxxxxx), is emailed when `form` is set, and opens WhatsApp with the full order.
- Repair bookings and contact messages go to email (when `form` is set) and WhatsApp. Repair tracking asks AXIS on WhatsApp.
- Privacy policy, terms of sale and returns pages added; SEO tags, favicon and business details for Google.

## Hosting
Any static host works (Netlify, Cloudflare Pages, GitHub Pages or cPanel). Upload `index.html` and point axistechinnovations.co.ke at the host.
