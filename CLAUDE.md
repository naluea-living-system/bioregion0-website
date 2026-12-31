# Bioregion0 website: how we care for this site

This repository is the home of bioregion0.earth. Everything saved to `main` goes live within a minute or two, and everything here, including the history, is public.

## Before every change
1. Get the latest version of this repository first. It is the only version to edit.
2. Do not bring in `index.html`, `map/sierra.json` or photos from any other copy of the site.
3. Show the person you are working with what will change, and wait for their yes before publishing.
4. One person edits at a time. Never overwrite or force-push someone else's work.

## What must never be in this repository
This covers visible text, code, comments, file names, photo details and commit messages.
- Real coordinates or real map points. The points on the map are illustrative on purpose; do not "correct" them.
- Names or descriptions that show where a protected place is, such as villages, towns, routes, altitudes or neighbours.
- Where or how people travel or meet, beyond what the page already says.
- Email addresses, phone numbers or other personal contact details. Messages go through the contact form.
- Links to internal documents or private pages.
- Details of the Coherence Gathering, such as its dates, budget, timeline or land. The public site carries only the short invitation on the Immersions page.
- Photos that show maps up close, or that carry location data. Remove hidden photo data before adding any picture.

If you are not sure whether something is safe to share, leave it out and ask the site's stewards. If something is published by mistake, tell them right away: removing it from the page does not remove it from the history.

## Good to know
- The site is one page, `index.html`, with photos in `img/` and map files in `map/`.
- It is in English and Spanish. The Spanish is looked up by the exact English words, in the list near the top of the scripts, so change both together.
- `gathering/index.html` is only the door to the private gathering page. The page itself lives in a private Google Sheet and never belongs here. It borrows the `map/relief-*` images, `img/im-tree.jpg` and `img/icon.svg`, so keep those.
- Any link with `data-s="Topic"` opens the contact form with that topic.
- Leave `CNAME` and `.nojekyll` as they are. They keep the domain and the site working.
- After a change, check the page in both languages, on a phone and a computer.
