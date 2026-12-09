# Website TODO (pre-NeurIPS audit, 2026-12-10)

**Status (updated 2026-12-10):** code fixes done and pushed. Remaining work is mostly copy: see COPY_CHANGES.md (the current list). Items below are checked off where done; "PARTLY DONE" items are left unchecked.

## Hidden pages to re-enable (not copy)
- [ ] CV: delete `published: false` from `_pages/cv.md` once the real CV page is written.
- [ ] Teaching: delete `published: false` from `_pages/teaching.html` and uncomment the Teaching item in `_data/navigation.yml` once entries exist.
- [ ] Publications is still in the nav but empty until entries are added.
- [ ] Site was never test-built locally (Jekyll not installed here). Check the live site after each push.


Site is the AcademicPages/Jekyll template, served at katyblumer.com (CNAME). Most content beyond the About page is still template placeholder. Audit was done against both the repo and the live site.

## P0 — fix before the poster session

### Broken links / bugs (code, not copy)
- [x] **LinkedIn link is broken.** `_config.yml` has `linkedin: "https://www.linkedin.com/in/katyblumer/"` but `_includes/author-profile.html` prepends `https://www.linkedin.com/in/`, producing `https://www.linkedin.com/in/https://www.linkedin.com/in/katyblumer/`. Fix: set `linkedin: "katyblumer"`. — DONE
- [ ] **Publications page shows 3 fake papers** ("Paper Title Number 1–3", "Journal 1", "Your Name, You"), and their PDF links point to `academicpages.github.io/files/paperN.pdf` (someone else's site). Delete `_publications/2009-*`, `2010-*`, `2015-*` and `files/paper{1,2,3}.pdf`; add real entries (see Copy section). Each needs title, venue, date, authors, `paperurl` (arXiv/OpenReview/PDF on this site), citation. — PARTLY DONE: fake entries + PDFs deleted; real entries still TODO (see COPY_CHANGES.md §3)
- [ ] **Teaching page shows placeholder** ("Teaching experience 1", "University 1, Department"). Also `_teaching/2015-spring-teaching-2.md` has a duplicate permalink (`/teaching/2015-spring-teaching-1`) so it collides with the first. Replace with real entries or remove the Teaching nav item (`_data/navigation.yml`). — PARTLY DONE: placeholders deleted; page + nav item hidden. Re-enable after real entries added
- [x] **Live placeholder pages still published and listed on /sitemap/ (footer link):** /cv/ (fake "GitHub University" CV), /talks/, /portfolio/, /year-archive/, /markdown/, /terms/, /talkmap.html, /categories/, /tags/, /collection-archive/, /page-archive/, /non-menu-page/, /archive-layout-with-content/, /markdown_generator/, 4 sample blog posts (+ a 2199 "future post"), 2 portfolio items, 4 sample talks. Decide per page: delete, or (`published: false` / `sitemap: false`). Easiest: delete everything in `_posts/`, `_portfolio/`, `_talks/`, `_drafts/`, `_data/comments/`, and the unused `_pages/*` archives. Remove the "Sitemap" footer link in `_includes/footer/custom.html` once the sitemap is no longer useful. — DONE: all deleted (sitemap, talks, portfolio, posts, markdown, terms, talkmap, generators)
- [ ] **CV page**: either replace the placeholder with the real CV (content below) or delete the page. Friends can reach it by URL today (/cv/, also /resume) even though it's commented out of the nav. Plan: upload CV PDF to `files/`, link to it, and optionally inline a short version. — PARTLY DONE: page hidden (`published: false`). Real CV still TODO
- [ ] **Sidebar "Follow" button** is a template leftover with no function/dropdown purpose — verify it expands the links on mobile; otherwise fine.
- [x] **Canonical / og URLs point to `katyblumer.github.io`** while the site serves from katyblumer.com. Set `url: https://katyblumer.com` in `_config.yml` (also fixes absolute asset URLs and sitemap/feed). — DONE (url: https://katyblumer.com)
- [x] **Profile image is 10 MB** (`images/profile.png`, added in commit 8b91d88). Resize to ~400–600px square and compress (JPG/WebP or optimized PNG, <200 KB). Page load on conference wifi/phones will be bad otherwise. — DONE (now images/profile.jpg, 195 KB)
- [x] **PRIVACY: `images/passport_image.odf.pdf` (untracked, 8 MB) is sitting in the images dir.** Do NOT commit it. Move it out of the repo (or add to `.gitignore`). Also add `.DS_Store` to `.gitignore`. — DONE: moved to ~/Documents, .DS_Store gitignored

### Copy (hand to the writing model; needs current CV)
- [ ] **About page (`_pages/about.md`)**: says "fifth-year PhD student" — outdated (it's Dec 2026; confirm current year / expected graduation / whether on job market). Update advisor line, research interests, and add current work. Title is the generic "About me"; consider a more useful title/excerpt (the `excerpt` is also the og:description and is just "About me"). Mention NeurIPS 2026 poster with title, one-line summary, and links (paper, poster PDF, code, project page) — a "News" / "Recent" section at the top is the most useful addition for conference visitors.
- [ ] **Sidebar bio (`_config.yml` `author.bio`)**: "PhD Student @ Cornell CIS" — update to match current status. Same for site `description` ("Cornell PhD Student").
- [ ] **Previous experience paragraph**: "Google Health … retina images"; "Google Accelerated Science in 2020" — verify wording against CV, add any internships/positions since.
- [ ] **Publications**: write entries from CV for every paper (incl. the NeurIPS one): authors with Katy bolded, venue/year, links (PDF/arXiv/code/poster). Order: newest first. Mark preprints vs. published. 
- [ ] **Talks**: add real talks/posters from CV or delete the Talks section entirely (currently hidden from nav but live).
- [ ] **Teaching**: add real TA/instructor roles from CV (course, semester, role) or remove.
- [ ] **CV**: provide current CV PDF; decide inline vs. link-only.
- [ ] **Contact**: no email shown anywhere (`author.email` is blank). Decide whether to add one (consider a public/obfuscated address) — people at the poster will want it.

## P1 — soon after

- [ ] **Sidebar links**: add GitHub (`author.github` is commented out `#"KatyBlumer"`), and maybe Bluesky/OpenReview/Semantic Scholar if used. **Twitter handle `KatyBlumer`** resolves (redirects to x.com) but confirm it's still the active account; consider dropping if unused. Verify Google Scholar profile (fkpwCJ0AAAAJ) loads and is up to date (it does return 200).
- [ ] **Add `rel`/structured data**: `social.links` is empty so JSON-LD `sameAs` is `null`; fill in profile URLs.
- [x] **Google Analytics is misconfigured**: `analytics.provider: google-universal` but `tracking_id` is blank, so a broken `ga('create','')` snippet ships on every page, and Universal Analytics is dead anyway. Set `analytics.provider: false` (or move to GA4). — DONE: provider set to false
- [ ] **Footer**: "Powered by Jekyll & AcademicPages…" credit is fine to keep; update/trim as desired. `terms.md` privacy page mentions Disqus/ads, which don't apply — delete or rewrite. — PARTLY DONE: sitemap link and terms page removed; footer credit left as is
- [ ] **Favicon / manifest**: `images/` contains template favicons and `site-logo.png`; replace or confirm acceptable. Delete unused template images (`500x300.png`, `image-alignment-*`, `foo-bar-identity*`, `paragraph-*`, `editing-talk.png`, `3953273590_704e3899d5_m.jpg`, `bio-photo*.jpg`).
- [ ] **Template cruft in repo**: `talkmap*`, `markdown_generator/`, `CHANGELOG.md`, `CONTRIBUTING.md`, `_config.dev.yml`, `package.json`, etc. Not user-visible except `/markdown_generator/` and `/talkmap.html`; remove when convenient.
- [ ] Mobile check: view site on a phone (QR code on the poster is likely how people land here) — check About page, sidebar collapse, and image size.
- [ ] Check `_includes/author-profile.html` still renders the map-marker for `employer` (copy-paste bug uses same icon) — only matters if employer is set.

## Suggested poster-related additions
- [ ] A short URL/QR target: confirm `katyblumer.com` itself works over HTTPS (currently redirects fine from github.io) and has the poster paper link above the fold.
- [ ] Add poster PDF to `files/` and link it from the About/News section and the publications entry.

## Verified OK
- katyblumer.com/ , /publications/, /teaching/ return 200; github.io redirects to katyblumer.com.
- Google Scholar link resolves.
- LinkedIn profile URL itself returns 999 to curl (LinkedIn blocks bots); verify manually after fixing the prefix bug.

## Note for writing model
Source of truth for facts is Katy's CV (to be provided) — don't invent publication details, dates, venues, or course names. Keep tone consistent with the existing About page (first person, plain, concise).
