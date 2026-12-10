# Beyond Surveys Consulting — Build Log

All project spec, content, and styling notes are in `project-spec.md`.

---

## BUILD LOG

### Session 15 — 2026-12-10

**Completed**

* Separate deadlines: organization page now says "organizations register by December 11, 2026"; student page says "students apply by December 17, 2026" (replaces the shared December 17 wording).
* Organization quotes made anonymous ("Past organization participant"). `portfolio.html` still names organizations beside its quotes (not changed).

---
### Session 14 — 2026-12-02 to 2026-12-03

**Completed**

* Workshop page split into two pages (an organization/student switch on one page proved too easy to get wrong):
  * `beyondsurveys/measurement101.html` — the organization page (the poster URL; the Learning Resources card still links here).
  * `beyondsurveys/measurement101-students.html` — NEW student page ("research partners"). Greta sends this link out manually; it is not linked from the Learning Resources page.
  * Both pages have a cream banner under the heading/dates line: a dark tab saying who the page is for ("For non-profit organizations" / "For research partners (graduate students)") and a link to the other page ("Not an organization? Apply as a research partner (graduate student) here →" / "Not a research partner? Register as an organization here →"). Classes: `.aud-banner`, `.aud-current`, `.aud-other`. The earlier JavaScript switch and `data-for` markers were removed.
  * Both pages: heading, dates, banner, then intro/eligibility/deadline text with the photo on the right. Deadline: "organizations register and students apply by December 17, 2026." Eligibility: "non-profits, graduate students and recent graduates globally" plus the Toronto time zone rule. Step card 3: "1:1 organization and student partnerships".
  * Organization page: Step 2 "Register for the workshop →", info-session recording (YouTube `IN7KyTau8mY`),  cost, 2–3 hours per week, organization quotes.
  * Student page: Step 2 "Apply to volunteer →" (`https://forms.gle/8Mb6SAZSKmbAbB3j9`), student recording (YouTube `ygw2HOFwTq0`), "Who can apply" fact (graduate students or recent graduates in education, psychology, social work, health sciences or related field, with experimental design experience), 3–5 hours per week, "This is a volunteer opportunity for students.", two student quotes (attributed "Past student participant"; typo "oppurtunity" corrected).
* `beyondsurveys/learning.html` — card text mentions graduate students and says "register".
* `assets/Measurement101Page.png` — thumbnail retaken (shows the banner on the organization page).

**Still in progress / needs attention**

* Committed and pushed 2026-12-03. `index.html` (impact dashboard teaser) and `impactdashboard.html` are separate work and were left uncommitted.
* The student bullets beside the video were my guess; Greta said "correct for now". Check them against the recorded video.
* The deadline year (2026) is inferred; the page shows no time of day.
* Any shared wording change (dates, eligibility, deadline, photo) must now be made in both pages.
---
### Session 13 — 2026-11-23

**Completed**

