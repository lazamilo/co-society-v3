# Co.Society website

A new marketing site for Co.Society, aimed at property owners, developers and agents who lease and sell premises before they are built.

- **Live preview:** https://co-society-orpin.vercel.app (Vercel team akeo, project co-society; hidden from search engines). The older https://co-society-chi.vercel.app is out of date.
- **Built as:** one static page, `site/index.html`, with all CSS and JavaScript inline. No build step, no frameworks, no npm packages.
- **Status:** design round 3 done, plus the later rounds logged in `project-notes.md` (last change 21 Dec 2026). Read the end of that file first: it lists the most recent decisions.

## What is in this folder

```
co-society-website/
  README.md               this file
  project-notes.md        the full decision log, round by round, with every measured value
  site/                   the website, ready to serve or deploy
    index.html            the whole page (markup, CSS, JS)
    vercel.json           Vercel settings: static, plus the noindex header
    .vercelignore         keeps notes out of a deploy
    assets/               every image, video, logo and font the page loads, nothing else
      fonts/              Belleza and Google Sans Flex (woff2) with their OFL licences
      logos/              client logos for the logo strip
  source/                 material the site was built from
    content-english.html  the approved copy (from the Claude artifact "Co. Society, ny hemsida: skiss")
    brand-guide.pdf       Tamara's brand guide: colours, type, glass, gradient
    art-direction.pdf     Tamara's art direction: layout, section order, imagery
    Belleza/              original font files (TTF) and licence
    Google_Sans_Flex/     original variable font files (TTF) and licence
    artifact-media/       originals from the artifact: the 1080p hero video (26 MB),
                          its poster, the meeting room render and the four webcam strips
    index-vNN-*.html      earlier versions of the page, one per larger change, named after
                          what changed next. Open one next to the current page to compare or roll back.
```

## Run it locally

Any static server works. From the `site` folder:

```bash
npx serve -l 4211
```

Then open http://localhost:4211. Opening `index.html` straight from disk also mostly works, but videos and fonts behave better over a server.

## Deploy

The site is a plain static folder. The zip leaves out the `.vercel` link and the `.env.local` sign-in file, so link it to your own account the first time. To deploy to the existing project you need access to the Vercel team akeo; otherwise deploy to your own account:

```bash
cd site
vercel deploy --prod
```

`vercel.json` already sets `framework: null`, serves the folder as is, and adds `X-Robots-Tag: noindex, nofollow`. The page also carries `noindex, nofollow` robots meta tags. Remove both when the site goes live for real.

## How the page is built

Everything is in `site/index.html`, in this order: CSS in `<head>`, then the sections, then one script at the end.

**Design tokens** (top of the CSS, `:root`):

| Token | Value | Use |
|---|---|---|
| `--serif` | Belleza | all headings |
| `--sans` | Google Sans Flex | body, buttons, navigation |
| `--espresso` | #4d3f31 | brand brown |
| `--warm-grey` | #dedad6 | brand warm grey |
| `--text` | #2b2824 | body text |
| `--r-img` / `--r-card` | 8px / 10px | corner radii, measured from the art direction |
| `--pad` | clamp(20px, 3.4vw, 64px) | page side margin |
| `--sec` | clamp(120px, 11vw, 200px) | space between sections |

**Sections, top to bottom**, with the effect each one uses and where it came from:

