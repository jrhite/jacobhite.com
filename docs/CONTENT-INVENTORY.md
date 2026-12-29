# Content inventory — migration from Google Sites

**Source:** `https://sites.google.com/moreland.edu/jacobhite/`
**Site title:** "E-Portfolio" · **Header:** "Jacob Hite"
**Access:** Google Workspace, restricted to `moreland.edu`
**Crawled:** 2026-08-21 — 17 pages, 3 unique images, 2 linked Google Docs, 2 embedded Drive files

This file is the parity contract. Every row below has a home on the new site.

---

## Pages

| # | Original page | Original URL | Content | New location |
| --- | --- | --- | --- | --- |
| 1 | Home | `/home` | H1 + 5 bio paragraphs + 2 photos | `/` and `/about` |
| 2 | Literacy | `/literacy` | H1 "Literacy Guide" + link to cohort Doc | `/portfolio/literacy` |
| 3 | Module 1 (ED 501) | `/module/module-1-ed-501` | H1 + orientation write-up (7 points + InTASC para) | `/portfolio/module-1` |
| 4 | Module 2 (ED 502) | `/module/module-2-ed-502` | H1 + link to "IDEA Categories" Doc. Since extended here with a recording and the digital citizenship activity | `/portfolio/module-2` |
| 5 | Module 3 (ED 503) | `/module/module-3-ed-503` | **Placeholder** — H1 only. Since written up here, with three recordings, an infographic, the ISTE self-assessment (carried over from the U3A2 submission Doc, which was linked on the Moreland platform rather than the Google Site), and Unit 4's UDL lesson plan and case study questionnaire (likewise carried over from their submission Docs) | `/portfolio/module-3` |
| 6 | Module 4 (ED 504) | `/module/module-4-ed-504` | **Placeholder** — H1 only. Since written up here: the whole Learning Environment Plan, carried over from its submission Doc and kept in `src/components/lep/` and `src/data/lep.ts`, so each step shows both in its Module 4 activity and at `/portfolio/clinical-practice/learning-environment-plan`; plus the Unit 2 reflection and the Unit 3 seating post | `/portfolio/module-4` |
| 7 | Module 5 (ED 505) | `/module/module-5-ed-505` | **Placeholder** — H1 only. Since written up here, carried over from the activity submission Docs | `/portfolio/module-5` |
| 8 | Module 6 (ED 506) | `/module/module-6-ed-506` | **Placeholder** — H1 only. Since started here, in progress, carried over from the activity submission Docs | `/portfolio/module-6` |
| 9 | Clincal Practice | `/clincal-practice` | H1 "Clinical Practice" + Merrill framework + 2 refs | `/portfolio/clinical-practice` |
| 10 | InTASC Standards | `/intasc-standards` | H1 + **broken** Drive embed. Since written up here | `/portfolio/intasc-standards` |

"Module" itself is a nav folder on the original, not a page. On the new site it gets a real index at `/portfolio`.

## Pages native to this site

Not part of the parity contract above — these have no counterpart on the original,
and the counter on `/portfolio` excludes them so it keeps reporting the migration
rather than the site.

| New page | Why it exists |
| --- | --- |
| `/portfolio/references` | Every source cited anywhere in the portfolio, in one APA list, each entry linked back to the pages citing it. The per-page lists are still the citation of record — APA puts a reference list with the document, and that is what prints — but the entries are stored once in `src/data/references.ts` and rendered from there, so a correction lands on every page at once. |

---

## Defects found in the original (carried over as *fixed*, listed here so nothing is lost silently)

| Where | Problem | What the new site does |
| --- | --- | --- |
| Nav | "Clincal Practice" — misspelled | Spelled "Clinical Practice" |
| Literacy | Link text "Cohort Literaracy Guide" — misspelled | Spelled "Literacy" |
| Home | "have been working as a software ever since" — word missing | "as a software engineer ever since" |
| InTASC Standards | Embedded Drive file 404s: *"Sorry, the file you have requested does not exist."* | Page kept, embed removed, replaced with the ten standards written out from the CCSSO source |

---

## Assets

Recordings now play from YouTube (unlisted, channel `Jacob Hite Teacher`, `@jacobhiteteacher`) through `VideoEmbed`, using the posters below. A `.mp4` listed here remains the fallback until its recording has a `youtubeId`.

