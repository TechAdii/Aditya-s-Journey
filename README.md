# Aditya Lodhi — Personal Brand Website

A 10-page static site (HTML/CSS/vanilla JS — no build step, no npm install needed).

## Structure
```
index.html        Home
story.html         My Story
journey.html       Journey (timeline)
about.html         About
experience.html    Experience (education + real estate)
skills.html        Skills & Technology
ventures.html      Ventures (SK AutoGlow)
projects.html      Projects
vision.html        Vision 2030 → 2035
connect.html        Contact form
css/style.css       Design system (all pages share this one file)
js/main.js           Nav + scroll-reveal animation (all pages)
js/contact.js         Contact form logic (connect.html only)
images/              Your uploaded logo + 2 photos
robots.txt, sitemap.xml
```

## Before you go live — 3 things to do

**1. Domain**
Every page has a placeholder domain `https://adityalodhi.com` in its `<meta>` tags,
canonical link, and in `sitemap.xml` / `robots.txt`. Once you pick your real domain,
find-and-replace `adityalodhi.com` across all files.

**2. Contact form**
The form is fully built and validates properly. Two optional integrations live
in `js/contact.js`, and either can be turned on independently:
- **Email** via EmailJS (or swap to Formspree — instructions in the file)
- **Google Sheets logging** — every submission also lands as a new row in a
  spreadsheet you control, which you can export to `.xlsx` any time

Setup steps for both are in the comments at the top of `js/contact.js`. Until
configured, the form shows a clear message telling whoever submits it that
it's not yet connected — it won't fail silently.

**3. Social links**
You didn't provide social links yet, so the footer doesn't include any. When you're
ready, add them in the footer of each page — look for the HTML comment
`<!-- Add personal social links here when ready -->`.

## Deploying
This is a static site — drag the whole folder into Netlify/Vercel's deploy area,
or push it to GitHub Pages. No build command needed.

## Extending it later
Each page is self-contained HTML using shared classes from `css/style.css`
(`.card`, `.rail` for timelines, `.chapter` for story sections, `.skill-tag`, etc.).
To add a new venture or project, copy an existing `.card` block and edit the text —
the design system handles the rest.
