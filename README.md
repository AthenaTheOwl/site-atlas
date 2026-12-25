# site-atlas

Microsoft accepted a 50 MW IT hall at Childress in August. IREN still described the other three phases as under construction on November 5. On December 18 it said 600 MW of the campus's 750 MW grid agreement had been classed as base load in ERCOT's Batch Zero study. ERCOT’s final survey counted 429 facilities seeking 177.4 GW. The atlas lets you compare how many had customers for all their computing capacity by load size and by requested service date. Among facilities seeking service before 2028, 55 of 169 had customers for all capacity, compared with 49 of 260 seeking service later. [IREN handover](https://www.sec.gov/Archives/edgar/data/1878848/000114036126032638/ef20080141_ex99-1.htm) · [IREN November update](https://www.sec.gov/Archives/edgar/data/1878848/000187884826000065/irenreportsq1-fy27result.htm) · [IREN December release](https://iren.gcs-web.com/news-releases/news-release-details/iren-confirms-32gw-texas-projects-included-ercot-batch-zero-base) · [ERCOT customer-status survey, figure F.1.1](https://www.ercot.com/files/docs/2026/12/10/ERCOT-Data-Center-State-and-Community-Impact-Report-2026-.pdf#page=122)

Five synthetic ERCOT projects below the public records total 2,610 MW of nameplate capacity. Weighting
each project's MW by its evidence score gives 1,645 MW. Open a project to see
how an example permit, order or queue record contributes to the case.

## What it does

[grid-silicon](https://github.com/AthenaTheOwl/grid-silicon) scores how real an
announced data center is and stops there, in a terminal. site-atlas is the front
door over the same dataset: a static Astro site that gives every announced project
its own page: the nameplate, the 0-to-100 confidence score, the five sourced
pieces of evidence behind it, the projected energization year, the citations. The
first slice is the ERCOT large-load queue.

It is built for the people who get the bill and the buildout: local journalists,
county supervisors, PUC commissioners, ratepayer advocates, organizers. So the
register is pinned. The DEC-001 voice charter holds three rules: every confidence
score carries a method link, no utility name appears without an action verb attached
(not "Dominion-owned" but "Dominion filed the interconnection request on
YYYY-MM-DD"), and no emotional intensifiers — "alarming," "staggering," "shocking"
all fail the gate. The site is allowed to be exact and not allowed to editorialize.

## try it

No-arg, read-only, offline. `npm run build` produces the visual atlas under
`dist/` (open `dist/index.html`): the project list, per-project evidence pages,
and the methodology page. `npm run report` opens with the dated public records,
then ranks the synthetic projects by the gap between announced and score-weighted MW.
Excerpt from the example section:

```
$ npm run report

site-atlas — ercot large-load queue, synthetic project examples
5 project(s), ranked by the gap between announced and score-weighted MW

project                     county       announced weighted        gap   conf  band
Caddo Fork Energy Park      Bowie            720MW    317MW      403MW     44  amber
Bluestem Bend Hyperscale    Hood             350MW     77MW      273MW     22  red
...
biggest gap: Caddo Fork Energy Park in Bowie county, TX — 720MW announced,
317MW score-weighted at 44/100 (2 evidence row(s), amber band).
across the fixture, 965MW of 2610MW announced (37%) is the gap left by score weighting.
```

A score of 44 on Caddo Fork’s 720 MW gives 317 score-weighted MW. This
arithmetic indexes the strength of the fixture evidence. A probability of
energization would need calibration against completed and withdrawn projects.
The placeholder citations are labeled on each project page.

## live demo

`npm run build` emits the static site to `dist/`. Vercel auto-detects Astro
and serves that output directory, so deploy needs no extra config.

1. push this repo to GitHub (already at `AthenaTheOwl/site-atlas`).
2. go to vercel.com, sign in, click Add New -> Project.
3. import the `AthenaTheOwl/site-atlas` repo.
4. leave the framework preset on Astro and the output directory on `dist`.
5. click Deploy.

<!-- live-url: TODO replace after first deploy, e.g. https://site-atlas.vercel.app -->

## How it connects

site-atlas is the civic-data face of the energy line. Upstream and across:

- [grid-silicon](https://github.com/AthenaTheOwl/grid-silicon): the scorer that
  decides how real a project is. This site renders its output.
- [interconnect-alpha](https://github.com/AthenaTheOwl/interconnect-alpha): the
  survival model: probability a queued project ever reaches commercial operation.
- [ratepayer-exposure](https://github.com/AthenaTheOwl/ratepayer-exposure): what
  the same buildout does to one household's power bill.

## How to run

Requires Node 20 or newer (pinned in `package.json` `engines`).

```bash
npm install
npm run dev
npm run build
npm run check:voice
```

`check:a11y` and `check:links` are deferred to spec 0003.

## Status

v0.1 ships: the index page, per-project page template, methodology page, voice gate,
and a synthetic ERCOT fixture at `src/data/ercot.fixture.json`. The real grid-silicon
symlink is deferred to v0.2 (the fixture file at the same path is replaced or
symlinked; the loader import path stays put). Spec 0003 lands the RSS generator,
broken-link gate, and accessibility audit.

## Layout

```
site-atlas/
  src/
    pages/
      index.astro                  # ERCOT project list
      projects/[slug].astro        # per-project page
      methodology.astro            # how the confidence score works
    components/
      EvidenceCard.astro
      ConfidenceBadge.astro
    data/
      ercot.fixture.json           # v0.1 synthetic fixture; v0.2 will symlink to the grid-silicon export
  public/
    rss.xml                        # generated, gitignored
  decisions/
    DEC-001-civic-voice-charter.md
  specs/0001-foundation/
  docs/first-pr.md
  AGENTS.md
  LICENSE
  README.md
```

## License

MIT for the site code. Data layer follows grid-silicon's data license (documented
when the symlink lands in spec 0002).
