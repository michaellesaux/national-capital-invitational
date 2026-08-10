# National Capital Invitational

Website for the annual National Capital Invitational golf tournament — September 12, 2026 at The Meadows Golf & Country Club, Ottawa, Ontario.

## What's here

- **`index.html`** — the finished, self-contained site. All images and video are embedded as base64 data URIs, so this single file can be opened directly in a browser or hosted anywhere (GitHub Pages, Netlify, S3, etc.) with no build step and no external asset files.
- **`template.html`** — the same site with `{{PLACEHOLDER}}` tokens in place of the embedded media, used to regenerate `index.html` from source assets.

## Features

- Logo-forward hero section with a live countdown clock to the tournament's shotgun start (September 12, 2026, 1:00 PM ET)
- Schedule / itinerary section
- Photo and video gallery from past years, with a lightbox for full-size viewing
- Location details and course photo for The Meadows Golf & Country Club

## Hosting it

Since `index.html` is fully self-contained, you can enable **GitHub Pages** for this repo (Settings → Pages → deploy from the `main` branch, root folder) and the site will be live at `https://<username>.github.io/national-capital-invitational/` within a few minutes.

## Updating content

To change the itinerary, photos, or countdown target, edit `template.html`, then re-inject the base64 assets to regenerate `index.html`.
