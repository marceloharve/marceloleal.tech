# marceloleal.tech

Portfolio site of Marcelo Leal, AI Product Engineer. Static HTML: one page (`index.html`) plus images and videos in `media/`. No build step.

## Structure

- `index.html`: the whole site (styles and script inline)
- `media/`: screenshots (personal data blurred), demo videos compressed to 1280px, video posters
- `.htaccess`: HTTPS redirect and cache rules for Hostinger (Apache)
- `CLAUDE.md`: project rules for Claude Code in VS Code

## Before publishing a new video or screenshot

- Blur names, phone numbers and personal values of students, leads and staff (LGPD).
- Crop the browser bar (bookmarks).
- Compress videos: `ffmpeg -i in.mp4 -vf scale=1280:-2 -c:v libx264 -preset veryfast -crf 28 -movflags +faststart out.mp4`

## Deploy (Hostinger via GitHub)

1. Push this folder to a GitHub repository.
2. In Hostinger hPanel: Websites → marceloleal.tech → Advanced → GIT. Add the repository URL and branch `main`; leave the install directory empty to deploy to `public_html`.
3. Turn on auto-deployment and add the webhook URL Hostinger gives you to the GitHub repo (Settings → Webhooks), so every push updates the site.

## Open items

- Videos still show personal names at a few moments (ChatMetric ~0:45 onward, Facilitator Tool ~0:30 onward, Trilhas ~0:54). Blur before making the site public.
- Contact goes to LinkedIn only; add the professional email when it exists.
