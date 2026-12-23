# Co.Society, website redesign

Not a Sicario page: built for the Co.Society website itself, not submitted through submit_page. Local preview: http://localhost:4211 (launch config "co-society").

## Sources
- Content: Claude artifact "Co. Society, ny hemsida: skiss" (English page), copy saved to `source/content-english.html`, images in `source/blobs/`.
- Brand guide (Tamara): `source/brand-guide.pdf`. Black, espresso #4D3F31, warm grey #DEDAD6, dark warm gradient, glass elements. Belezza and Google Sans Flex.
- Art direction (Tamara): `source/art-direction.pdf`. Dark hero with glass nav, large interior, grey-to-dark statement, asymmetric image pair, three steps, project grid, giant wordmark footer.

## Decisions
- Belezza is not freely available: Bellefair stands in through `--serif`. Drop in the licensed Belezza files and it takes over automatically.
- House rules kept: the artifact's serif italics, numbered eyebrows and all caps labels, and Tamara's all caps nav and buttons, were all set upright, removed or put in sentence case.
- Calm motion only (brief): reveals, the statement filling as you scroll, the step image following the step being read, a slow scrolling landing page mockup. No 3D models.
- Email: sales@cosociety.co, from the artifact (Tamara's PDF shows cosociety.io).

## Open
- Lewa Bostad quote says "With Volten": kept verbatim, confirmed by the prototyper on 2026-12-18.
- Book a demo opens an email; swap in the Microsoft Bookings link when available.
- Project "Step inside" links point to the contact section until real tour URLs exist.
- Unit selector data is example data, labelled on the page.

## Vercel
Vercel scope: akeo-zan
Vercel project: co-society
Production: https://co-society-chi.vercel.app
Status: deployed 2026-12-18 (not submitted to Sicario, by design)

## Rebuild 2026-12-18 (after feedback: brand guide and art direction not followed)
- Rebuilt on Tamara's art direction section order: dark hero with full-bleed interior and glass card, white statement fade, asymmetric pair, rounded dark band with floating renders, framed image with glass pill and round button, three steps with grey circles, black closing section with carousel and giant wordmark footer.
- Imagery: Tamara's own interiors and architecture extracted from art-direction.pdf (assets/t-*.jpg). Client project renders warm-graded to sit in the palette (assets/p-*.jpg).
- Radii measured from her PDF: 8px images, 10px cards, full pills. Pure white background. Cards follow the brand guide samples (stone, light gradient, dark with warm glow).
- Nav and buttons kept in sentence case: house rule "no all caps" not set aside.
- Fonts self-hosted from the files the prototyper added: Belleza (display) and Google Sans Flex (text), as subset woff2 in site/assets/fonts with their OFL licences. Previous version saved as source/index-v1.html.
- Rebuild deployed to production 2026-12-18 (https://co-society-chi.vercel.app), not submitted to Sicario.

## Rebuild 3, 2026-12-18 (prototyper: use ALL artifact text, Tamara as art direction only)
- Content and section order now follow the artifact exactly: hero, logos, why we exist, the cost of waiting, what's included (6 cards with Read more lists), who it is for, cases and quotes, the meeting in the model, the unit selector, about us, contact.
- Two-way text check: every artifact line is on the page; the only page text not in the artifact is the phone "Menu" button.
- Left out: the sketch section numbers ("01 Hero" to "11 Contact"), house rule on numbered section tags. ROOMS, LIVING AREA, PRICE, FEE, FLOOR PLAN set in sentence case (house rule: no all caps).
- Kept verbatim although they are internal notes: "[Name, title, company] · Draft, to be approved by the client", "Booking calendar embedded from Microsoft Bookings", "Sketch note: team photo to come." Replace before the client sees it.
- Project cards now link to the real tours on dashboard.cosociety.io (from the artifact). Demo time slots open an email to sales@cosociety.co until the Bookings link arrives.
- Tamara's direction kept for the look: palette, Belleza and Google Sans Flex, her interiors, 8px/10px radii, glass pills and cards, rounded dark band, black closing with wordmark. Artifact images warm-graded (assets/g-*.jpg).
- Deployed to production 2026-12-21 (https://co-society-chi.vercel.app), not submitted to Sicario.

## Features section, 2026-12-21 (Pastel comment #1, usepastel.com/link/4lyjl7n3)
- Feedback: the "What's included" card grid did not look right; asked for alternatives, scroll animation allowed.
- Built three options (pinned story, stacked cards, horizontal strip); prototyper chose Option 1, the pinned scroll story. The three-option build is kept in source/index-v4-three-options.html.
- Deployed to production 2026-12-21. Not submitted to Sicario.

## Pastel round 2, comments #2 to #28 (2026-12-21), local only
- Prototyper decisions: one tone in every headline across the site (no grey second tone); motion as asked, judge later if too much.
- Done: button hover copied from flatlineagency.com, studied live in Chrome (the arrow leaves on the right, a twin arrow enters on the left and the label moves over; no label roll, no light); no dark strip behind the menu; logo turns dark over light sections; hero gradient with cursor light; hero picture framed on scroll (Spyker); logos one moving row, faster on scroll; manifest images on outer margins with hover swap; calculator, selector (10 col) and contact narrowed and centred; band full screen with images drifting from the centre, frame grows on exit; centred wider progress with arrows either side; one centred quote at a time; meeting dark with gradient and scroll zoom; participants card and glass ball removed (#19, #20: "4 participants", Anna, Daniel, Sara no longer on the page); selector glass restyled dark, real white floor outlines; facts 2 by 2; founder quote beside the portrait without the card; footer wordmark 4% white with cursor light.
- Floor plan now carries A-301's room labels (sentence case). The artifact's 2 room and 1 room plan labels are still not on the page.
- Backup before this round: source/index-v5-before-pastel.html.
- Motion corrected from measurements in Chrome (2026-12-21). #7 hero and #12 band follow spykercars.com: full size until 40% scrolled past the top, then the whole picture scales evenly to 80% by the time it is fully past, square corners, white page around it; hero picture moves inside at 19.2% of the scroll in a 120% tall layer. Band shrinks only as it leaves. #18 meeting follows the flatlineagency.com header: a 200vh track, a centred portrait card 10.8vw by 28.1vh (44vw by 59vw on phones, my choice) with square corners, which opens to full size in one timed 1.1s ease out (cubic-bezier(.22,1,.36,1)) once the track is 49% of a screen in, and closes the same way. Backup: source/index-v7-before-measured-motion.html.
- Edge fixes (2026-12-21): the nav logo is now two layers, dark underneath and white on top clipped to wherever the logo sits over a dark area, so it splits exactly along a picture edge (side or top/bottom). The opened meeting image now reaches the screen edges (the meeting section lets it overflow sideways only). Backup: source/index-v8-before-edge-fixes.html.
- Round 3 (2026-12-21), from the prototyper in chat: What you get shows each feature's bullets openly (Read more button removed) and the photo's progress bar is gone. Carousel arrows moved to the right margin with their bottom edge level with the bottom of the first photo (on phones they sit right aligned under the cards); the progress bar stays centred below. Pill buttons get the erco.com hover light, measured in Chrome: 120px round spot, warm white #fcfbf0, full at the centre and gone at 70% of the radius, position follows the cursor at 10% per frame and strength at 13.5% per frame (about 0.25s in, 0.45s out). ERCO's spot is full strength on a pale yellow button; on our dark pills it peaks at 20% so the white label stays readable (my choice, variable --sp). Backup: source/index-v9-before-round3.html.
- Artifact media (2026-12-21), from the prototyper in chat: hero photo replaced with the artifact's hero video (80 s, no sound; originals in source/artifact-media/, checksum verified). Re-encoded to assets/hero-walk.mp4 (1600 wide, 11 MB) and assets/hero-walk-m.mp4 for phones (960 wide, 5.3 MB), poster hero-walk-poster.jpg; paused for reduced motion. The meeting screen now uses the artifact's room image with its moving webcam panel (four 50-frame strips, 5 s, as in the artifact). My choices: when the screen opens, the image slides so its right edge meets the screen edge, otherwise the webcam panel falls outside the view; the panel sits 1.6% further right than in the artifact so it fully covers the "1 participant" panel baked into the photo. Backup: source/index-v10-before-artifact-media.html.
- Hero video split (2026-12-21), from the prototyper in chat: the hero video now plays the "Step inside / from anywhere" animation measured on cosociety-redesign.vercel.app (read from its GSAP code): 260vh track, pinned stage, 3:4 frame clamp(180px,22vw,420px) grows to full screen with power2.inOut, video scale 1.25 to 1, words part by 60% of their width and fade with power2.in from 0.05 to 0.65 of the timeline, then a 0.25 hold; scrub smoothing about 0.6 s. Replaces the earlier Spyker hero scale (#7). My choices: the words use the site's heading font (Belleza) and the 8px picture radius instead of the reference's sans 500 and 22px; the reference caption "Alone or together with a sales rep, in real time." is left out because it is not in the artifact text; on phones the words sit above and below the frame and part vertically, since the reference's side by side layout runs off a 375px screen. Backup: source/index-v11-before-split-hero.html.
- Round 4 (2026-12-21), from Tamara in chat. Backup: source/index-v12-before-erco-menu.html.
  - Main menu after erco.com, measured in the browser: glass pill (16% white, 40% shade, 40px blur), 0.5px hairline, a 0.75px outline lit by a 100x40px light under the cursor, other items dim to grey on hover (0.2s). The menu turns light (80% white, dark text) over light backgrounds, and the logo turns dark. The tone is read from the actual pixels behind them, including photos and the hero video. "Book a demo" in the menu has the arrow hover.
  - Page now dominantly dark: the white sections sit on #0c0a08 (override block "Dominantly dark page" in the CSS).
  - Hero H1 is smaller: clamp(36px,3.9vw,74px).
  - Load and reveals after spykercars.com, read from its code: ease cubic-bezier(.625,.05,0,1), 0.8s. Headings reveal letter by letter (0.018s apart, lines 0.05s apart). Body text fades in line by line. Images open from a 60% centred clip while the picture settles from 110% scale (0.9s). Reveals start at 72% of the screen. The preloader is a dark cover with the logo; it lifts while the logo travels to the menu, then the hero text arrives. All of this is skipped with reduce motion.
  - Background (later the same day): one soft gradient the height of the screen, black at the top to brown #3a2e23 at the bottom, fixed while the content scrolls over it. The warm cursor light moved from the hero onto that same fixed layer, so it shows across the whole page. It is softer and wider than before: 62vmax, 17% at the centre (was 36vw at 34%), and follows the cursor more slowly. The sections no longer paint their own backgrounds.
- Opening, 2026-12-21. Backup: source/index-v13-before-split-first.html.
  - The "Step inside / from anywhere" split is now the first thing on the page; the separate hero block is gone.
  - The title, text and buttons sit over the video. They arrive (letter and line reveal) once the video has opened to 95%, and leave again if you scroll back below 80%. A soft dark shade from the top keeps them readable.
  - The track is 320vh (was 260vh), with a longer hold at the end (timeline x1.6, was x1.25), so the copy stays on screen for about a screen of scrolling.
  - "Selected projects for" above the logo strip is removed; the section keeps the accessible label "Client logos".
  - Design overlays: a bar at the bottom centre with two toggles. Grid shows the page margins and 12 columns with 24px gutters (key G, ?grid). Paddings shows every section's top and bottom padding, tinted with its value (key P, ?pad). Both are remembered per browser. Remove the bar (#devBar) before launch.
- Later the same day: the hero copy is at the bottom of the open video. Over the hero the header always stays white logo / dark menu.
  - The menu outline is more visible: a 1px edge plus a larger cursor light. The same light is on the main CTAs (one 1px outline, own border hidden) and on the calculator cards (20% black frost, no border, no gradient).
  - The calculator title is centred.
  - Uniform spacing: every section has var(--sec) above it and nothing below, so every gap between sections is the same. --sec is now clamp(120px,11vw,200px) (was clamp(110px,10vw,170px)).
- Projects carousel (2026-12-21). Backup: source/index-v14-before-drag-carousel.html.
  - It is now script-driven: drag with mouse or touch, flick with momentum, snap to a project. Trackpad side-scroll, the arrows and the arrow keys still work.
  - The project in focus at the left is large (34vw x 40vw); the others are small (25vw, 4:3). Sizes blend while dragging.
  - The progress line and the arrows sit on one row below it.
  - The large decorative quote mark above the testimonials is removed; the founder quote in About keeps its own.
  - Carousel (later): each project keeps its own uneven shape (34x40, 30x22.5, 22x27.5, 30x22.5 vw in focus). Out of focus it is the same shape at 70%. The whole carousel shrinks on short windows, so the focused image, its title and the controls always fit.
  - Testimonials: gold gradient text that drifts slowly, plus a warm light that follows the cursor across the letters. The indicator is one 2px line like the carousel's.
- Meeting section (2026-12-21). Backup: source/index-v15-before-meeting-2col.html.
  - The pinned zoom is gone. Title on the left, body on the right, and the meeting picture below at full content width in its own 16:9 ratio, with the webcam panel.
  - It uses the same clip reveal as other images.
- Band "Everything to lease & sell" (2026-12-21). Backup: source/index-v16-before-calm-band.html.
  - The random fly-out from the centre is replaced by a fixed, even arrangement around the title: 11 images on desktop, 6 on phones.
  - Each image floats about 5-6px over 16-24 s and shifts a few pixels with the mouse. They fade in one after another when the band comes into view.
  - The carousel progress line spans 8 grid columns. All indicators are 1px.
- Logo is now a vector: site/assets/logos/cosociety.svg is the official SVG from cosociety.io (165×32, white paths). It is used in the header, the preloader, the footer brand and the big footer wordmark (2026-12-21).
  - The footer wordmark is a dark imprint (black at 20%). A dim, warm light (peak 7.5%) follows the cursor slowly and fades in over 1.6 s.
  - The PNG logo is still in assets/logos/ but no longer used.
- Fix (2026-12-21): the band code had defined `function show()`, which replaced the reveal system's `show(el)` in the same script. Nothing revealed and images stayed mid-animation. The footer light also reused `lx` from the logo ticker. They are renamed to bandShow and a private scope.
  - Lesson: all page JS shares one function scope, so new names must be unique.
- Band, take 3 (2026-12-21). Backup: source/index-v17-before-scroll-band.html.
  - 14 images (8 on phones) sit in two overlapping rings spread evenly around the title.
  - Scrolling moves each image outward and grows it slightly, at its own depth, so they slide over each other. There is no timed drift, and only a few pixels of mouse parallax.
  - Each image is pushed out just enough to keep the title and text clear.
  - Entrance: each image opens from its centre with the same clip reveal as the other images on the page, staggered.
- Band: 8 images (5 on phones). They move outward only (2026-12-21).
  - Removed: the shared vertical drift, and the band's exit shrink, so the band no longer shrinks as it scrolls away.
  - The title clearance is computed once from the layout.
  - Verified: each image's distance from the centre grows steadily across 9 scroll positions.
- The open item in "What you get" has more padding, and its points use 3px dots instead of dashes.
- Light "What you get" (2026-12-21). Backup: source/index-v18-before-light-included.html.
  - A fixed #lightBg layer in warm cream (#efe9e1) cross-fades with scroll: in over the 85vh before the section pins, out over the 85vh as it leaves, eased with smoothstep.
  - Past halfway, html.lightsec turns the section's text and lines dark (1.2 s colour transition), and the header takes its light look (dark logo, light menu).
- Carousel (2026-12-21): the height now uses where the pictures really start plus the full caption block, measured from positions, so titles and buttons are never cut.
  - Desktop sizes are 30% larger: [[33.8,39.8],[39,29.3],[28.6,35.8],[39,29.3]]vw in focus; thumbnails are focus/1.3.
  - The title is on two lines.
- Testimonials are now white at 60-90% opacity (40-10% transparency) in the drifting gradient, with the cursor light kept.
- Carousel focus is now centred (2026-12-21). Backup: source/index-v19-before-center-focus.html.
  - The focused slide's centre is placed in the middle of the carousel's content box, and it opens on project 2 so there are neighbours on both sides.
- Carousel now loops endlessly (2026-12-21). Backup: source/index-v20-before-loop-carousel.html.
  - The 4 projects are cloned once (aria-hidden, tabindex -1). The position is unbounded, each element sits at its wrapped distance from the focus, and the focus is centred.
  - Clones copy their original's reveal classes through a MutationObserver.
  - The progress bar is a quarter-width segment that shows the current project.
- Arrow buttons (.cbtn): flat frosted fill rgba(18,15,12,.45) with blur and no radial gradient. They share the same 1px light ring as the other buttons (outlineLight 'bring'). The focus ring shows only for keyboard use (:focus-visible), so there is no orange ring after a click.
- Pills now match the menu's Book a demo (2026-12-21): own 1px border at 16% white (30% on hover), with the moving light ring on the border (inset -1px, light only, no base ring).
  - The calculator card ring rule is scoped to `.calc .bcard>.bring`, so it no longer reaches the pill inside the card.
- Unit card (.sel-panel) now matches the calculator cards: frosted rgba(0,0,0,.2) with blur(28px), no border, and the light edge ring that follows the mouse (2026-12-21).
- "What you get" is on the 12-column grid (desktop, 2026-12-21). Backup: source/index-v21-before-fa-grid.html. The list spans cols 1-4, col 5 is open, and the picture spans cols 6-11 at height 100vh-140px. Verified against #gridOv at 1440px.
- "What you get" picture is now a 5:4 box in cols 6-11 (2026-12-21). Backup: source/index-v22-before-fa-square.html. The landing-page and portal screens sit centred (9% inset all round) on a blurred, darkened copy of their own screenshot. The white browser fill is gone (#1a1612), on desktop and phone.
- Light background now runs through the services section (#services, "Built for those who lease & sell property") (2026-12-21). Backup: source/index-v23-before-light-services.html. Dark text there while lightsec is on. The fade-out is driven by the bottom of #services: fully light until it rises to ~half the screen, then fades to dark before the carousel.
- Carousel scroll indicator centred on grid columns 3-10 (2026-12-21). .carousel-ui is a 12-col grid; the arrows sit in cols 11-12, right-aligned.
- Unit card floor plan on dark (2026-12-21): panel rgba(255,255,255,.035) with a 1px edge; walls, furniture and labels in light ink at different opacities (CSS overrides the SVG attributes).
- About facts moved out of .txt into one full-width row of four calculator-style cards under the portrait (2026-12-21). Backup: source/index-v24-before-about-cards.html. Cards are frosted rgba(0,0,0,.2) with blur and the light edge ring, serif title on top, text at the bottom. Layout: 2 per row under 900px, 1 under 560px. Note: outlineLight prepends .bring, so card children are targeted with :first-of-type / :last-of-type.
- Contact cards (.contact-grid .gcard: Book a demo, Rather talk directly) now use the calculator card effect (2026-12-21): frosted rgba(0,0,0,.2), blur(28px), no border, light edge ring following the mouse. The brown corner gradient is removed. Computed styles verified equal to .calc .bcard.
- Contact cards padding raised to clamp(32px,3.6vw,60px) (~52px at 1440), gap 28px (2026-12-21). Contact grid widened to the centre 10 columns (cols 2-11) on desktop so the time slots stay on one line.
- About facts row is back between two dividers (2026-12-21): 1px var(--line) above and below, with 48px padding at 1440px. The four calculator-style cards stay.
- Meeting section is a centred composition again (meet-cols removed): heading and text centred (2026-12-21). Backup: source/index-v25-before-meet-device.html. The video/meeting UI now sits inside a laptop mockup (.meet-device > .screen + base via ::after), 10 columns wide and centred.
- #about and #selector top padding doubled to calc(var(--sec)*2): 240-400px, ~392px at 1784px wide (2026-12-21). Other sections keep var(--sec).
- Meeting laptop is now a Higgsfield-generated photo, assets/laptop-mockup.jpg (2026-12-21). Front-on, no logo, 2720x1530; the original had a green screen. Backup: source/index-v26-before-photo-laptop.html. .meet-device spans the full viewport width; its edges are masked so it fades into the page. .screen is placed over the measured screen area: left 21.471%, top 16.209%, 57.059% x 63.595% (16:10), with the meeting UI filling it.
- Carousel: every card image now has the same height (the tallest focus height, capped to the window); the focus is still 30% wider (2026-12-21). Backup: source/index-v27-before-equal-card-height.html.
- Main CTAs are calmer (2026-12-21): .pill and the menu a.cta use flat rgba(255,255,255,.06) glass with blur(14px) at rest. The warm gradient sits on ::before and fades in (.6s) only on hover/focus. The outline light ring and arrow animation are unchanged. Backup: source/index-v28-before-subtle-cta.html.
- Reverted the equal carousel card heights (2026-12-21): only the active card is full size again, the others are thumbnails at 1/1.3 in their own shapes.
- Laptop green fringe fixed (2026-12-21): the screen overlay now covers the green incl. its anti-aliased edge plus a 3px margin (21.324% / 15.882% / 57.353% x 64.183%). Verified 0 greenish pixels left outside it in laptop-mockup.jpg.
- Meeting laptop motion (2026-12-21). Rise-in: from 140px below at 96.5% scale, fading in over 1.6s, moving over 2.2s on cubic-bezier(.16,1,.3,1), via .ldv/.ldv-in. Scroll parallax: about ±80px via --py on the translate property, eased at 0.07 per frame, in its own IIFE. Skipped with prefers-reduced-motion. Backup: source/index-v29-before-laptop-motion.html.
- Testimonials (.quotes) top padding = its own clamp(140px,13vw,220px) + var(--sec) (2026-12-21). That is 416px at 1784px wide, matching the quotes bottom (220) + meeting heading top (196) below.
- Pair block (#manifest) updated (2026-12-21). Backup: source/index-v30-before-pair-quote.html. The rule under the small image is now 1px. A Belleza quote (.pair-quote) sits under it, reusing the founder line already on the page: "What people see decides what they feel, and what they pay.", cited Mattias Trotzig, Founder & CEO. aria-hidden moved from .pair to the decorative images so screen readers read the quote.
- Carousel: the active card always has the same height HA (average of the projects heights, ~483px at 1440); its width follows the project ratio (2026-12-21). Inactive thumbnails are unchanged (own shape at 1/1.3). Carousel height dropped from 832 to 742px. Backup: source/index-v31-before-fixed-active-height.html.
- Selector glass panels (.glass-l: project title, West/South/East, hover card, legend, filter chips): the 110deg gradient is replaced by a uniform rgba(46,36,28,.4) tint over the same blur(18px) (2026-12-21).
- Selector A-301 hover card is docked on desktop (>900px) to the right side of the building image (2026-12-21): 12px below the West/South/East tabs, right edge aligned to them. It no longer follows the hovered floor on desktop, and re-places on resize. Phones keep their own bottom-right placement.
- Carousel active card height raised 25% (2026-12-21): HA = min(1.25 x average height, innerHeight-280). That is 604px at 1440x900, up from 483. Captions fit (bottom 838 inside the 862px carousel).
- About section (2026-12-21): heading + intro paragraph moved into .about-head, centred above the portrait (intro max 720px); the portrait and founder quote sit side by side below, then the four cards. Backup: source/index-v32-before-about-centred.html.
- Uniform body text (2026-12-21), one rule block before </style>: section body copy 17px / 1.6 (hero, band, meeting, selector, about, contact intro); card descriptions 15px / 1.6 (price, what you get items, services, case captions, contact cards). Removed the stray 15.5px and 16px sizes and the 1.55 line-height.
- Body text now 16px / 1.6 everywhere (2026-12-21): hero, price, band, what you get, services, case intro, meeting, selector, about, contact intro + cards. This replaces the 17/15 split. Small captions/credits (testimonial credit, case meta, founder credit) keep their own smaller sizes.
- About facts (2026-12-21): card boxes removed (no background, blur, padding or hover ring; dropped from the outlineLight list). They are now plain text between the two 1px divider lines, still 4 columns. Backup: source/index-v33-before-facts-plain.html.
- About: gap between the centred intro and the portrait row set to var(--sec) (196px at 1784 wide, was 96px) (2026-12-21).
- About facts divider lines get the cursor light (2026-12-21): .about>.facts added to the outlineLight list; its .bring is a 1px top+bottom ring (no sides) with a 300px-wide glow that follows the cursor horizontally, fading in/out on enter/leave.
- Footer logotype (2026-12-21): .foot .mark anchored at bottom:0 with translateY(50%), and .foot has overflow:hidden, so only the top half of the big Co.Society mark shows (130 of 260px at 1440).
- First screen (2026-12-21): header (logo + menu) hidden (.nav.hid: opacity 0, -14px, no clicks) until the hero video reaches full size. It eases in with the hero text (heroIn) and hides again when scrolling back (heroOut). The preloader logo now fades out in flight instead of landing in the hidden header. Reduced motion: header always visible. Backup: source/index-v34-before-hidden-nav.html.
- Footer logotype nudged up: translateY(40%), so about 60% of it shows (2026-12-21).
- Launch cleanup (2026-12-21): Grid/Paddings buttons (#devBar), both overlays (#gridOv, #padOv), their CSS and script removed; ?grid and the G/P keys no longer do anything. Backup with the overlay: source/index-v35-before-launch-cleanup.html.
- Deploy attempt 2026-12-21: NOT deployed. The Vercel connector account is only in team akeo5 (no co-society project there); the project lives in team akeo-zan (team_UJEeUAJs5V7ytVkPOoA2p2Vh), which that account cannot reach ("Team not found"). The local Vercel CLI sign-in has expired and node/npx are not installed.
- DEPLOYED 2026-12-21 to a NEW project: Vercel team akeo (akeo5), project co-society, production https://co-society-orpin.vercel.app (the old co-society-chi.vercel.app in team akeo-zan is unchanged; that account is not connected). Deployed with the Vercel CLI 69.6.1 on a temporary Node 24.24.0 in the scratchpad (signed in by Tamara via device login). site/.vercel/ now links the folder to akeo5/co-society; the CLI also wrote site/.env.local (kept out of the deploy by .vercelignore, verified 404). Noindex header verified.
- Price calculator rebuilt after the v2 site (co-society-v2.vercel.app #cost), kept dark (2026-12-22). Backup: source/index-v36-before-slider-calc.html. One frosted card (.bcard.vc, same glass + light edge ring) split in two panes: .vin (heading "Your property, empty for one month.", two range sliders: area 100-20 000 m² step 100, rent €50-1 000 step 10, live values in Belleza) and .vout (monthly loss + "in lost rent", then per week / per day rounded to €10, and six months, then delivery line + the site's own .pill Book a demo). Card widened to the centre 10 of 12 columns on desktop; stacks under 900px. Number sizes shrink with digit count (--n, container units) so €1 666 667 / €10 000 000 still fit. Pane classes are .vin/.vout/.vfoot because the reveal script adds .in and the footer uses .foot.
- Grid overlay back (2026-12-22), grid only (no Paddings): a Grid / Hide grid button fixed at the bottom centre (#gridBtn), key G, or ?grid. Shows the page margins (blue) and the 12 columns with 24px gutters (red), with a label of the current margin. Remembered per browser (localStorage cs-grid). Backup: source/index-v37-before-grid-toggle.html. Remove #gridBtn/#gridOv, their CSS and the "Grid overlay toggle" script before a real launch.
- Price calculator card narrowed to grid columns 3-10 (8 of 12) on desktop (2026-12-22); verified its edges land exactly on column 3 left and column 10 right at 1440px.
- Floating-images band (#band) removed completely (2026-12-22): markup, CSS (.band*, .fl) and its script (picture rings, scroll/mouse loop). Backup: source/index-v38-before-band-removed.html. Its heading and paragraph now open #included as a centred .inc-head (.h2 + .lead, id inc-title kept), dark on the cream like the rest of the section. The cream background now starts fading in from the top of .inc-head instead of the .fa-track.
- "What you get" heading + paragraph moved inside the pinned stage (2026-12-22), so they show in the same screen as the list and picture. Desktop: .inc-head is grid row 1 across all 12 columns (h2 left, paragraph right ending on column 11); list (cols 1-4) and picture (cols 6-11) are row 2; picture max-height now calc(100vh - 300px). Verified everything fits at 1440x900 (list ends 883px) and 2000x977 (939px). Cream fade is driven by .fa-track again. Backup: source/index-v39-before-head-in-stage.html.
- "What you get" paragraph now sits under the heading, left-aligned, max 640px (2026-12-22); stage row gap reduced to clamp(20px,3.2vh,44px) so it still fits: at 1440x900 the list ends at 895px.
- Projects (#case) rebuilt as the v2 visionOS-style gallery (2026-12-22). Backup: source/index-v40-before-vision-gallery.html. .vg-zone (one full screen, 100svh) holds a blurred copy of the project in focus (.vg-bg), the unchanged heading + text (.case-head), and the gallery: 4 glass cards (cloned to 8 in JS) in a 3D arc, centre card 16:9 with name, type, short text, location/delivered and a glass "Step inside" pill linking to the real dashboard tour (new tab). Click a side card, swipe, dots or arrow keys to move. Card copy from v2. Old drag carousel, progress bar and arrow buttons (CSS + script) removed. Testimonials below unchanged. Grid button moved to the bottom-left so it does not cover the gallery dots.
- Projects gallery: the blurred, changing project picture behind it (.vg-bg) and its black top/bottom fades removed (2026-12-22); the section now sits on the same page background as the rest of the site.
- Projects gallery indicator now matches the testimonials (.qdots) (2026-12-22): one 1px line, 320px wide, split into four equal parts, the current one white.
- Contact: the two cards (Book a demo with fixed Dec slots, Rather talk directly) replaced by the v2 booking panel (2026-12-22). Backup: source/index-v41-before-booking-calendar.html. One frosted glass panel (.sched, centre 10 columns, warm tint, cursor light edge) in three parts: about the demo (4 facts + sales@ link), a month calendar (weekdays from tomorrow up to 6 weeks ahead, today dotted), and the times for the chosen day (one slot per day hidden as "busy", as on v2). Picking a time shows Confirm; Confirm opens an email to sales@cosociety.co with the date and time in the subject. Times are placeholders until the real booking system (Microsoft Bookings) is connected. Heading, intro and footer unchanged. Old .contact-grid/.gcard CSS is left in place, unused.
- Booking panel narrowed to grid columns 3-10 on desktop (2026-12-22); edges verified on column 3 left / column 10 right at 1440px. At 1440 the facts and the day title wrap to two lines.
- Footer logotype (.foot .mark) mask now uses the logo SVG embedded as a data URI instead of url(assets/logos/cosociety.svg) (2026-12-22). Opened straight from disk (file://) the browser blocked the external SVG as a mask (CORS), so the big logotype was invisible in local previews; the footer markup and CSS were otherwise unchanged. Backup: source/index-v42-before-inline-footer-mark.html.
- Grid overlay and its Grid button removed (2026-12-22). Backup: source/index-v43-before-grid-removed.html.
- Pastel round 1 (2026-12-22), canvas 37x9m1d4, 19 comments. Backup: source/index-v44-before-pastel-round1.html.
  Loader is a plain fade; menu, calculator, booking panel and gallery cards get a cursor-following fill light; statement larger;
  gallery moved up under the statement in place of the two pictures (testimonials stay in their own #quotes section);
  calculator one tone with gradient dividers and 13px subtext; What you get heading centred; services text over the picture with a blurred gradient, bigger titles;
  gallery cards 30% larger, 10px corners, outline light, arrow cursors on side cards, no type label, Location/Delivered on one row, site pill "Step inside" with an up-right arrow;
  light on every h2 letter (each letter paints its slice of one cursor light) and a stronger quote light; booking panel flat; calendar equal gaps; footer logotype light stronger.
- Gallery arrow cursor is now an animated element (#vgCur), not a CSS cursor: pops in with a slight overshoot, follows with a small lag, turns 180deg between left and right, shrinks on press, fades out over the centre card (2026-12-22). Mouse/trackpad only.
- Gallery arrow cursor: pop, spin and press shrink replaced by plain fades; side changes cross-fade the two arrows (2026-12-22).
- What you get heading could stay invisible on cream: the title light painted letters with a currentColor gradient that did not follow the light-to-dark colour fade. Titles in #included and #services (cream sections) now skip the title light (2026-12-22).
- Services cards: blur band reduced from 60% to 34% of the card and from 16px to 8px blur (2026-12-22).
- Footer wordmark rebuilt after stellarmanagement.com: links above, solid full-width cream wordmark below with its bottom cut off, letters rise in one by one when the footer comes into view; old cursor light removed (2026-12-22).
- Footer wordmark: faint dark fill and cursor-following light restored from the previous footer, on top of the new layout and rising letters (2026-12-22).
- Services card titles: one line at every width (size follows card width, max 46px, min 30px) and level across cards (descriptions reserve two lines) (2026-12-22).
- Step inside gallery entrance: cards rise in from the centre outwards, photos settle from a slight zoom, then card text, Step inside button and indicator fade in; delays only during the entrance (.ent) (2026-12-22).
- Headings font: Belleza replaced by Denton (Peregrin Studio, 'Denton Test' italic variable trial, assets/fonts/denton-italic-test.ttf); Belleza kept as fallback for & ' : ? which the trial file lacks; pushed live with the trial file at the user's request (2026-12-23).
- Hero pair: 'Step inside' in Google Sans Flex Medium (500), 'from anywhere' in Denton Thin italic (100) (2026-12-23).
- Hero title: 'Lease & Sell' in Google Sans Flex Medium, 'before it's ready.' in Denton Thin italic (span.dn); period moved inside the Denton part (2026-12-23).
- Hero title: Denton part at 1.14em (matches Google Sans Flex x-height), line-height .93, .14em extra gap after 'Sell' on screens wider than 600px (2026-12-23).
- 'Step inside & see for yourself.': h2.mix, first line Google Sans Flex Medium, second line Denton Thin italic at 1.14em; letter masks and title-light letters get .14-.16em side room so italic overhangs (Denton f) are no longer cut off on any h2 (2026-12-23).
- Calculator headings: 'What does a month of vacancy / cost you?' and 'Your property, / empty for one month.' use the .mix pair (Google Sans Flex Medium + Denton Thin italic 1.14em, .gap after the first half); the h3's grey .dim half now matches the first half's colour (2026-12-23).
- Calculator section heading split moved: 'What does a month' Google Sans Flex, 'of vacancy cost you?' Denton (2026-12-23).
- 'Everything to lease & sell.' Google Sans Flex Medium, 'In one package.' Denton Thin italic (.mix pair) (2026-12-23).
- 'Built for those who' Google Sans Flex Medium, 'lease & sell property.' Denton Thin italic (.mix pair) (2026-12-23).
- 'Meet your client' Google Sans Flex Medium, 'inside the property.' Denton Thin italic (.mix pair); aria-label added for the line break (2026-12-23).
- 'Pick a home or office.' Google Sans Flex Medium (kept on one line, .mix .nw), 'Step inside.' Denton Thin italic (2026-12-23).
- 'Built on 18 years' Google Sans Flex Medium, 'in the premium segment.' Denton Thin italic (.mix pair) (2026-12-23).
- Removed 'Example data and a fictional project.' note under the unit selector (2026-12-23).
- Footer wordmark: only the top 60% shows (bottom margin -7.76% of width) (2026-12-23).
- Footer wordmark: top 75% shows (bottom margin -4.85% of width) (2026-12-23).
- Footer wordmark: top 67% shows (bottom margin -6.4% of width) (2026-12-23).
- Founder photo + quote moved out of About into its own section #founder, between #services and #quotes (mid-page); About keeps heading, text and facts (2026-12-23).
- Letter clipping: animated word masks get .2em/.32em/.3em room (net zero) and title-light letters .2em/.3em/.3em; letters start 150% low. Audit of all 385 animated letters at 2000, 1440 and 375px: none cut, none peeking before reveal (2026-12-23).
- Denton trial gaps filled by Newsreader italic (Google Fonts, OFL): assets/fonts/newsreader-italic-subset.woff2 (25 KB, punctuation + euro sign only) as a second 'Denton' face with a unicode-range, so & ' ’ ? : ( ) quotes, dashes and € no longer fall back to upright Belleza (2026-12-23).
