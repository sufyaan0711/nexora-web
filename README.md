# Nexora Web

Nexora Web's marketing site — a premium, static HTML/CSS/JS agency website. It showcases two portfolio projects — Ember House (a concept demo, not a real restaurant) and Bobby's Hair Salon (a real client project, launching soon on its own domain) — presents Nexora's services and pricing, and drives visitors to request a free homepage demo.

## Running locally

This is a plain static HTML/CSS/JS site — no build step, framework or package manager is required. Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.html` in a browser.

Any other static server (e.g. `npx serve`, VS Code Live Server) works equally well.

## Main files and asset folders

- `index.html` — page markup
- `styles.css` — all styling (design tokens live at the top of the file)
- `script.js` — mobile navigation overlay, scroll effects, portfolio video playback, FAQ accordion, form validation/submit
- `privacy.html`, `terms.html` — Privacy Policy and Terms pages, linked from the footer (items marked [CHECK] still need review)
- `favicon.svg` — browser tab icon
- `assets/portfolio/ember-house/` — Ember House, a concept demo (not a real restaurant): `hero.mp4`, `desktop.png`, `mobile.png`
- `assets/portfolio/bobbys/` — Bobby's Hair Salon, a real client project launching soon: `hero.mp4`, `desktop.png`, `mobile.png`, `logo.png`
- `uploads/`, `_ds/` — legacy asset library / design-system metadata from earlier site-builder tooling (not referenced by the live page)

## Portfolio videos

Both showcase videos are screen recordings of the actual sites — the Ember House concept demo and the Bobby's Hair Salon client site (on a preview URL until it launches on its own domain) — so no separate UI needs to be recreated over them — they already show the real nav, headline and buttons. They:

- autoplay muted, loop, and play inline (no controls, no audio)
- use a poster image as an instant-loading fallback if autoplay is blocked
- pause automatically when scrolled well out of view and resume when back in view (`IntersectionObserver` in `script.js`)

## Form integration

The homepage demo request form submits to Formspree (`https://formspree.io/f/xaqzkkor`), not Netlify Forms — this means it is host-agnostic and will keep working unchanged regardless of where the site is deployed (Netlify, Vercel, etc).

The form has an "What are you enquiring about?" select (`#f-enquiry-type`: General Website Enquiry / Free Homepage Demo / First 10 Launch Offer), included in every Formspree submission. Any element with the `.js-claim-launch` class (announcement bar, dedicated launch section) sets this select to the launch offer, pre-fills the message textarea (only if it's still empty — a visitor's own typed text is never overwritten), shows a "Launch Offer Selected" badge above the form, highlights the form border in green, reveals a required launch-terms checkbox, and swaps the submit button label to "Claim My Launch Space". Manually choosing the option from the dropdown does exactly the same thing. Normal enquiries and Free Homepage Demo enquiries are completely unaffected and never require the checkbox.

## Launch offer

A limited introductory offer appears in four places, all wired to the form behaviour above:

- **Terms**: limited to the first 10 businesses, £0 website setup, £29/month for hosting and ongoing support, minimum six-month term. Covers a standard business website; custom booking systems, online ordering, e-commerce and advanced functionality are quoted separately. These terms are stated in full in the dedicated launch section (visible before any enquiry button is clicked), summarised in the announcement bar and hero badge, and reconfirmed via a required checkbox before a launch-offer enquiry can be submitted.
- A dismissible announcement bar at the top of the page (`#announcementBar`) — the dismissal is remembered for the current browser session only (`sessionStorage`), not permanently
- A small badge + supporting line near the hero CTA, linking to the dedicated section
- A dedicated `#launch` section (in the nav) before the normal pricing section — pricing itself is unchanged
- A launch-specific WhatsApp link with its own pre-filled message, using the same Nexora WhatsApp number as the rest of the site

When the launch offer is selected, the Formspree submission also includes `launch_minimum_term` (`6 months`), `launch_capacity` (`First 10 businesses`), and — only once the visitor has checked the required terms checkbox — `launch_terms_accepted` (`Yes`). These fields are empty/omitted for non-launch enquiries.

## Deployment note

Review this recovered/redesigned copy locally before replacing any existing live deployment with it.
