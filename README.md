# lp-template-agency

Agency / Services landing page template by flowbotxai.

## Template Overview

Multi-section agency landing page with:
- Sticky nav with navigation links and CTA
- Hero with headline, dual CTAs, and trust badge row
- 4-card services grid
- 3-step "How It Works" process
- 3-card testimonials
- About/Team section with photo placeholder
- FAQ accordion (4 questions)
- GHL form embed section
- Footer with nav, social icons, and legal links
- Mobile sticky CTA bar

## Quick Start

1. Fork this repo: `gh repo fork flowbotxai/lp-template-agency --clone --fork-name lp-[CLIENT-SLUG]`
2. Fill out `brief.md` with all client details
3. Run Claude Code — it reads `CLAUDE.md` and `brief.md` to build the page
4. Push to trigger Netlify deploy

## File Structure

```
index.html          — Main landing page
thank-you.html      — Post-form-submission confirmation
css/style.css       — All styles, CSS variables in :root
js/main.js          — Scroll reveal, FAQ accordion, mobile nav
assets/             — Logo, hero image, team photo
brief.md            — Client intake form
CLAUDE.md           — Agent build instructions
netlify.toml        — Deploy config (do not edit)
```

## CSS Variables

All brand values are controlled via `:root` in `css/style.css`. The agent updates these from `brief.md`.

## Default Theme

- Color scheme: Deep Space Cyan (#060612 bg, #00D4FF primary)
- Font: Outfit (all weights)
