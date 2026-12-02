# Puddletown Squares site — handoff notes

Redesign of https://puddletownsquares.org (currently WordPress.com) as a single static page for GitHub Pages. Steve is the only editor; updates are a few class-series notices a year.

## Files
- `index.html` — whole site, no build step. Class info lives between the `UPDATE HERE` comments.
- `CNAME` — removed during development so the github.io preview doesn't redirect to the WP domain. Re-add (one line: `puddletownsquares.org`) at launch.
- `README.md` — update/deploy notes.
- `img/` — boot mark (cropped from logo; header + favicon), `dance-night.jpg` banner, `photo-1..6.jpg` (resized to 1000px from the WP gallery).
- `files/` — membership-renewal-form-2026.pdf.
- `wp-archive/` — full-size originals of every image/PDF scraped from the public WP pages (~176 MB, gitignored; local backup only).

## Done
- Content audit of all WP pages; rewrote and merged Home, About, FAQ, Membership, Calendar, Contact into one page.
- Dropped stale pages: 2016 Rain Festival, 2018 convention, History, Archive Project, Resources (old bylaws/budgets).
- Assets copied off WP; logo, banner and 6-photo grid added to the page; membership PDF now served locally.
- Steve confirmed (2026-12-01): a class series is in progress, no next series scheduled; the club teaches Mainstream (not SSD) and Wednesday is "Mainstream"; Motivate to Seattle PDF is historic, dropped.
- Design: club blue + rainbow stripe, Big Shoulders Display + Atkinson Hyperlegible. Hero is headline + class card; the earlier animated SVG square was dropped as off-brand.

## Open questions for Steve
- Keep History / Archive Project as an archive page?

## To do before switching off WordPress.com
- Export the WordPress.com email subscriber list (old Contact page was a subscribe form; new page uses a mailto link).
- Older gallery photos are only in the gitignored `wp-archive/`. For a fuller backup, use WP admin > Tools > Export > media.
- Optionally embed the Google Calendar iframe (calendar id vcutug1bk83trptiebg9fqf7do@group.calendar.google.com).
- Dev preview: https://seweil.github.io/puddletown-web-site/ (Pages from `main` root, repo github.com/seweil/puddletown-web-site).
- At launch: remove the `noindex` robots meta tag in `index.html`, re-add `CNAME`, set custom domain + HTTPS in Settings → Pages, then point DNS (check where the domain is registered).
