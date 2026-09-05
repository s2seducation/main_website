# S2S site build guide (for page builders)

The site lives in `c:\Users\wetel\Documents\S2S\Marketing\website\site\`. Hand-coded static
HTML + one shared stylesheet, `css/s2s.css`. No framework, no npm, no build step, no external
resources except ONE Google Fonts link per page (already in the exemplars) plus YouTube iframes
and, on watch shelves only, YouTube thumbnail images from `https://i.ytimg.com/vi/<id>/hqdefault.jpg`.

## Exemplar pages - copy these, do not design from scratch

- `offerings/anubhooti-textbooks.html` - the offering page with a PHOTO hero and part 6 present.
- `offerings/teachers-mentoring.html` - the TYPE hero (tinted band, no photo) and the stacked
  cumulative tier pattern (in the Learn2Learn section). Also the merged-group page pattern:
  one h1, anchored component sections with h3 sub-structure. `offerings/learn2learn.html` is
  now a redirect stub, as are the other six retired slugs (cpd-workshops, classroom-partnership,
  teacher-competency-assessment, leadership-visioning, school-culture, impact-tracking).
- `offerings/math-lab.html` - photo hero, the "we do / the school does" split.
- `index.html` - root-level header/footer paths, the shared form markup, homepage patterns.
- `school-partnerships.html` - quote + video band patterns.

For a new offering page: copy the closest exemplar, replace `<title>`, meta description,
canonical, and everything inside `<main>...</main>`. Keep header, footer and the trailing
script identical (they are the shared shell). Offering pages live in `offerings/` and use
`../` paths; root pages use same-directory paths - copy the right exemplar.

## The copy is final

Page copy comes from `c:\Users\wetel\Documents\S2S\Marketing\website\content-pack\S2S_Website_Content_Pack.md`
(your task names the line range). Reproduce it character for character. Do not reword, shorten,
retitle, or title-case a heading.

- Markers like `[added]`, `[new copy]`, `[TO CONFIRM]`, `[PLACEHOLDER]`, "Build note", "Settled",
  and the quote-status notes are EDITORIAL, not site copy. `[TO CONFIRM]` blocks become HTML
  comments near the relevant section; build notes are instructions to you; none of them render.
- Where part 6 (From the classroom) is marked **gap**, leave part 6 out entirely. Do not borrow
  a quote and do not use stock imagery.
- No prices anywhere. No "30+ schools". No em dashes anywhere (copy or comments). No exclamation
  marks except inside a direct quote.
- Cleared proof numbers only: 50+ schools, 95%+ renew, 1000+ teachers, 25000+ students,
  10+ researchers, 40+ educators, 2.5 lakh Madlabs visitors.
- Where a video has no id yet, use the literal `YOUTUBE_ID_PENDING` in the embed src.

## Design rules (already enforced by s2s.css - do not fight it)

- Every colour comes from the `:root` tokens in s2s.css. Never write a new hex.
- Headings are Marcellus 400 only - never bold a heading, never `<strong>` inside one.
- Two dark bands per page maximum; offering pages have exactly one (the closing action band).
- The group tint appears on an offering page's breadcrumb (photo-hero pages) or the type-hero
  band, and nowhere else on that page.
- Every `<img>` uses a file that exists in `images/`, with correct `width`/`height` (look them
  up in `images/_dims.json`) and a real `alt`. Never invent a filename, never use a placeholder
  service, never inline base64. If a slot has no file, output
  `<!-- IMAGE SLOT: <description> - awaiting file -->` and lay out without it.
- Tiered offerings are stacked and cumulative (`.tier` blocks), never columns with tick marks.
- Exactly one `<h1>` per page. Source order equals visual order.

## Component classes available (from s2s.css)

`.band .band-cream/.band-cream-alt/.band-white/.band-proof/.band-action/.band-editorial`,
`.container`, `.offer-body`, `.grid-2/.grid-3`, `.btn .btn-primary/.btn-secondary/.btn-on-dark`,
`.card .card-pink/.card-green/.card-blue/.card-lilac` (hand-drawn boxes),
`.tint-card .tint-<group>-bg`, `.quote` (quiet quote), `.pullquote`, `.brush-h` (brush underline),
`.crumbs`, `.offer-hero`, `.type-hero`, `.receives`, `.tier`, `.from-classroom`,
`.video-frame` (16:9 iframe), `.watch-shelf` (thumbnail links), `.post-card`, `.eyebrow`,
`.lead`, `.measure`, `.caption`, `.arrow-link`, `.anchor-rule` (deep-link targets).

Group tint classes: `tint-teachers-bg` (1), `tint-curriculum-bg` (2), `tint-student-bg` (3),
`tint-assessment-bg` (4), `tint-spaces-bg` (5), `tint-leadership-bg` (6).

Contact CTA interest params: `contact.html?interest=teachers-mentoring | curriculum-resources |
student-experience | assessment-strategies | learning-spaces | leadership`.

## Verify by rendering (mandatory, both widths)

Render and LOOK at every page you build, desktop and 390px, and fix what is wrong before
finishing:

    python "C:/Users/wetel/AppData/Local/Temp/claude/c--Users-wetel-Documents-S2S-Marketing/5bb246e4-8268-44c5-9307-f338ae784361/scratchpad/mrender.py" <page.html> <out.png> 1440 6000
    python "C:/Users/wetel/AppData/Local/Temp/claude/c--Users-wetel-Documents-S2S-Marketing/5bb246e4-8268-44c5-9307-f338ae784361/scratchpad/mrender.py" <page.html> <out.png> 390 7000

Write the PNGs to your own temp names under `C:/Users/wetel/AppData/Local/Temp/claude/` and
read them back. Check: nothing overflows at 390px, images are not distorted, headings are not
bold, the page ends with the action band above the footer.

## Self-check before you finish (report the result)

1. No em dashes anywhere. 2. No hex outside the tokens. 3. Marcellus + Alegreya Sans only.
4. One Google Fonts link, no other external CSS/JS. 5. Copy matches the pack word for word.
6. Every img exists in images/ with width/height/alt. 7. Rendered and checked 1440 and 390.
8. One h1. 9. Nothing invented. 10. File complete, no TODOs left unmarked.

## Publishing changes to the preview site

The team-feedback preview lives at https://s2s-site-preview.netlify.app
(Netlify project `s2s-site-preview`, team account janani@s2seducation.com, CLI already
logged in on this machine). It is deliberately non-indexable: the deploy script swaps in a
disallow-all robots.txt, adds an X-Robots-Tag noindex header and drops sitemap.xml, so
Google never sees the duplicate. The real robots.txt and sitemap.xml in this folder are for
the AWS launch and must not be edited for the preview's sake.

After editing any file here:

    cd c:\Users\wetel\Documents\S2S\Marketing\website\site
    git add -A && git commit -m "<what changed>"
    python ..\deploy-preview.py "<what changed>"

This folder is a git repo; every deployed version should be a commit so it can be rolled
back. `_BUILD_GUIDE.md` and `_components.html` are excluded from deploys automatically.
The AWS launch, when it happens, uploads this folder as-is (minus the two underscore files
and .git), NOT the _netlify-staging copy.
