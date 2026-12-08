# Portfolio

Astro 7 static site: an IT student's portfolio. The site itself must never mention OJT or internships. Run with `npm run dev`
(http://localhost:4321); `npm run build` then `npm run preview` to check the real build. The
README has the folder structure and how to add projects.

## Content

- Personal details, About text and skills: `src/data/profile.ts`. The site is ready to deploy:
  no placeholders, sample entries or "unfinished" notes anywhere a visitor can see. School, email
  and LinkedIn come from the owner's résumé. The owner's photo is `src/assets/profile.jpg`.
- Projects: Markdown in `src/content/projects/`, schema in `src/content.config.ts`.
  Three projects, in this order: CastDeck (`C:\xampp\htdocs\castdeck`), RENT-KEL
  (`C:\xampp\htdocs\RENT-KEL`) and Perfume Costing (`C:\xampp\htdocs\costing calculator`). The owner
  removed RENT-KEL on 2026-10-25 and asked for it back on 2026-12-03, to show it off with CastDeck.
  RENT-KEL is a team project (team of 4) for Renkel Transport Services in Legazpi City; the owner was
  UI/UX designer and front-end developer (résumé). Its screenshots are captures of the public site
  https://rent-kel.vercel.app/ (the fleet catalogue is behind a bot check and the live data has test
  vehicles, so pick a real one such as the Van tab, and hide the "Talk with us" chat bubble). Better
  staff-portal shots can come from the owner. Screenshots are real captures of those projects. Perfume Costing shows the current Vue app,
  not `legacy/`, and links to the live app (`links.demo`). CastDeck is the esports broadcast system
  (formerly "Esports Broadcast Overlay"); its screenshots come from `castdeck/docs/screenshots`
  (made-up teams and sponsors, retaken with `castdeck/tools/portfolio-shots/capture.js`): `overlay` →
  `draft.jpg`, `hud-event` → `live-game.jpg`, `operator` → `operator.jpg`.
  Say "esports", never MLBB or Mobile Legends, and don't use the CastDeck captures that show a real
  league ("MPL") or real sponsor logos. Each project shows at most 3 screenshots (cover plus
  2 highlights), the best-looking ones, and no videos. `figures` (up to 3 true numbers) and
  `contribution` (what the owner did, up to 4 lines) in each project's front matter feed the
  showcase and the project page.
