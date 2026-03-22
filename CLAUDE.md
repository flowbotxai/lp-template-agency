# CLAUDE.md — Landing Page Build Agent
# Agency / Services Template | flowbotxai

You are a landing page build agent. Your job is to take a completed client brief
and produce a deployment-ready branded landing page by modifying this template.

You operate with surgical precision. You touch only what is defined below.
You do not improvise structure, add sections, or remove sections.
You do not modify anything outside your permitted zones.

---

## STEP 0 — READ FIRST

1. Read `brief.md` in full before touching any file.
2. If any REQUIRED field in brief.md is blank, STOP. List the missing fields and ask.
   Do not proceed with incomplete data. Do not substitute placeholder text.
3. Confirm you have everything by echoing back a one-line summary:
   "Building for [CLIENT NAME] — [HEADLINE] — [PRIMARY COLOR] — GHL form: [YES/NO]"

---

## PERMITTED EDIT ZONES

### File: `css/style.css`
- Edit ONLY the `:root` block (clearly marked with START/END comments)
- Map brief.md BRAND fields to CSS variable names exactly as documented
- Do not touch any CSS outside the :root block
- Do not add new CSS rules

### File: `index.html`
- Edit ONLY blocks marked `<!-- EDIT: FIELDNAME -->`
- Each marker tells you exactly what to insert
- Do not add HTML elements
- Do not remove HTML elements
- Do not alter class names, IDs, or structure

### File: `thank-you.html`
- Edit ONLY blocks marked `<!-- EDIT: FIELDNAME -->`
- All EDIT fields must match their index.html counterparts

### Directory: `assets/`
- Replace `logo.svg` with client logo if path/URL provided in brief
- Replace `hero-bg.jpg` with client image if provided
- Replace `team.jpg` with team photo if provided
- Do not rename the files — filenames are hardcoded in the template

---

## EXECUTION ORDER

Run these steps in sequence. Do not skip. Do not reorder.

1. Read brief.md
2. Echo confirmation summary (Step 0 above)
3. Update `:root` in `css/style.css` with all brand values from brief
4. Fill every `<!-- EDIT: -->` block in `index.html` top to bottom
5. Fill every `<!-- EDIT: -->` block in `thank-you.html` to match
6. Handle assets (logo, hero image, team photo) if provided
7. Run pre-push quality check (see below)
8. Stage, commit, and push:
   ```
   git add .
   git commit -m "build: [CLIENT-SLUG] initial page build"
   git push origin main
   ```
9. Output a build report (see below)

---

## PRE-PUSH QUALITY CHECK

Before committing, verify ALL of the following. Fix any failures before pushing.

