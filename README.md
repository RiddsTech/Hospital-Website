# Tona Hospital Limited — static HTML / CSS / JS version

A plain website: no React, no build step, no packages. Open `index.html` in a browser
(double-click it) and everything works, including the navigation and the forms.

## What is inside

```
tona-hospital/
├── index.html            Home
├── about.html            About the hospital
├── services.html         Patient services
├── departments.html      All twelve departments, each linking to its own page
├── dept-*.html           One page per department (dentistry, eye care, maternity,
│                         sick bay, clinical care, pharmaceutics, administration,
│                         surgical, antenatal, laboratory & imaging,
│                         physiotherapy, emergency)
├── guidelines.html       Hospital guidelines
├── emergency.html        Emergency centre + arrival alert form
├── contact.html          Contact details + enquiry form
├── appointments.html     Appointment request form
├── health-form.html      Patient health form
├── antenatal.html        Antenatal registration
├── careers.html          Open roles + employment / training applications
├── doctors.html          Clinician directory
├── css/
│   └── styles.css        Every style for the whole site
└── js/
    ├── layout.js         Builds the shared header + footer on each page
    ├── main.js           Mobile menu, form confirmations, due-date calculator
    ├── departments-data.js  Every department's copy, services and visiting details
    └── department.js     Builds the body of each dept-*.html page from that data
```

## How it is organised

- **`css/styles.css`** holds the whole design system at the top in `:root` — the palette
  (ink, alabaster, sand, teal, copper, emergency red), fonts, radii. Change a value there
  and it updates everywhere.
- **`js/layout.js`** writes the header and footer into every page, so navigation lives in
  one place. Add a menu item once and it appears on all pages.
- **`js/main.js`** handles the small interactions: the mobile menu, the forms, and the
  antenatal due-date/weeks calculation.
- Each page sets `<body data-page="...">` so the matching nav link is highlighted.
- **`js/departments-data.js`** holds the copy for all twelve departments. Each `dept-*.html`
  page names its department in `<body data-department="...">` and `js/department.js` fills
  in the description, services and visiting details — so hours or services are edited in
  one file only.

## About the forms (important)

There is no backend here, so nothing is saved. Every form validates the fields, then
swaps itself for a confirmation panel — enough to demo and style the flow.

To make a form real, post it somewhere you control. Example for the contact page:

```html
<form action="https://your-endpoint.example/contact" method="post">
```

…and delete that form's `data-form` attribute so `main.js` stops intercepting it.

## Adding a page

1. Copy `about.html` to `your-page.html`.
2. Change the `<title>`, `<meta name="description">` and the `<body data-page="...">` value.
3. Add the link to the `NAV` array in `js/layout.js` (and/or the footer columns there).

## Deploying

Upload the whole folder to any static host — Netlify, Vercel, GitHub Pages, cPanel,
Firebase Hosting. There is nothing to compile.

## Changing the font

Two places, both quick:

1. css/styles.css - the --font-display (headings) and --font-body (text) values under :root.
2. The Google Fonts link in the head of each page - swap the family name there so the browser
   actually downloads the font you chose. Both are set to Roboto right now.

## Fade-up on scroll

js/main.js marks the usual blocks (department cards, section headings, stats, steps, bands)
and reveals them as they scroll into view. Add class="fade-up" to any element to opt it in by
hand. Visitors who ask their device to reduce motion see everything immediately.