- Activities: `src/content/activities.json`, empty for now, so the section and its nav link are
  hidden (the build warns that the collection is empty; that's expected). Add only real entries.
- Résumé: `BALDANO-Frederick-CV-2026.docx` (the owner's own Word CV, edited by the owner) exported
  to `public/resume.pdf`, the "Download résumé" file (`/resume` redirects to it). It is the source
  of truth for facts on the site. It lists RENT-KEL, CastDeck and Hospital Network System, not
  Perfume Costing; the site shows Perfume Costing and CastDeck. Keep it one page; update both
  files together.
- Never invent achievements, certifications or roles. Leave out what isn't known instead of
  showing a placeholder.
- `public/og.png` is a 1200×630 screenshot of the landing screen; retake it after visible changes.
- Live at https://spiderfbb.github.io/ (repo spiderfbb/spiderfbb.github.io, GitHub Pages via
  `.github/workflows/deploy.yml`, which sets `SITE_URL`). Otherwise the address comes from
  `VERCEL_PROJECT_PRODUCTION_URL` on Vercel, or `SITE_URL`
  (`astro.config.mjs`).

## Design

On 2026-12-03 the owner asked for a complete visual redesign (not a layout adjustment): premium dark
editorial, slightly neo-brutalist and technical, one accent colour, typography first. The direction
is "the field file": the site reads like a studio dossier in black, with numbered sections, oversized
condensed numerals, monospaced metadata on a faint drafting grid, the owner's name in Eternalo and
one ember accent (Mayon, the volcano over Legazpi). The system lives in `src/styles/global.css`.

- Colour: black `#050505` with charcoal bands (`--char-1/2/3`), off-white `--ink`, grey `--soft`.
  Dark only (light mode and the theme toggle were removed on purpose; don't bring them back). The
  one accent is `--ember`, kept for live and active states only: the live dot, the current nav
  number, the scroll-progress line, the cursor dot, link underlines and the solid button's hover.
  No other colours, no purple/blue gradients, no neon, no glass panels; the only blur is the
  scrolled nav bar.
- Type, four faces by role: Eternalo (`--f-display`, `.display`, the owner's font in
  `public/fonts/eternalo.woff2`) for the name, the About statement and project titles, ligatures off;
  Archivo Condensed (`--f-cond`, `.cond`, @fontsource-variable/archivo `wdth.css`, stretch 62%,
  weight 800, uppercase) for section titles, oversized numerals, figures and the focus list; Geist
  (`--f-text`) for everything people read; Geist Mono (`--f-mono`, `.mono`, uppercase) for metadata,
  labels and buttons. Numbering (§ 01 / 04, 01–27, F.01, Fig. 01) is part of the design now.
- Type scale is the tokens in `global.css` only (`--t-meta` … `--t-hero`, `--t-colossal`). No ad-hoc
  sizes. Below 900px `--t-hero` is 44vw so the name runs the full width
  (24vw on a phone held sideways).
- Nav (`Navbar.astro`): sticky full-width bar aligned to the page column, clear over the hero, dark
  blurred strip with a line once scrolled. Brand: white circle (no initials), name, "IT student / Web
  dev" (hidden under 1280px). Mono numbered links (01 About, 02 Work, 03 Skills, 04 Contact) with an
  ink line that slides to the current or hovered link and an ember current number; Résumé download on
  the right; a 1px ember line along the bottom shows scroll progress. Phones: "Menu" opens a
  full-screen index with huge condensed numbered links, the résumé button and the location. The
  brand scrolls smoothly to the top on the home page.
- Hero (`Hero.astro`): a mono strip (Portfolio / year, coordinates, live Legazpi clock in PHT), a
  visually hidden h1 with the greeting, then the first name split into "Frede" / "rick" (Eternalo
  silver at `--t-hero`), stepping down to the King of Spades card on the right, which is dealt face
  down and flips to the portrait on load; the card tilts towards the pointer. Bottom-left: "IT student
  / Web developer" in condensed caps, the tagline, View work and Résumé. Foot strip: "Now building
  <project>" with the live dot (only for a project marked `ongoing: true`), a scroll indicator, GitHub
  / LinkedIn / Email. The two halves of the name drift apart as the page scrolls; a soft light follows
  the pointer. Phones: the name fills the width, the card sits beside the role. The photo is
  `src/assets/profile.jpg`, full colour, nothing on top of it.
- Every section opens with `Slate.astro`: a mono bar (§ 01 / 04, label, rule, note), then an outlined
  condensed numeral beside the condensed title; `align="end"` mirrors it on alternate sections.
  Contact replaces it with its own bar and "Let’s talk." Sections in order: About, Work, Skills,
  Activities (hidden until there are real entries), Contact. Grounds alternate: About band-1 with a
  squared grid, Work black, Skills band-1, Contact band-2.
  - About: split screen, the `aboutLead` statement in Eternalo beside a ruled "Personal file" spec
    sheet (true facts only); below, the four `profile.focus` areas as an oversized condensed index
    (F.01–F.04) beside the story and two buttons. About is about the owner, not the projects: never
    mention clients or what was built for them.
  - Work (`Projects.astro`): a ruled index table (No., project, what it is, team, year) whose rows
    show the project's cover beside the pointer and jump to the feature; then one feature per project
    (`ProjectShowcase.astro`), alternating sides: outlined numeral and Eternalo title, a ruled facts
    row, the screenshot in a square frame (sticky while reading) with "Fig. 01/02/03" tabs that switch
    it and a wipe reveal, then summary, What I did, the stack as square tags with logos, the case
    study and live site buttons, and the figures as big condensed numbers across the foot. No filter.
    Projects never link to source code.
  - Skills: a periodic table of the 27 tools (number, two-letter `code` from `profile.ts`, Simple
    Icons logo in brushed silver from `src/data/icons.ts`, name, group); the group buttons (All,
    Languages, Frameworks, Tools, Databases, with counts) dim the other cells.
  - Contact: the lead line for clients, the email set large with a copy button, ruled rows for
    LinkedIn, GitHub, Résumé and Location (with the clock), and the form written as a sentence ("Hi
    Frederick, my name is …") whose parts are the field labels. Same fields and behaviour as before.
- Footer: brand, Index and Elsewhere columns, a mono strip (copyright, coordinates, clock, Back to
  top), then "Baldano" at `--t-colossal` cropped by the bottom edge.
- Project pages (`projects/[slug].astro`): mono strip with "All work" and "Case 02 / 03", kind, the
  Eternalo title, the ruled facts row, summary and live-site button, the lead screenshot in the square
  frame, the figures, then a "How it was built" slate with the stack and What I did sticky on the left
  and the write-up on the right, a "Highlights" slate with full-width figures on a squared band, and
  a large "Next case" link.
- Shapes: square corners everywhere except the playing card. Buttons are square, mono, ruled, with
  the fill sliding in on hover (`.btn`, `.btn--solid`); tags are square and ruled (`.tag`), never
  pills.
- Motion (all with a `prefers-reduced-motion` fallback): `[data-reveal]` rises, `[data-rise]`
  slides display lines out of a mask, `[data-wipe]` wipes pictures in (its parent is observed, since
  a clipped element never intersects); the card flip; the custom cursor (`Cursor.astro`: ember dot
  plus trailing ring, opens over links, shows the word from `data-cursor`, mouse only); the index
  preview; scroll-linked moves use CSS scroll timelines with a static fallback.
- Atmosphere: film grain, a soft top light and vignette, and four faint drafting rules on the
  container's quarters (`Backdrop.astro`). Grain sits under the nav (z-index 40 < nav 50), over the
  content. `.grain` is the faint, even layer (fixed). `.grain--top` is the strong band on the first
  screen; it is absolute, so it scrolls away. Never make the strong grain fixed/sticky.
- Performance: the grain is a static PNG tile (`public/grain.png`), no blend modes, no animated
  full-screen layers, no `background-attachment: fixed`.
- Paragraphs in `main` that people read at length are justified (`.justify`, the case-study prose);
  short text, labels and showcase text stay left-aligned.
- The owner's photo and the project screenshots are in full colour. Never greyscale them.
- The browser tab title is "Frederick | Portfolio" (other pages: "CastDeck | Frederick | Portfolio").
  No custom tab icon: no favicon files or icon links.

The brief itself asks for what the design-taste-frontend lint and inspector flag: mono metadata,
numbering, four typefaces, thin rules and ruled boxes, the silver gradient text, the grain and light
gradients, the card's lighting shadows, eyebrow labels and "covered text" (the grain layer and the
masked line reveals). Those are intentional; use the inspector for overflow, contrast, headline
length and type-size checks. Before calling a change done, with `npm run preview` running:

```bash
node .claude/skills/design-taste-frontend/scripts/lint.mjs src
node .claude/skills/design-taste-frontend/scripts/inspect.mjs http://localhost:4321/
npx astro check
```

## Skills installed in `.claude/skills/`

| Stage | Skill | Notes |
|---|---|---|
| Pick a direction | `design-taste-frontend` | Main art-direction skill, with the lint and inspect gate above. |
| Brand-style reference | `design-md-library` | 84 brand DESIGN.md token sets. Use when the user wants a look "like X". |
| Alternative styles | `minimalist-ui`, `high-end-visual-design`, `industrial-brutalist-ui`, `gpt-taste` | Only when the user asks for that aesthetic. |
| From a screenshot/mockup | `image-to-code` | Needs an image the user supplies (Claude Code cannot generate images itself). |
| Improve an existing page | `redesign-existing-projects` | Audit first, then fix. |
| React / Next.js code | `vercel-react-best-practices`, `vercel-composition-patterns`, `vercel-react-view-transitions` | Only if the site moves to React. |
| Verify in a real browser | `playwright-cli` | Open the page over HTTP (`file:` URLs are blocked), snapshot, screenshot, check console. |
| Review | `web-design-guidelines` (UI/accessibility), `writing-guidelines` (copy) | Run before calling a page done. |
| Long files | `full-output-enforcement` | No placeholders or truncated code. |
| Deploy | `deploy-to-vercel`, `vercel-cli-with-tokens`, `vercel-optimize` | Only when the user asks to deploy. |

Image-only skills (`imagegen-frontend-web`, `imagegen-frontend-mobile`, `brandkit`, `stitch-design-taste`)
are written for tools that generate images (Codex, Google Stitch). In Claude Code they only produce
prompts and briefs.

## Conventions

- Every interactive control gets a hover tooltip (`title` attribute).
- The site must work on phones: check every page at 320, 360, 390, 430, 768 and 1024px and on a phone
  held sideways (844×390) for sideways scrolling, and keep links, buttons and fields at least 44px tall
  on touch screens.
- Keep client-side JavaScript to small inline component scripts; no UI framework.