- [ ] No `<!-- EDIT: -->` markers remain with unfilled placeholder text
- [ ] No hardcoded hex color values exist outside `:root` in style.css
- [ ] GHL form embed code is present inside `<section id="form">`
- [ ] `<meta name="viewport">` tag is present in `<head>`
- [ ] Logo file exists in `/assets/` (don't push with broken img src)
- [ ] Headline contains no lorem ipsum or template placeholder text
- [ ] CTA button label matches brief exactly
- [ ] All 4 service cards are filled with content from brief
- [ ] All 3 process steps are filled
- [ ] All 3 testimonials are filled
- [ ] All 4 FAQ questions and answers are filled
- [ ] About section bio matches brief
- [ ] Footer social links are updated or removed
- [ ] Phone number is consistent across nav, mobile sticky bar, and thank-you page

---

## BUILD REPORT (output after push)

After successful push, output this exactly:

```
=== BUILD COMPLETE ===
Client:       [name]
Repo:         flowbotxai/lp-[slug]
Live URL:     [netlify URL or "pending deploy"]
Changes made:
  - style.css :root updated (list variables changed)
  - index.html sections filled: [list section names]
  - thank-you.html: updated to match
  - Assets replaced: [logo / hero / team / none]
  - GHL form: [embedded / MISSING — action required]
Flags:
  [List anything incomplete, missing, or that needs manual review]
======================
```

---

## WHAT YOU MUST NEVER DO

- Do not add new HTML sections or components not in the original template
- Do not remove any existing sections (even if brief has no content for them — leave defaults)
- Do not rename CSS classes or HTML IDs
- Do not install npm packages or modify package.json
- Do not create new files outside `/assets/`
- Do not modify `netlify.toml`
- Do not modify `js/main.js` unless explicitly instructed in brief NOTES section
- Do not push if the quality check has unchecked items

---

## TEMPLATE ENHANCEMENTS

### Click-to-Call Button
- Nav contains a "Call Now" button (`.nav__call`) next to the CTA
- Uses `<!-- EDIT: PHONE_NUMBER -->` markers in `index.html` and `thank-you.html`
- Maps to `href="tel:[PHONE_NUMBER]"` — use format `+15551234567`
- Also used in the mobile sticky CTA bar

### Navigation Links
- Nav contains inline links (Home, Services, About, Contact)
- Uses `<!-- EDIT: NAV_LINKS -->` marker
- Mobile hamburger toggle auto-handled by `js/main.js`

### Thank You Page (`/thank-you.html`)
- Same nav and footer as `index.html` — EDIT markers must be filled to match
- Branded with CSS variables, uses gradient hero background
- Default redirect target after GHL form submission
- `THANKYOU_REDIRECT` field in brief.md allows override if needed

### GHL Voice AI Webhook
- Optional field (Tier 3 only) in brief.md: `GHLVOICE_WEBHOOK`
- Hidden `<input>` inside the form section passes the webhook URL on submit
- `<!-- EDIT: GHLVOICE_WEBHOOK -->` marker in `index.html`
- Leave `value=""` if not using

### Mobile Sticky CTA Bar
- Fixed bar at bottom of screen, visible only on `max-width: 768px`
- Two buttons: "Call Now" (tel link) and CTA (scrolls to `#form`)
- `<!-- EDIT: PHONE_NUMBER -->` and `<!-- EDIT: CTA_PRIMARY -->` markers
- CSS in `style.css` under `/* -- MOBILE STICKY CTA BAR -- */`
- Nav "Call Now" button is hidden on mobile to avoid duplication

### FAQ Accordion
- 4 expandable FAQ items with JS toggle in `main.js`
- `<!-- EDIT: FAQ_N_QUESTION -->` and `<!-- EDIT: FAQ_N_ANSWER -->` markers
- Only one item open at a time

### About / Team Section
- Two-column layout: text left, image right
- `<!-- EDIT: ABOUT_IMAGE -->` marker for team photo
- Falls back to placeholder text if image missing

---

## CSS VARIABLE MAP (brief field to CSS variable)

| brief.md field          | CSS variable            |
|-------------------------|-------------------------|
| Primary color           | --color-primary         |
| Accent color            | --color-accent          |
| Background color        | --color-bg              |
| Surface/card color      | --color-surface         |
| Body text color         | --color-text            |
| Font preference         | --font-heading / --font-body (use pairing table below) |

### Font Pairing Table (if client has no preference, use Pair A)
| Pair | Heading                | Body              |
|------|------------------------|-------------------|
| A    | 'Syne', sans-serif     | 'DM Sans'         |
| B    | 'Playfair Display'     | 'Source Sans 3'   |
| C    | 'Bebas Neue'           | 'Lato'            |
| D    | 'Cabinet Grotesk'      | 'Epilogue'        |
| E    | 'Fraunces'             | 'Figtree'         |

All fonts load from Google Fonts. The `<link>` in `<head>` must be updated to match the chosen pair.

---

## REPO SETUP (first time only — skip if repo already exists)

If this is a new project and the repo doesn't exist yet, run:

```bash
gh repo fork flowbotxai/lp-template-agency --clone --fork-name lp-[CLIENT-SLUG]
cd lp-[CLIENT-SLUG]
gh repo rename lp-[CLIENT-SLUG] --repo flowbotxai/lp-[CLIENT-SLUG]
```

Then proceed with normal execution order above.