| File | Original size | Where it appeared | Notes |
| --- | --- | --- | --- |
| `src/assets/original/office-selfie.png` | 1280×1280 PNG | Home | Group selfie, office/coworking space |
| `src/assets/original/teaching-se-asia.jpg` | 900×432 JPEG | Home | Volunteer teaching, wooden classroom in Om Goi, Thailand, 2017 |
| `src/assets/office-alchemy-2022.jpg` | 1800×864 JPEG | Home — **new here**, not on the original | Jacob on the engineering floor at Alchemy, 15 Aug 2022 (Pixel 5, per the file's EXIF). Cropped from the 3264×2448 original to 900:432, matching `teaching-se-asia.jpg` so the two sit as a pair in the hero. |
| `src/assets/original/moreland-logo.png` | 195×235 PNG | Every page | **Moreland University logo** — their mark, not ours. Not reused as site branding. |
| `public/media/supporting-ell-mll-students.mp4` | 4:19, 1792×992 H.264 | Module 3 — **new here**, not on the original | Recorded slide presentation. Transcoded from a 1920×996 HEVC `.mov`; HEVC only plays in Safari. |
| `public/media/supporting-ell-mll-students-poster.jpg` | 1280×709 JPEG | Module 3 | First frame of the recording, used as the video poster. |
| `public/media/licensed-to-teach-thailand.mp4` | 4:56, 1920×1080 H.264 | Module 2 — **new here**, not on the original | Narrated research presentation on Thai teacher licensing law. Transcoded from a 3024×1964 60fps `.mov` screen recording; the letterbox was cropped off, leaving a true 16:9. |
| `public/media/licensed-to-teach-thailand-poster.jpg` | 1280×720 JPEG | Module 2 | Title slide of the recording, used as the video poster. |
| `public/media/evidence-based-instruction.mp4` | 5:40, 1920×1080 H.264 | Module 3 — **new here**, not on the original | Narrated deck on evidence-based instructional practices. Transcoded from a 3024×1898 60fps `.mov`; letterbox cropped off, leaving a true 16:9. |
| `public/media/evidence-based-instruction-poster.jpg` | 1280×720 JPEG | Module 3 | Opening slide, used as the video poster. |
| `public/media/cs-literacy-tools.mp4` | 4:34, 1920×1080 H.264 | Module 3 — **new here**, not on the original | Screen tutorial on the CS toolchain as literacy tooling. Shipped as delivered — already H.264/AAC with the moov atom up front, so no re-encode. |
| `public/media/cs-literacy-tools-poster.jpg` | 1280×720 JPEG | Module 3 | Title slide, used as the video poster. |
| `public/media/modifying-classroom-management.mp4` | 3:06, 960×540 H.264 | Module 4 — **new here**, not on the original | Video reflection, Unit 2 Activity 2. Replaces the former YouTube link. Transcoded from a 1280×720 `.mov`; two-pass to stay under Cloudflare Pages' 25 MiB per-file limit. |
| `public/media/modifying-classroom-management-poster.jpg` | 1280×720 JPEG | Module 4 | Frame from the opening of the recording, used as the video poster. |
| `public/media/positive-classroom-environments.mp4` | 5:48, 960×540 H.264 | Module 4 — **new here**, not on the original | Recording for Unit 4 Activity 1. Transcoded from a 1280×720 `.mov`; two-pass to stay under Cloudflare Pages' 25 MiB per-file limit. |
| `public/media/positive-classroom-environments-poster.jpg` | 1280×720 JPEG | Module 4 | Frame from the opening of the recording, used as the video poster. |
| `public/media/information-intensive-environment.mp4` | 6:11, 960×540 H.264 | Module 4 — **new here**, not on the original | Vlog for Unit 4 Activity 2. Transcoded from a 1280×720 `.mov`; two-pass to stay under Cloudflare Pages' 25 MiB per-file limit. |
| `public/media/information-intensive-environment-poster.jpg` | 1280×720 JPEG | Module 4 | Frame from the opening of the recording, used as the video poster. |
| `public/media/problem-solving-process.svg` | 1440×1000 SVG | Module 3 — **new here**, not on the original | The "Stuck? Six Moves." troubleshooting poster, drawn rather than exported so the type stays sharp at any size. Uses the site's own tokens with the declared fallback faces, since a standalone file cannot carry the web fonts. |
| `public/media/problem-solving-process.png` | 2880×2000 PNG | Module 3 | The same poster rasterized at 2x with sharp. This is the copy the discussion forum wanted, and the copy the page shows. |

The page-header background (dark diagonal beams) is a Google Sites stock theme image, not owned content. Not carried over.

---

## Linked / embedded documents — needs a decision

Two of these are **cohort collaborative documents containing other students' names and work**. Republishing them on a public personal site would expose classmates' contributions and names. The new site links to them rather than copying them.

| Item | Where | Type | Status |
| --- | --- | --- | --- |
| "Literacy Guide_M1-6" | Literacy | Google Doc, ~40k chars, multi-author cohort table | Linked, not copied — contains classmates' names |
| "M2U3A2_IDEACategories_24" | Module 2 | Google Doc, ~20k chars, multi-author cohort table | Linked, not copied — contains classmates' names |
| InTASC embed | InTASC Standards | Drive file | **Dead link.** File does not exist. Replaced by written content citing CCSSO (2011, 2013) directly — no embed. |

---

## Parity checklist

- [x] Every page from the original has a home here (10/17) — the seven M.Ed. pathway pages were dropped on purpose, not missed
- [x] Every placeholder carried over, and still visibly a placeholder — except Modules 3 to 6, which have since been written up or started and are marked complete
- [x] Every image downloaded and committed to `src/assets/original/`
- [x] Every outbound link recorded
- [ ] Decide what to do about the two cohort Google Docs (see above)
- [x] Replace the dead InTASC file — written out on the page instead of re-embedded, sourced to CCSSO
- [x] References de-duplicated into `src/data/references.ts`; every page renders its list from it, and `/portfolio/references` gathers all 74