* `beyondsurveys/measurement101.html` — info session has happened, so the page now sends visitors through two steps: watch the recording, then register.
  * Hero: two large side-by-side buttons under the intro text and photo (`.cta-row`): "Step 1 — Watch the info-session below" (green, scrolls down to the recording) and "Step 2 · after watching — Register for the workshop →" (brown, opens the workshop registration Google Form). They stack on mobile.
  * Below the buttons, still in the hero: an "Info-session recording" heading, the embedded YouTube player (youtube-nocookie, `https://youtu.be/IN7KyTau8mY`) on the left and "The info session explains" bullets on the right, then an "Important" line in the wine colour (#7A3048) on the plain parchment background, no box, set in Patrick Hand (same font as the dates line) on a single line that ends exactly at the right edge of the Step 2 button (font size = clamp(0.9rem, (100vw - 3.5rem) / 42.5, 1.45rem) plus justified spacing; phones wrap normally). The Info-session recording heading is bold: interested organizations need to watch the info session recording prior to registering for the workshop.
  * Removed: the old "Register for the info session" button and form link, the "Can't attend live?" box, and the "registration link will be shared at the info session" wording.
  * Iteration history in the same session: (1) buttons plus a separate beige band with banner headings above "How the workshop works"; (2) buttons only with an Important box; (3) current version, buttons plus a compact recording row. Greta wanted less duplication and clutter, and the recording visible on the page.
* `beyondsurveys/learning.html` — card link now reads "Watch the info session and register →".
* `assets/Measurement101Page.png` — thumbnail retaken because the hero changed.

**Design decisions**

* The video is embedded (so people can watch without leaving the page) with the title "Info-session recording". No recording date is shown. A static page can't stop someone clicking Register first, so Step 2 is labelled "after watching".
* Workshop registration form: `https://docs.google.com/forms/d/e/1FAIpQLScS503QaozhyM141DfKDtvFcohbQ-g22WVrgceiupcjMkKN0g/viewform?usp=header` (appears once, on the Step 2 button). The old info-session form is no longer linked anywhere.
* The registration button cannot be locked until the video is watched (static site); the page relies on the Step 1 / Step 2 order, the "after watching" label and the Important box.
**Still in progress / needs attention**

* Mixer and feedback session details (Feb 2 and Apr 13, 11am–1pm) can still be added to the "When" box.
* If there is a registration deadline or capacity limit, add it near the Step 2 button.
* Restore a link to the new Measurement 101 content on `learning.html` when it exists (earlier open items still apply).

---

### Session 12 — 2026-11-19

**Completed**

* Workshop dates updated to the confirmed schedule: 10 weeks, February 2 – April 13, 2027 (mixer on Feb 2, feedback session on Apr 13, both 11am–1pm, all online). Replaces "end of January – mid April" and "12-week" everywhere.
* `beyondsurveys/measurement101.html` — hero line now "Running live February 2 – April 13, 2027 · online only"; "When" box says "February 2 to April 13, 2027"; time commitment says "for the 10-week duration" (hours per week unchanged at 2–3).
* `beyondsurveys/learning.html` — card title "(Feb–Apr 2027)", card text and thumbnail alt text use the exact dates.
* `assets/Measurement101Page.png` — thumbnail retaken, since the old image had the old dates baked in.

**Design decisions**

* Mixer and feedback session (Feb 2 and Apr 13, 11am–1pm) are deliberately NOT on the page yet. Greta may add them after the Nov 23 info session.
* The printed poster still says "Jan-Apr 2027"; Greta is fine leaving it.

**Still in progress / needs attention**

* Everything open from Session 11 still applies (post-info-session update, restoring the new content link, QR code in the presenting photo).

---

### Session 11 — 2026-11-02

**Completed**

* `beyondsurveys/measurement101.html` — new standalone page for the Winter 2027 Measurement 101 workshop. This is the URL printed on the M4C poster (`gretajames.ca/beyondsurveys/measurement101.html`). Not in the navbar (same pattern as `inkind.html`); has the standard navbar with no "current" item plus a "← Back to Beyond Surveys home" link under it. Sections: hero (text left, photo right, full-width register button below), "How the workshop works" (three cards mirroring the poster), info-session band (cream, amber borders) with the Important banner, "The details" (when, time commitment, cost, deliverables), past participants (pilot facts, two quotes, classroom photo), questions/attribution, footer, GoatCounter snippet.
* `beyondsurveys/learning.html` — the old Measurement 101 card (which linked to the outdated Google Sites content) is now an announcement: "Upcoming: Measurement 101 Workshop (Jan–Apr 2027)" linking to the new page. The old Google Sites link is removed on purpose; the URL is kept in an HTML comment so it can be restored when the new content is ready.
* `assets/working with laptop.jpg` — 1400px-wide, ~170KB web copy of the hero photo (original 5.9MB `working with laptop - promo video.JPG` was deliberately NOT committed).

**Design decisions**

* Wording rule: the Google Form button says "Register for the info session", never "Join", so visitors don't think it is a meeting link. One form covers both the live info session and the recording request.
* Workshop facts on the page (from Greta): $350 per organization with unlimited staff; end of January to mid April 2027; 2–3 hours per week for the 12-week duration; deliverable is a measurement framework or tool; open to non-profits globally with significant overlap with Toronto's time zone (UTC−5 winter, UTC−4 daylight saving); workshop registration link is shared at the info session, and organizations must attend the info session or watch the recording before registering.
* Info session: November 23, 2026 at 12:00pm EST (UTC−5), 30 minutes, online.
* Register button is full width, 2.2rem bold, directly under the hero text and photo. The CSS rule is `.btn.btn-wide` (two classes) so it overrides the base `.btn` size.
* Eyebrow label sits above the two hero columns so the photo's top lines up with the h1.
* Attribution reads "Offered by Greta James in collaboration with Measurement 4 Change".

**Later in Session 11 (after the first push)**

* Learning Resources card thumbnail replaced: `assets/Measurement101Page.png` is a 16:9 screenshot of the top of the new workshop page (replaces `Measurement101Web.png`, the old Google Sites screenshot, which is no longer used).
* Past-participants photo at the bottom of the workshop page replaced with `assets/presenting program design 101 - web.jpg` (1400px web copy of the 8.8MB original, which is not committed). Alt text is generic ("presenting to a room of workshop participants") because the photo shows a Program Design 101 slide, not Measurement 101.

**Still in progress / needs attention**

* The new presenting photo shows a slide with a visible QR code (MOU feedback document). Confirm Greta is comfortable with that being public.
* After November 23: change the buttons to "Watch the recording" (or point them at the recording link) and update the info-session wording to past tense.
* When the new Measurement 101 content is ready, restore a link to it on `learning.html`.
* Poster typos for Greta to fix: "willl" and "Organizations Impact" (should be "Organization's").
* `index.html` (hub) and `impactdashboard.html` have uncommitted changes from a separate piece of work (impact dashboard teaser) and were not included in this session's commit.
* All earlier pre-go-live checklist items remain open (Formspree endpoint, email, calendar booking link, M4C mailing list link).

---

### Session 10 — 2026-05-22

**Completed**

* Added GoatCounter analytics tracking to all 8 HTML files (`index.html`, `beyondsurveys/index.html`, `beyondsurveys/services.html`, `beyondsurveys/learning.html`, `beyondsurveys/portfolio.html`, `beyondsurveys/workwithme.html`, `beyondsurveys/inkind.html`, `grantersacademy/index.html`). The GoatCounter snippet is placed just before `</body>` in each file.
* GoatCounter account: `gretajames.goatcounter.com` — tracks page views, unique visitors, referrers, browser/OS, screen size, and country. No cookies, no consent banner required.
* To ignore your own visits: visit `https://gretajames.ca/#toggle-goatcounter` once in each browser you use. Sets a cookie that tells GoatCounter to skip you sitewide.
* To reset stats (e.g. after testing): go to GoatCounter dashboard → Settings → delete all pageviews.

**Still in progress / needs attention**

* (Same as Session 9 — no new items)

---

### Session 9 — 2026-05-14

**Completed**

* Diagnosed and resolved missing Session 8 changes on live site: two commits had been made locally but never pushed to GitHub.
* GitHub had auto-created a `CNAME` file when the custom domain `gretajames.ca` was configured — pulled that commit, merged, and pushed all local commits. Site now live at gretajames.ca.

**Still in progress / needs attention**

* (Same as Session 8 — no new items)

---

### Session 8 — 2026-05-13

**Completed**

* `beyondsurveys/portfolio.html` — Several card and UX improvements:
  * Removed the permission-pending warning card from the Food Bank of Waterloo Region entry (permission confirmed)
  * Hid the Scoping a Housing Program card by wrapping it in an HTML comment — will uncomment when the video presentation is ready
  * Changed all expand hints from "Tap for details ▼" → "Click for details ▼"
  * Added a "Click to collapse ▲" hint that appears at the bottom of each card when expanded — injected via JS so it applies to all cards automatically (including the housing card when it's restored)

* `index.html` (hub About page) — Two changes:
  * Belief callout text rewritten to a two-bullet format with links to both projects: "A well-functioning social service sector needs two things: [bullet: Effective impact evaluation → Beyond Surveys Consulting] [bullet: Financial incentives → Granter's Academy] That is what I am working towards."
  * Current Projects section repositioned: now uses the same `260px | 1fr` column grid as the about section above it, so the notebook sits directly under the bio text column rather than centred on the full page. An empty div in the left column carries the green callout border and background downward, making the green sidebar appear to run continuously from the callout all the way to the bottom of the notebook. The two sections are flush (no vertical gap between them) to keep the green seamless.

**Design decisions**

* The green callout extension is a purely decorative empty div — it has no text and no semantic role (`aria-hidden="true"`). It is hidden on mobile via CSS (`display: none` at ≤660px) since the single-column mobile layout doesn't benefit from it.
* The collapse hint on portfolio cards is created in JavaScript rather than added to each card's HTML, so it automatically applies to any card added in the future (including the housing card when uncommented).

**Still in progress / needs attention**

* Scoping a Housing Program portfolio card is hidden — uncomment when video is ready (search for "Card 5: Scoping" in `beyondsurveys/portfolio.html`)
* Work With Me page still just the form — may want a brief intro line above the form heading
* All pre-go-live checklist items remain open (Formspree endpoint, domain, email, M4C link, calendar booking link)
* Granter's Academy tagline placeholder still in `grantersacademy/index.html`

---

### Session 7 — 2026-05-07

**Completed**

* `grantersacademy/index.html` — Coming soon stub page built from scratch:
  * Distinct slate blue palette (see Section 13 of `project-spec.md` for all hex values) while sharing parchment background and ink/deep-brown text with the rest of the site
  * Layout: minimal navbar (← Greta James back-link only), hero with "Coming Soon" eyebrow + title (no tagline — commented placeholder left in code), about paragraph, "Up first" callout card for the Lunch & Learn, mailing list CTA button (links to Google Form), footer
  * Two-column about section: program description text left, `assets/Lunch and learn.png` right (50/50 grid, stacks on mobile)
  * Hero banner padding reduced to `3rem 0 2rem` after review
  * Mailing list link saved: Google Form URL used on the page and saved to memory for future sessions
  * HTML comment left for tagline — add `<p class="hero-tagline">` when ready; CSS stub also commented in

* `index.html` (hub About page) — container `max-width` widened from 860px → 1040px to match Beyond Surveys

* `CLAUDE.md` — Layout Container spec added to Design Cheat-Sheet (all pages use `max-width: 1040px`)

* `project-spec.md` — Section 13 added: full Granter's Academy design spec (palette, audience, navigation, mailing list link)

* `beyondsurveys/services.html` — Several updates:
  * Hero intro text changed to "There are three ways to work with me. Select the path that best fits your organization's needs and budget."
  * Intro paragraph font size reduced from 1.4rem → 1.05rem so text sits on one line
  * Path 1 action link now goes to `workwithme.html#enquire-form` (was a mailto)
  * Path 2 action link renamed to "Match me with a student →", also goes to `workwithme.html#enquire-form`
  * Path 3: "Get extra support →" link added above "Browse learning resources →"; both link correctly
  * In-Kind Support link now goes directly to `inkind.html` (was routing through workwithme.html with a source param)
  * "Not sure" CTA updated: new wording and link to `workwithme.html#enquire-form`
  * Card expand JS fixed: now sets both `min-height` and `max-height` to the tallest card's scrollHeight so all three cards are exactly equal height when expanded and flex pushes links to the bottom

* `beyondsurveys/workwithme.html` — Stripped to navbar + Get in Touch form + footer only:
  * Page intro, track cards, "not sure" CTA, and in-kind section all removed
  * Unused CSS removed (~120 lines)
  * Form updated: static `_subject` field replaces the old dynamic path-tracking hidden field; "Which services are you interested in?" checkbox question added (Direct Consulting, Student Support, Workshops, Undecided — multi-select)
  * Source-tracking JavaScript removed; only the form submit/confirmation handler remains

**Design decisions**

* Granter's Academy uses a distinct slate blue accent palette to signal it's a different project from Beyond Surveys, while sharing enough tokens (parchment, ink, deep-brown) to feel part of the same personal brand
* "Lunch and learn.png" is an AI-generated overhead table shot — chosen because it directly depicts what the Lunch & Learn format looks like and crops cleanly into the 50/50 grid layout
* Services page links all now route to the Work With Me form rather than mailto or source-param URLs, as source-param tracking was removed by design

**Still in progress / needs attention**

* Work With Me page is currently just the form — may want to add a brief title or intro line above the form heading in a future session
* All pre-go-live checklist items remain open (see Section 12 of `project-spec.md`)
* `grantersacademy/index.html` — tagline placeholder left for when a tagline is ready
* Full Granter's Academy site is a future project; only the stub is in scope for now

---

### Session 6 — 2026-05-06

**Completed**

* `beyondsurveys/services.html` — Services page substantially redesigned:
  * Opening paragraph text enlarged to 1.4rem to fill full container width
  * All visible "Track" terminology replaced with "Path" (card IDs and URL params kept as track1/track2/track3 for anchor link compatibility)
  * Track card boxes replaced with a parchment/scroll aesthetic: graduated radial-gradient backgrounds (freshest parchment on Path 1, most aged on Path 3), amber border, and CSS scroll roll pseudo-elements (::before/::after ovals peeking above and below each card, z-index: -1)
  * Full-width hero banner behind "Services" heading: "banner path in woods.png" as a CSS background image with a 65%-opacity green linear-gradient overlay — text remains white and legible
  * "Path in the woods.png" added to the In-Kind Support section as a left-side image with text floated right
  * Tap-to-expand cards: cards start collapsed at 165px showing only the path title, "Best for…" subtitle, and "Tap to read more ▼" hint; tapping any card expands all three simultaneously to equal height (measured via scrollHeight); tapping again collapses all three; scroll rolls appear only when expanded; link clicks do not bubble up to the card toggle
  * Path 2 h2 shortened to "Path 2 — Student Support"; Path 3 shortened to "Path 3 — Workshops" so all three titles fit on one line and the expand hint is consistently visible

**Design decisions made (not previously in spec)**

* Hero banner uses CSS multi-layer background shorthand: `linear-gradient(rgba…) url(…) center / cover` — the gradient sits on top as a colour wash, the image behind it. This technique requires no extra HTML elements.
* Tap-to-expand uses `scrollHeight` (not a fixed large max-height) so the animation runs only as far as the content actually extends; tallest card's scrollHeight is applied to all three so they stay equal when open
* Scroll rolls (::before/::after) use `display: none` on non-expanded cards — while overflow:hidden would clip them anyway, being explicit avoids any rendering edge cases
* Collapse/expand is group behaviour: one tap affects all three cards, keeping the page tidy and the cards visually consistent at all times

**Still in progress / needs attention**

* **Next session prompt:** Consider merging the Work With Me page and the Services page — they currently have substantially overlapping content (both describe the three paths and offer ways to get in touch). A combined page would reduce redundancy and simplify navigation.
* `grantersacademy/index.html` — not yet built; deferred (content still in progress)
* All pre-go-live checklist items remain open (see Section 12 of `project-spec.md`)

---

### Session 5 — 2026-05-05

**Completed**

* `beyondsurveys/index.html` — Beyond Surveys home page substantially reworked:
  * Intro section restructured as a 50/50 two-column flex layout: new condensed text (two paragraphs) on the left, `assets/generic consulting image.png` on the right
  * h1 heading enlarged from 1.9rem to 2.5rem, forced line break removed, word "actually" removed — now reads "Build measurement capacity your organization owns"
  * CTA/pricing banner: Patrick Hand bold tagline added above pricing links — "Let's build a measurement system you understand, you own, and you can grow independently!"
  * Approach section replaced "Our approach" h2 + four prose paragraphs with a two-column layout:
    * Left (~40%): CSS circle (cream background, amber border, `aspect-ratio: 1`, `border-radius: 50%`) containing "I help organizations:" bullet list in Patrick Hand
    * Right (~60%): new "Why Beyond Surveys?" heading with rewritten survey-problem text and bullet list

* `beyondsurveys/style.css` — container `max-width` widened from 860px to 1040px; applies to all Beyond Surveys pages

* `beyondsurveys/learning.html` — Learning Resources page rebuilt:
  * Intro text reduced to one sentence plus "I am always building new content."
  * Four-step TOC flow removed entirely
  * Page intro restructured as two-column flex: heading + framing + notify-link on the left; callout on the right
  * Callout went through several iterations this session (green text block → teal typography → terracotta → burgundy/circle → banner). Final design: left-pointing ribbon banner using CSS `clip-path: polygon()`, burgundy background (#7A3048, chosen by Greta), white Patrick Hand heading, white body text
  * Resource cards replaced with a 3-column CSS Grid video layout:
    * Sessions 1 and 2: 16:9 YouTube thumbnails fetched from `img.youtube.com/vi/[ID]/hqdefault.jpg` (no API key needed); circular play button overlay with hover animation; clicking thumbnail opens YouTube video
    * "Common Survey Design Mistakes" and "Other Ways to Measure Your Impact": matching 16:9 parchment placeholder with "Coming soon" in Patrick Hand; not clickable; slight opacity reduction
    * M4C partnership attributed with a live link in both active cards
  * Grid is responsive: 3 columns → 2 columns (≤ 760px) → 1 column (≤ 480px)

**Design decisions made (not previously in spec)**

* Container widened to 1040px globally — two-column layouts on the home page felt cramped at 860px; all Beyond Surveys pages benefit from more breathing room
* CSS circle on home page approach section uses `aspect-ratio: 1` + `border-radius: 50%` + 17% internal padding to keep text within the safe circular area; converts to a rounded box on mobile (≤ 680px)
* YouTube thumbnails: `hqdefault.jpg` (480×360, 4:3) is displayed in a 16:9 wrapper with `object-fit: cover` — slight crop but reliable without API access
* Callout banner shape implemented with `clip-path: polygon(28px 0, 100% 0, 100% 100%, 28px 100%, 0 50%)` — a left-pointing arrow that visually "points back" at the content it references
* Burgundy (#7A3048) added as a fourth accent colour — used only for the Learning Resources callout banner; provides contrast against the amber/brown/green palette without clashing

**Still in progress / needs attention**

* `grantersacademy/index.html` — not yet built; deferred (content still in progress)
* Two resource link placeholders on home page (`href="#"` below the lifecycle graphic) still need updating once learning module anchors are confirmed
* All pre-go-live checklist items remain open (see Section 12 of `project-spec.md`)

---

### Session 4 — 2026-04-03/04

**Completed**

* Project infrastructure reorganised for session efficiency:
  * `CLAUDE.md` — created with session start/end protocol, design cheat-sheet (palette, typography, nav), build status table, 4-step wrap-up protocol, spec section index, shared CSS instruction, collaboration preferences
  * `project-notes.md` — trimmed to build log only (~80 lines vs. ~700); all spec content extracted to `project-spec.md`
  * `project-spec.md` — new file containing all spec sections 1–13 with line-range index at top for targeted reads
  * `beyondsurveys/style.css` — shared stylesheet created; tokens, reset, container, nav, bio card, footer and shared responsive rules extracted from `beyondsurveys/index.html`
  * `beyondsurveys/index.html` — updated to load shared CSS; SVG lifecycle graphic built to replace placeholder; body text widened to full container; resource links centred; bio card centred

* All remaining Beyond Surveys pages built:
  * `beyondsurveys/services.html` — intro, three equal-height track cards (CSS grid, `align-items: stretch`), stacked action links, "Not sure which track" CTA, In-Kind Support banner (amber borders)
  * `beyondsurveys/learning.html` — green-border framing section, four-step horizontal TOC flow (responsive: vertical on mobile), "Getting Started" parent card with two session sub-items, two Coming Soon muted cards with badge
  * `beyondsurveys/portfolio.html` — two-column card grid (`align-items: start`), five portfolio examples with project-name-only titles, permission notice on Market Dollars, video placeholder on Scoping Housing, pull quotes on Measurement 101, dashboard image on Community Needs Survey, mini bio card
  * `beyondsurveys/workwithme.html` — compact three-column track cards (equal height via grid stretch), three button visual weights (green fill / outlined brown / outlined amber), shared enquiry form with JS source-param routing, JS replaces form with confirmation on submit
  * `beyondsurveys/inkind.html` — standalone in-kind application page, not in navbar, accessible only from Work With Me; has standard nav (no active item), page-title intro, in-kind form with JS confirmation

**Design decisions made (not previously in spec)**

* Track cards on Work With Me use `align-items: stretch` (not `start`) so all three cards match height; `flex-grow: 1` on description paragraph pushes buttons to bottom of every card
* In-Kind Support application moved to dedicated `inkind.html` rather than a section at the bottom of `workwithme.html` — keeps the Work With Me page focused and makes the in-kind application feel appropriately separate
* Portfolio card order changed from spec order: Row 1 = KPI System + Community Needs Survey; Row 2 = Scoping Housing + Measurement 101; Row 3 = Market Dollars (full width) — two longest cards together, permission-pending card alone for maximum visibility
* "Example N —" prefix removed from portfolio card titles — project names only
* SVG lifecycle graphic: two circular diagrams, labels at radius 110, 14° arc gap per step, scroll container on mobile (`min-width: 640px`); caption changed to "grounded, useful and yours"
* Home page body text widened to full container (removed `max-width: 680px`) to match lifecycle graphic width; resource links centred; bio card centred

**Still in progress / needs attention**

* `grantersacademy/index.html` — coming-soon stub not yet built; deferred (Greta still drafting content)
* SVG lifecycle graphic label positions may need minor visual tweaks after browser review
* All pre-go-live checklist items remain open (see Section 12 of `project-spec.md`)

---

### Session 3 — 2026-04-02

**Completed**

* `index.html` — notebook graphic redesigned and belief callout revised:
  * Cards now pivot from `transform-origin: left bottom` — tops fan away from the book, bottoms stay tucked behind the cover
  * Card positions changed from negative rotation (top leaning in) to positive rotation: card-1 (Beyond Surveys) at `rotate(8deg) top: 25px`, card-2 (Granter's Academy) at `rotate(14deg) top: -55px` (user adjusted to -55px)
  * "Learn more →" on card-1 pushed to bottom-right with `align-self: flex-end`
  * Notebook wrapper expanded to 640×520px to accommodate wider fan footprint
  * Label text on cover ("Greta James / Projects") centred with `text-align: center`
  * Belief callout stretched to bottom-align with bio column: `align-items: stretch` on grid, `flex: 1` on callout
  * Belief callout font size increased to `1.2rem`, line-height to `1.85` to fill the box
* `beyondsurveys/index.html` — Beyond Surveys home page built:
  * Beyond Surveys navbar: `← Greta James` back-link (left, secondary) + `Home | Services | Learning Resources | Portfolio | Work With Me` (right); back-link hides on screens ≤ 760px to save space
  * Intro section: brand eyebrow, h1 heading, Patrick Hand tagline, two positioning paragraphs; "free resources" links to `learning.html`
  * Pricing/CTA block: cream background, amber top and bottom borders, italic text with bold green links; consultation link uses `mailto:` for now with TODO comment
  * Our Approach section: four paragraphs of prose followed by lifecycle graphic placeholder (clearly labelled, dashed amber border) and two resource links (placeholder `href="#"` pending learning module pages)
  * Mini bio card: circular headshot, two-line bio, "Learn more about Greta →" back-link; cream card with amber circle border and subtle shadow

**Design decisions made (not previously in spec)**

* Back-link "← Greta James" hidden at ≤ 760px (not ≤ 660px) — the 5-item consulting nav already crowds at tablet widths; the hub is still reachable via direct navigation
* Consultation call CTA on home page links to `mailto:` (not `workwithme.html`) — the Work With Me page form isn't built yet; TODO comment marks where the booking link goes
* Resource links (Common survey design mistakes, Other ways to measure your impact) use `href="#"` placeholder — will link to learning module anchors once `learning.html` is built
* Mini bio card uses circular crop (border-radius: 50%) rather than the rectangular headshot on the hub page — suits the smaller card format

**Still in progress / needs attention**

* `beyondsurveys/index.html` — SVG lifecycle graphic (two circular diagrams, "The usual story" / "A better way") deferred to next session; placeholder div in place with full spec reference
* `grantersacademy/index.html` — coming-soon stub still not built; spec not yet written (discussed: needs more content planning before building)
* All remaining `/beyondsurveys/` pages not yet built: `services.html`, `learning.html`, `portfolio.html`, `workwithme.html`
* All pre-go-live checklist items remain open (see Section 12 of project-spec.md)

---

### Session 2 — 2026-04-01

**Completed**

* `index.html` — full hub page built and revised:
  * Sticky navbar with About (static, amber underline), Beyond Surveys Consulting, and Granter's Academy
  * Two-column about section: left column holds headshot + belief callout stacked; right column holds name heading + three bio paragraphs
  * Belief callout styled with Patrick Hand font, quiet green left border, faint green-tinted background — positioned directly below photo
  * CSS-only notebook graphic (no image files) scaled to 1.5× original design: 278×435px cover with spine and label, two 330×402px fanning project cards. Back card (Granter's Academy) raised to `top: -35px` so its title tab is visible above the front card. Third card slot reserved in commented HTML and CSS for future use.
  * Hover interaction: each card slides 15px outward while holding rotation angle
  * Mobile tap-to-reveal drawer (JS swap at ≤ 660px breakpoint)
  * Quiet footer with email and LinkedIn links
* `build-process.md` — new plain-English documentation covering site architecture, tech choices, component descriptions, and a how-to-change guide for common edits
* `project-notes.md` — hub page styling notes and navbar spec updated to reflect all design decisions made during build

**Design decisions made (not previously in spec)**

* Belief callout repositioned from bottom of bio text to left column below photo — keeps the left column visually balanced and creates a natural pause between photo and bio
* Belief callout font set to Patrick Hand — distinguishes it from the Georgia body text and gives it a personal, handwritten quality consistent with the notebook aesthetic
* Notebook scaled to 1.5× for visual impact at desktop viewport widths; rotation angle on back card reduced from −12° to −9° to compensate for the wider card size (otherwise the tilt would be too steep)
* Back card raised with 50px top padding on the notebook scene (rather than clipping) so the title tab appears clearly above the cover without overflow issues
* Granter's Academy added to navbar (in addition to the notebook card) so it is accessible via direct navigation, not only through the notebook graphic

**Still in progress / needs attention**

* `grantersacademy/index.html` — coming-soon stub page not yet built; Granter's Academy links in navbar and notebook card currently 404
* All `/beyondsurveys/` pages not yet built
* All pre-go-live checklist items remain open (Formspree, domain, email, Food Bank permission, calendar links — see Section 12 of project-spec.md)

---

### Session 1 — 2026-04-01

Initial project setup. `project-notes.md` written as handoff spec. Repository created at `gretajames.github.io`. No HTML files built.
