# marceloleal.tech

Portfolio site of Marcelo Leal, AI Product Engineer, for US clients and agencies. Site copy is in English; talk to Marcelo in Portuguese.

## How the site is built

- Static: one `index.html` (styles and script inline) plus `media/`. No framework, no build step.
- Hosted on Hostinger (Apache), deployed from GitHub on every push to `main`. `.htaccess` forces HTTPS and the bare domain.
- Look: Literata (titles, figures) + Inter (text); white ground, ink `#10131a`, prussian blue `#0b4f8a` as the lead colour, carmine `#c1121f` only for key numbers. Dark theme via `light-dark()` tokens in `:root`.
- Each case section follows the same order: title, one-line problem, role and dates, main video or image, 3–4 results, what was built, my role, stack chips, screenshot gallery.
- Case order: ChatMetric, Microservices, Facilitator Tool, Trilhas, Operations platform, Planning Dashboard, Tasks.

## Rules

- Facts come from the Google Doc "Cases Marcelo Leal" (source of truth). Don't add numbers or claims that aren't there.
- Be exact about role: say when Marcelo was Product Owner and didn't write the code, and when code was AI-assisted.
- Every screenshot or video must have names, phones and personal values of students, leads and staff blurred (LGPD), and the browser bar cropped. Raw files go in `raw/`, which is git-ignored.
- Images: JPG/PNG up to 1600px wide. Videos: H.264, 1280px, CRF 28, `-movflags +faststart`, with a poster frame.
- Check every change at 400px and 1280px wide; nothing may scroll sideways.

## Open items

- Blur personal names in the videos: ChatMetric ~0:45 onward, Facilitator Tool ~0:30 onward, Trilhas ~0:54.
- Add a professional email (e.g. at marceloleal.tech) next to the LinkedIn button.
- Add a headshot: small circle next to the name in the header and in the contact band.
- Missing media: AI video builder before/after video, Harve Tasks discovery page.
