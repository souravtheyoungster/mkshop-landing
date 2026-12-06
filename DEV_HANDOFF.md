# MK Shop BD — Landing Page Templates (Handoff for Developer)

## Goal
Add **ready-made landing-page templates** to the existing dashboard landing-page
builder (`/dashboard/landing-page`), so the team can pick a template and only
swap product content — instead of building every page from blank blocks.

Three template designs are proposed. A fully working, coded example of
Template 1 is included in this repo (`nova-hair-dryer.html`) — open it in a
browser to see the target look and behaviour.

An interactive demo of all three designs (what they should look like):
see `index.html` in this repo (open in a browser).

## How to integrate (suggested)
The builder already has the right sections: `HeroSection`, `ProductShowcase`,
`FeatureGrid`, `Reviews`, `Checkout`. A "template" is just a **preset arrangement
of these sections with default styles**. Suggested approach:
- Add a `templates` list in the create-page flow (a "Start from template" step).
- Each template = an ordered array of section blocks + default color tokens.
- On select, pre-populate the canvas with those blocks; user edits content only.

No new section types are required. Only presets + styling.

## Design tokens (all templates)
- Font: Hind Siliguri (Bangla), weights 400/600/700
- Accent (orange): #f08a24
- Dark (navy): #1f3a5f
- Ink: #18212d · Muted: #5d6877 · Line: #e6e8ec · Success: #1a8a4a
- Mobile-first, max content width ~480px, large tap targets (min 44px)

## Template 1 — "Offer" (coded example: nova-hair-dryer.html)
Sections in order:
1. Hero — orange background, white text, headline + sub, price block
   (now / was / "X ছাড়" pill), product image.
2. Product gallery — horizontal scroll-snap strip.
3. FeatureGrid — "কেন নেবেন", checkmark bullets.
4. Trust strip — ক্যাশ অন ডেলিভারি / সারা দেশে ডেলিভারি / হাতে পেয়ে টাকা.
5. Checkout — name, phone (11-digit validation), address, zone (Dhaka/outside)
   radios, live total = price + delivery; sticky bottom CTA.
Primary CTA color: navy. Hero: orange.

## Template 2 — "Clean"
White background, large square product image at top, navy headline, price,
features, gallery, checkout. Minimal / premium look. Accent: navy. CTA: navy.

## Template 3 — "Problem–Solution"
Navy hero with the pain-point headline, an orange "এই সমস্যায় পড়েন?" band,
then product + price, features, checkout. Accent + CTA: orange.

## Order handling
The coded example posts the order to WhatsApp (wa.me) as a fallback, because it
runs as a static page outside the app. **Inside the app, wire the template's
Checkout to the existing order API** (same as current landing pages) so orders
land in the dashboard, and fire the Meta Pixel (id 9786438988076241) events:
ViewContent on load, InitiateCheckout on CTA, Purchase on order submit.

## Delivery charges
Example uses Dhaka ৳60 / outside ৳120 as placeholders — use the real values /
the existing shipping settings.

## Files in this repo
- `nova-hair-dryer.html` — coded Template 1 example.
- `index.html` — interactive demo showing all three template designs.
