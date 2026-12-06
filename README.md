# Hein Sitt Tun · DevOps Engineer Portfolio

A single-file personal site for a DevOps engineer: dark editorial layout, live motion,
and no build step. One `index.html` holds the markup, styles and behaviour, with images,
icons and one background video alongside it.

**[Live site](https://heinsitt.github.io/claudeXmotionsites/)**

![The site as it loads: hero statement, marquee and section index](assets/images/og-image.png)

## What this is

A portfolio that has to do one job: let a hiring manager understand the work in under a
minute, then go and verify it. The structure is deliberately plain, six numbered sections
with real links, and the visual language is editorial rather than dashboard: one accent
colour, one serif for emphasis, and motion that supports the reading order instead of
competing with it.

The initial design and markup were generated with Claude and MotionSites AI on their free
tier, then edited by hand for content, accessibility and performance.

## Highlights

| | |
| :-- | :-- |
| **One file, no build** | All CSS and JavaScript inline in `index.html`, about 81 KB, 1,188 lines. No framework, no bundler, no `package.json`. |
| **Live motion** | Preloader that resolves "Dev.HST" letter by letter, an oversized marquee, scroll reveals, count-up statistics and a scroll progress bar. |
| **Custom cursor** | A small ring that follows the pointer with easing and grows on interactive elements. Disabled on touch. |
| **Certificate lightbox** | Badges open in a modal dialog with `aria-modal`, a close control and Escape to dismiss. |
| **Responsive** | Four breakpoints (1100, 1000, 900, 640 px) and a full-screen mobile menu using `100dvh`. |
| **Accessible by default** | Seven `prefers-reduced-motion` rules, visible focus rings, `hover: none` handling, alt text on every image. |
| **Social ready** | 1200 x 630 `og:image`, Twitter card, canonical URL, theme colour and a full favicon set. |
| **Content that verifies** | 27 tech icons, 9 certificate cards with 7 external verification links, 3 projects, 2 roles. |

## The page, section by section

| Section | What it holds |
| :-- | :-- |
| **Hero** | A one-line statement, name and role, two calls to action, and three counters: 3 projects, 9 certifications, 2 roles. |
| **01 About** | The short version: current role at CB Bank, the path through NOC work at BIM Group on site at WaveMoney, and what that taught about reliability. |
| **02 Stack** | 27 icons in three groups: Cloud & DevOps, OS & Databases, Observability & Web. |
| **03 Experience** | Two roles, each with a one-paragraph description and the tools used. |
| **04 Projects** | Three selected builds with a description and stack tags: the GitOps delivery lab, the containerised WordPress and observability stack, and one more. |
| **05 Education & Certifications** | Diploma, B.Sc (Maths), and nine certificate cards that open a lightbox and link to the issuer for verification. |
| **06 Contact** | Email, GitHub and LinkedIn, then a marquee that repeats the practice areas. |

## Design system

Everything lives in the `:root` block at the top of the `<style>` element, so a full
restyle is a few variable changes.

| Token | Value | Used for |
| :-- | :-- | :-- |
| `--bg` | `#0b0b14` | Page background |
| `--fg` | `#ffffff` | Primary text |
| `--muted` | `#c2bfd6` | Body copy |
| `--dim` | `#8985a3` | Labels and captions |
| `--accent` | `#bcaaff` | Emphasis, rules, the serif accent |
| `--blue` / `--amber` | `#4a5bd8` / `#e6a06a` | Marquee dots and small accents |

Contrast against `--bg` measures 19.6:1 for primary text, 10.9:1 for body copy, 5.6:1 for
captions and 9.6:1 for the accent, so every pairing clears WCAG AA.

Type is **Inter** (300 to 600) for the interface and **Instrument Serif** italic for
emphasis words, both loaded from Google Fonts. Display sizes use `clamp()` so the headline
scales from 42 px to 124 px without a single media query. Motion uses one easing curve,
`cubic-bezier(.22, 1, .36, 1)`, with durations between 0.25 s and 1.1 s, and one 46 s
marquee that pauses on hover.

## Repository structure

```text
claudeXmotionsites/
├── index.html                  the entire site: markup, styles, behaviour
├── README.md
└── assets/
    ├── certs/                  nine certificate and badge images (PNG)
    ├── icons/                  27 tech SVGs plus brand-mark, favicon, apple-touch-icon
    ├── images/
    │   ├── hero-poster.jpg     first frame shown until the video plays
    │   ├── og-image.png        1200 x 630 social preview
    │   ├── og-image.svg        source for the preview
    │   ├── profile.jpg         About portrait
    │   └── logos/              cb-bank.png, bim-group.png
    └── video/
        └── hero.mp4            3.5 MB background loop
```

## Run it locally

```bash
git clone https://github.com/heinsitt/claudeXmotionsites.git
cd claudeXmotionsites
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` straight from disk also works, but a
local server handles the video's byte-range requests properly, so the poster and the loop
behave the way they do in production.

## Deploy

The site is a static folder, so GitHub Pages serves it as-is:

1. Push to the `main` branch.
2. Go to **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. The site appears at `https://<your-user>.github.io/claudeXmotionsites/` after the build.

Any static host works the same way: Netlify, Vercel, Cloudflare Pages, or an S3 bucket.

## Editing guide

| To change | Edit |
| :-- | :-- |
| Name, headline, hero copy | The hero block inside `<main>`, plus `<title>` and the meta description |
| Colours, spacing, type scale | The `:root` custom properties at the top of the `<style>` element |
| Stack icons | Add an SVG to `assets/icons/`, then add an entry to the matching stack group |
| Certificates | Put the image in `assets/certs/`, then copy an existing certificate card and update the title, issuer and verification link |
| Projects | The three `<article class="project">` blocks: title, description, tags, links |
| Counters (3 / 9 / 2) | The `.stats` block: the visible number and its `data-count` attribute |
| Background video | Replace `assets/video/hero.mp4` and `assets/images/hero-poster.jpg` |
| Social preview | Replace `assets/images/og-image.png`, keep it 1200 x 630, and update `og:image` if the path changes |
| Contact links | The contact section and the footer |

## Performance notes

Measured on the current build, so the numbers are honest rather than aspirational:

- **Hero video, 3.5 MB.** The single biggest cost. It is `preload="auto"`, so it starts
  downloading immediately. Re-encoding at 720p, 8 seconds, CRF 30 with no audio track lands
  around 600 to 900 KB with no visible loss at this size.
- **A second `<source>` points at a CloudFront URL.** The local file plays first, so the
  hosted copy is only a fallback, but it is a dependency on someone else's bucket. Worth
  removing once the local video is compressed.
- **Certificate images, 2.7 MB total.** They are screenshots, so converting to WebP is the
  cheapest large win on the page.
- **Everything else is small.** Icons total 67 KB and other images 313 KB. Thirty-five of
  the forty images are lazy-loaded, including every certificate card.

## Accessibility

Covered: a single `h1`, labelled sections, alt text on all images, `focus-visible` rings,
a modal certificate viewer with `aria-modal` and Escape handling, a full `prefers-reduced-motion`
block that stops the marquee, parallax and reveals, and `hover: none` rules so touch devices
do not get stuck hover states.

Not yet covered: a skip link to the main content, and `aria-current` on the navigation so the
active section is announced while scrolling. Both are small additions worth making.

## SEO and sharing

Present: `<title>`, meta description, Open Graph title, description, URL and image with
dimensions and alt text, Twitter `summary_large_image`, canonical link, `theme-color`, and a
PNG favicon with a matching apple-touch-icon.

Not yet present: `Person` structured data (JSON-LD), which is what lets a search engine show
the role and employer as a knowledge panel rather than a blue link.

## Built with

- **Claude and MotionSites AI**, free tier, for the initial design and markup. Every line has
  since been reviewed and edited by hand.
- **Inter** and **Instrument Serif** from Google Fonts, both under the SIL Open Font License.
- **Simple Icons** (CC0) for the technology marks, with the Zabbix mark from the selfh.st
  icon set.
- Plain HTML, CSS and JavaScript. No framework, no build step, no analytics.

## Known limitations

- The three project cards currently point at the GitHub profile; the individual repositories
  and live case studies are still being finished.
- The hero video has not been compressed yet, and the CloudFront fallback is still referenced.
- No skip link and no active-section state in the navigation.
- No structured data yet.

## Licence

This is a personal site. The copy, the photographs, the certificate images and the project
descriptions are mine and are not for reuse. The code is here to read and learn from; if you
borrow the structure, write your own content.