1. **Hero:** dark warm gradient with a light that follows the cursor (Pastel #3), headline, two buttons.
2. **Hero video:** "Step inside / from anywhere". The video sits in a small 3:4 frame that grows to full screen while the two words part and fade. The values come from the GSAP code of the reference at https://cosociety-redesign.vercel.app: a 260vh track, frame `clamp(180px,22vw,420px)`, power2.inOut growth, video zoom 1.25 to 1, words ±60% with power2.in. On phones the words sit above and below the frame.
3. **Logo strip:** client logos in one row on an endless loop, which speeds up while you scroll (#8).
4. **Manifest / statement:** the text fills from grey to dark as it is read.
5. **Band:** a full-screen dark section with drifting interior images (#11). It shrinks as it leaves the screen, a Spyker-style move (#12).
6. **What you get:** six features. The active one shows its bullets, and the photo changes with it.
7. **Projects carousel:** four projects. The arrows sit level with the bottom of the first photo, and the progress bar is centred below (#14).
8. **Quote slider:** testimonials centred on the page (#16).
9. **Meeting:** "Meet your client inside the property". It scrolls into a zoom that opens to full screen, measured on flatlineagency.com (#18). Inside it are the meeting room render and a live-looking webcam panel. Each of the four tiles is a strip of 50 frames that CSS plays back.
10. **Unit selector:** the building with white floor outlines and a glass info card (#21, #23). The data is example data.
11. **About, contact, footer:** a giant wordmark that lights up under the cursor (#27).

**Interaction details:**
- **Buttons:** on hover, the arrow slides out and a twin slides in, matched to flatlineagency.com (#28).
- **Pill buttons:** they also get a soft light that follows the cursor, measured on erco.com. Its strength is set lower than ERCO's (variable `--sp`, 0.2) so the label stays readable on the dark pills.
- **Logo:** it turns white exactly where it sits over a dark area and stays dark elsewhere, so it can split along a picture edge (#6).

**Motion and accessibility:** every scroll effect is set from JavaScript, so nothing stays hidden if the script fails. With "reduce motion" switched on, the videos pause on their poster, the webcam strips stop, and the scroll effects jump to their end state.

## House rules followed throughout

- No italics.
- No small labels or numbers above headings.
- No all caps.
- No dashes as separators in the copy.

All headings use one tone. Copy comes only from the approved artifact text (`source/content-english.html`).

## Videos

- `hero-walk.mp4`: 1600 wide, about 1.1 Mbit/s, 11 MB.
- `hero-walk-m.mp4`: 960 wide, 5.3 MB. Phones load this one automatically.

Both are cut from `source/artifact-media/hero-original.mp4` (1920×1080, 80 s, no sound). To re-encode, for example after swapping the video:

```bash
ffmpeg -i hero-original.mp4 -an -vf scale=1600:-2 -c:v libx264 -preset slow -b:v 1100k -maxrate 1600k -bufsize 3200k -pix_fmt yuv420p -movflags +faststart hero-walk.mp4
ffmpeg -i hero-original.mp4 -an -vf scale=960:-2 -c:v libx264 -preset slow -b:v 550k -maxrate 800k -bufsize 1600k -pix_fmt yuv420p -movflags +faststart hero-walk-m.mp4
```

## Still open

- **"Book a demo":** it opens an email to sales@cosociety.co. The contact section also lists example demo times (Mon 14 to Wed 16 Dec) as email links, and those dates have passed. Replace both with the Microsoft Bookings link once there is one.
- **The projects' "Step inside" links:** they point to the dashboard tour URLs from the artifact. Check them before launch.
- **The second testimonial:** it is a draft with a placeholder name ("[Name, title, company]") and must be approved or replaced by the client.
- **The Lewa Bostad quote:** it says "With Volten". That is kept word for word on purpose.
- **Unit selector:** the content is example data ("Kvarteret Linden").
- **Robots:** remove the noindex header and tags at launch.

## Not included

To keep the zip small, these were left out:
- The full-resolution images extracted from Tamara's PDF. Everything used is in `site/assets`, and the PDF itself is in `source/`.
- The artifact's other image originals.

Ask Zan if you need any of them.

## Credits

- Design direction: Tamara (brand guide and art direction PDFs), with comments on the Pastel canvas https://usepastel.com/link/4lyjl7n3/.
- Fonts: Belleza and Google Sans Flex, both under the SIL Open Font License (licences included).
