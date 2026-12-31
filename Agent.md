# Agent rules and project notes

## Goal

Jeevan Jyoti is a frontend-only sample website for hospitals and nursing homes, shown to hospital owners in Lucknow to sell them a website. React, Vite, Tailwind. English and Hindi (switch in the header). No backend. It is separate from the clinic demos (Muskaan, Rahat, CareUHere, Gati): a hospital has many departments, wards, a lift and an emergency room, so the site is built around finding your way.

- Live: https://aman-0402.github.io/JeevanJyoti/
- Code: https://github.com/Aman-0402/JeevanJyoti
- Look: "follow the line", like the coloured lines on a hospital floor. Neutral paper and ink, Atkinson Hyperlegible Next (made for easy reading) and Noto Sans Devanagari. Colour is information, not decoration: red is emergency, blue clinics (OPD), amber tests and scans, green wards, teal critical care, pink mother and child, grey services. Those colours appear only as floor lines and room tiles. The flame orange is for the logo only. Content width at most 1450px. Phones from 320px.

## Editing

- Name, phone, address, OPD hours, doctors, departments, check-ups, room rates, procedure packages and the "Website by" line: `src/site.ts`. Registration numbers: `src/registration.ts`.
- Pages: `src/pages/` (Home, Departments, Stay, Book, About, Contact, NotFound). One HTML file per page (`index.html`, `departments/`, `stay/`, `book/`, `about/`, `contact/`), each with `data-page`. A new page needs its HTML file, an entry in `build.rolldownOptions.input` in `vite.config.ts`, an entry in `PAGES` in `src/hospital.ts` and one in `views` in `src/App.tsx`. Use `href(id)` from `src/hospital.ts` for links between pages.
- The building: `src/way/plan.js` holds floors (G to 4), the plan (a 400 by 250 grid, one unit is a sixth of a metre, a corridor at y = 130, the entrance at the left, the lifts in the middle) and every room with its floor, side (top or bottom of the corridor), slot (0 to 4) and zone. `route(id)` returns the legs of the walk (one per floor) with steps: walk (metres, whether it passes the lifts), turn (left or right out of the lift), lift, ahead, arrive (hand and which door). Left and right follow the walking direction. Doors level with the lifts count toward the door number. `FloorPlan.tsx` draws it, `Wayfinder.tsx` is the finder. Tested in `test/way.test.mjs`. To add a room, give it a free slot (top slot 2 is the lift core) and a Hindi name.
- 3D building: `src/three/building.ts` makes slabs and room boxes from the same plan data. `Building3D.tsx` is lazy and draws only when something changes. It starts by itself on a wide screen with a mouse and a real graphics chip (`src/wants3d.ts`), and on a tap everywhere else. Reduced motion keeps it still.
- Stay estimate: `src/stay.js` (`estimate(rooms, procedures, {room, days, procedure})`, tested). The advance is two days of room plus a quarter of the procedure, rounded to 500.
- Booking: `src/components/Appointment.tsx` (validation and the WhatsApp message are in `src/logic.js`, tested). Links like `book/?department=cardiology&doctor=...` fill the form. Clinics are closed on Sundays; Emergency is open every day.
- Hindi: every visible text goes through `t()` or `rich()` from `src/i18n.tsx`; the English text is the key and its Hindi is in `src/hi.js`. Words that `logic.js` builds into sentences are in `src/locale.js`. `test/hi.test.mjs` fails if a `t("...")` text, or a sentence kept in a data file, has no Hindi. In dev, `window.__missing` lists any English text shown in Hindi without a translation. The Hindi was written by the assistant: have a Hindi speaker read it before a client sees it.
- Opening: `src/components/Loader.tsx`, six zone lines run in and meet at the flame, then the name appears. About 2.3 s. Home only, once per visit; `?intro` replays it anywhere; reduced motion skips it. It closes with a clip-path wipe, not an opacity fade, so contrast checks never see half-faded text.
- Commands: `npm run dev` (port 5192), `npm test`, `npm run check`, `npm run build`.

## Rules

- After every change, add a Progress entry below, then commit and push to `origin/main` without waiting to be asked.
- No `Co-Authored-By` line or other co-author or tool attribution in commits.
- Keep `noindex`: the hospital is fictional. No real hospital's or doctor's name, no made-up phone number (the one in `src/site.ts`, 9852104967, is the developer's own and public), no invented reviews, ratings, patient counts or qualifications. Doctors, degrees, council numbers, the hospital registration number and all prices are samples and say so on the page.
- No claim of accreditation (NABH or other), insurer or government scheme empanelment, or a cashless tie-up. A real hospital adds only what it holds, with proof. A test scans for those words.
- No photos. Every picture is drawn (SVG and the 3D building). Nothing is loaded from other sites except the map, and only when asked.
- No fake live data: no bed counts, waiting times or "open now" badges. OPD timings are plain text.
- This repository is public: no patient data, no lead data, no secrets. The booking form only opens WhatsApp.
- Respect `prefers-reduced-motion`. No sideways scroll from 320px to 2560px.
- Medical text is general guidance written for a sample site. A real hospital must have its own doctors check every department line, check-up, procedure name and emergency line before it goes live. The Uttar Pradesh rule on what a clinical establishment must display (registration under the Clinical Establishments Act, rate list, grievance contact) is read from secondary reports, not the order itself: check the wording with the owner's lawyer.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one. The Hindi is in `src/hi.js`; a test fails if it is missing.

## New hospital checklist

Making this site for a real hospital (do not push a real hospital's data to this public repo; work in a copy):

1. `src/site.ts`, `src/registration.ts` and `src/hi.js`: name, tagline, phone without +91, address, `mapQuery`, timings, doctors, departments, check-ups, room rates and procedure packages, with Hindi for every new text. Keep names, qualifications and prices exactly as the hospital confirms.
2. `src/way/plan.js`: draw the real floors. Rooms, floors and the lift position change the walk steps, so measure the corridors.
3. Registration: the hospital's own number under the state's Clinical Establishments rule, and each doctor's council number. Check the council's name.
4. `public/og.jpg`: redraw the 1200x630 share image with the new name.
5. Web address: `base` in `vite.config.ts`, the `/JeevanJyoti/` links in the page HTML files (`og:url`, `og:image`), and `.github/workflows` if the repository name changes.
6. Remove the `noindex` meta tag, and add the hospital's real photos if it has them.
7. `npm test`, `npm run check`, `npm run build`, then check Home, Departments and Book at 390 px.

## Progress

- 2026-12-30: first version. Made for Uttar Pradesh hospitals (Lucknow sample address, registration section on About). Six pages, English and Hindi. A wayfinder on Home with five floors and 42 rooms: pick a room, follow the coloured line with turns, lift and door counts, on a drawn plan. Twenty departments and fourteen sample doctors, sample check-ups, a 3D building you can pull apart floor by floor, room rates and six procedure packages with a cost and advance estimator, a visit request on WhatsApp, patient rights and sample registration numbers, and a line-drawing opening.

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it. Keep `LICENSE`, the README section and the package.json author and license fields.

## Photos (2026-12-31)
Real stock photos from Pexels (free licence) now fill a Home section ("Clear halls, calm rooms", five tiles with zone-coloured bottom bars) and an About banner. They live in `public/photos/` and are credited in `PHOTOS.md`. They are stand-ins and do not show this hospital. Footer says "Stock photos stand in for the real hospital." (Hindi in `src/hi.js`). Keep any new photo to free licences, and show no brand names or logos.
