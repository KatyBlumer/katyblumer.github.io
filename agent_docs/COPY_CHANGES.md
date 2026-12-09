# Copy changes for katyblumer.com

Instructions for the writing model: facts come ONLY from Katy's CV (July 2026, pasted below the list). Don't invent details. Tone: first person, plain, concise (match the existing About page). Each item gives the file, the exact current text, and what to change. Don't put the phone number on the site.

**NEW (not on the CV yet):** Katy has just started a job at YouTube. Details (team, title, start date, location) to be supplied by Katy; use placeholders `[YouTube role/team]` rather than guessing. This supersedes the "Google Student Researcher" framing: update the About paragraphs (1b, 1c), sidebar bio / description / location (item 2), and the CV page (item 5) to reflect the current role. It also likely settles the `[STATUS]` question below (PhD completed?); confirm with Katy. Katy will give the writing model the CV directly.

**Open question for Katy (affects several items):** the CV says PhD "expected August 2026", but today is Dec 2026. Is she now Dr. / graduated / on the job market? Wording below is marked `[STATUS]` where it depends on this.

---

## 1. About page: `_pages/about.md`

**1a. Front-matter title and excerpt**
Current:
```
title: "About me"
excerpt: "About me"
```
Change: `title` is the H1 and browser-tab title; `excerpt` becomes the og:description / link preview text. Make the excerpt a one-sentence real summary (e.g. role + research area). Title can stay "About me" or become "Katy Blumer".

**1b. Paragraph 1**
Current:
> I'm a fifth-year PhD student in computer science at Cornell University, where I'm extremely fortunate to be advised by Jon Kleinberg. I am broadly interested in extracting patterns from complex data; this includes both long-term user trajectories on social media, and understanding and interpreting machine learning predictions.

Problems: "fifth-year" is wrong (started Aug 2019; CV says expected Aug 2026). `[STATUS]`. Research description predates the LLM work. Update to reflect: dissertation "Probing Complex Systems: Quantitative Investigations of AI and Sociotechnical Dynamics at Scale"; current focus on LLM behavior (prompt wording effects on LLM preference evaluations, self-preference bias, LLM text generation/embeddings/detection), plus toxicity over user lifetimes on Reddit/Wikipedia, plus interpretability of ML predictions.

**1c. Paragraph 2**
Current:
> Previously, I worked at Google Health on machine learning for detecting disease and other novel signals in retina images,
> after graduating with a BS in Physics from NYU Abu Dhabi. During my PhD, I also interned at Google Accelerated Science in 2020.

Problems: out of order/outdated. Facts from CV: BS Physics NYU Abu Dhabi; Google software engineer 2014-2019 (Payments Infrastructure 2014-16, then Brain/Health 2016-19: retinal fundus ML); Google Accelerated Science student researcher May 2020 - Aug 2022 (so "in 2020" is wrong, it was 2020-2022, and not just an intern); Google Discrete Algorithms student researcher, Nov 2025 - present.

**1d. NEW: "Recent / News" section** (add under the intro)
Add a NeurIPS 2026 entry: *Empirical Regularities in Subjective Decision-Making by LLMs* (K. Blumer, J. Kleinberg, R. Kumar, A. Tompkins). Leave placeholders for paper / poster / code links, and `[poster time/location]`; Katy to supply. Also a line for the Scientific Reports paper and the arXiv preprint (Asymptotic Behavior of Transformers).

**1e. NEW: Contact**
No email is shown anywhere today. CV email is katy.blumer@gmail.com (Katy to confirm she wants it public; if so I'll add it to config).

---

## 2. Sidebar bio and site description: `_config.yml`

Current (line ~15): `description : &description "Cornell PhD Student"`
Current (author block): `bio : "PhD Student @ Cornell CIS"`
Current (author block): `location : "Ithaca, NY"`

Change: bio/description to match current status `[STATUS]` (and mention Google Student Researcher if desired); location should be **San Francisco Bay Area, CA** per CV. (I will make the config edit for location once copy is approved, or Katy can decide to drop location.)

---

## 3. Publications: `_publications/` + `_pages/publications.md`

Current: three placeholder files (`2009-10-01-paper-title-number-1.md`, `2010-...-2.md`, `2015-...-3.md`) with text such as "Paper Title Number 1", "Journal 1", "Your Name, You." and links to `academicpages.github.io/files/paperN.pdf`. (I'm deleting these. The writing model should create the replacements.)

Create one file per paper in `_publications/`, filename `YYYY-MM-DD-short-slug.md`, same front-matter format as the old ones (`title`, `collection: publications`, `permalink: /publication/<slug>`, `excerpt`, `date`, `venue`, `paperurl`, `citation`). Use full author lists exactly as in the CV; bold Katy. Newest first is automatic. Entries (from CV):

1. Asymptotic Behavior of Transformers. arXiv preprint, 2026. (Blumer, Juan, Kleinberg, Kumar, Rashtchian, Tompkins)
2. Empirical Regularities in Subjective Decision-Making by LLMs. NeurIPS, 2026. (Blumer, Kleinberg, Kumar, Tompkins)
3. Tracking Patterns in Toxicity and Antisocial Behavior Over User Lifetimes on Large Social Media Platforms. Scientific Reports, 2025. (Blumer, Kleinberg)
4. Using a Cross-Task Grid of Linear Probes to Interpret CNN Model Predictions On Retinal Images. IMLH workshop at ICML, 2021.
5. Direct Uncertainty Prediction for Medical Second Opinions. ICML 2019. (Raghu*, Blumer* equal contribution)
6. Predicting Progression of Age-related Macular Degeneration from Fundus Images using Deep Learning. arXiv, 2019.
7. The Algorithmic Automation Problem: Prediction, Triage, and Human Effort. arXiv, 2019.
8. Predicting Cardiovascular Risk Factors from Retinal Fundus Photographs using Deep Learning. Nature Biomedical Engineering, 2018.
9. Using a deep learning algorithm and integrated gradients explanation to assist grading for diabetic retinopathy. Ophthalmology, 2018.
10. Deep learning for predicting refractive error from retinal fundus images. Investigative Ophthalmology & Visual Science, 2018.
11. Folding Complex DNA Nanostructures From Limited Sets of Reusable Sequences. Nucleic Acids Research, 2016.
12. Precise quantification of cellular uptake of cell-penetrating peptides using fluorescence-activated cell sorting and fluorescence correlation spectroscopy. BBA-Biomembranes, 2016.
13. Synthesis of silver nanoparticles for the dual delivery of doxorubicin and alendronate to cancer cells. Journal of Materials Chemistry B, 2015.
14. (Fun) An Abundance of Katherines: The Game Theory of Baby Naming. SIGBOVIK, 2024. (Blumer*, Donahue*, Fritz, Ivanovich, Lee, Luo, Meng, Van Koevering*). The CV frames it as a "joke" conference with real math; keep that light.

Month/day for each `date:` is unknown; use `-01-01` unless Katy supplies. For `paperurl`, use arXiv/DOI/OpenReview links Katy supplies; otherwise omit the "Download" line rather than leaving a broken link. Consider grouping the page into "Selected / ML" vs. "Earlier work" or leaving flat.

Also in `_pages/publications.md`: the Google Scholar sentence is wrapped in `{% if author.googlescholar %}` and currently reads "You can also find my articles on my Google Scholar profile." Fine to keep.

---

## 4. Teaching: `_teaching/` + nav

Current: `_teaching/2014-spring-teaching-1.md` and `_teaching/2015-spring-teaching-2.md`. Text includes "Teaching experience 1", "University 1, Department", "City, Country", "This is a description of a teaching experience. You can use markdown like any other post." (I'm deleting these.)

Create entries from the CV:
- **CS 1340: Choices and Consequences in Computing**, Spring 2021, Cornell University. TA (CV: first offering of the course; a new "ethics for computer scientists" class focused on contemporary applications; contributed to course materials).
- **CS 6850: Graduate Information Networks**, Fall 2024, Cornell University. Role not specified in CV (presumably TA; confirm with Katy).

Front-matter fields: `title`, `collection: teaching`, `type`, `permalink: /teaching/<slug>`, `venue`, `date`, `location: "Ithaca, NY"`.

---

## 5. CV page: `_pages/cv.md`

Current page is entirely placeholder ("B.S. in GitHub, GitHub University, 2012", "Ph.D in Version Control Theory...", "Skill 1/2/3", etc.). Not in the nav but reachable at /cv/ and /resume.
Options: (a) replace with a short web CV using the content below and a link to the PDF; (b) replace with just a link to the PDF. Recommend (b)+short education/experience summary. The PDF to host: `Katy_Blumer_CV_resume_2026-07.pdf` into `files/`. The CV PDF includes phone + email, so confirm Katy is OK with a public copy, or make a version without phone number.

Education: Cornell PhD Computer Science (expected Aug 2026) `[STATUS]`, advisor Jon Kleinberg; NYU Abu Dhabi BS Physics.
Skills: Proficient Python, C++, Java; some experience HF transformers/hooks, PyTorch, TensorFlow, SLURM, Go, etc.; Arabic/French/Spanish intermediate.

---

## 6. Other site text

- `_pages/talks.html` title "Talks and presentations" and `_talks/*` ("Talk 1 on Relevant Topic in Your Field", "This is a description of your talk...") are placeholder. CV lists no talks. Recommendation: delete (I'm removing them). If Katy wants a Talks/Posters section, she should supply the list; NeurIPS poster could go here.
- `_pages/404.md`: excerpt "Page not found. Your pixels are in another canvas." and body "Sorry, but the page you were trying to view does not exist --- perhaps you can try searching for it below." There is no search box on the page, so "searching for it below" is wrong. Reword (e.g. link back to home / publications).
- `_includes/footer.html` credit line "Powered by Jekyll & AcademicPages, a fork of Minimal Mistakes" is fine; optional to trim.
- `_pages/terms.md` (Privacy Policy mentions Disqus comments and third-party advertisers, neither used) is being removed; nothing to write.

---

## Appendix: source facts from CV (Jul 2026)

- Google, Discrete Algorithms, Student Researcher, Mountain View CA, Nov 2025 - present. Prompt word-choice effects on preference evaluations across four frontier LLMs (GPT, Claude, Gemini, Qwen); surface-level variation significantly shifts outputs (NeurIPS 2026 submission); LLM self-preference bias when evaluating self-edited text.
- Cornell, PhD student, Aug 2019 - present, advisor Jon Kleinberg. Current: LLM text generation, embeddings, LLM-generated-text detection. Exploratory: refusal behavior in Llama-3.1-8B via QKV attention interventions. 500M comments over 14 years on Reddit and Wikipedia: pre-2013 users became less toxic over time, post-2013 users more toxic, consistent on both platforms (Scientific Reports). Linear probes for CNN retinal predictions across 93 tasks (~164k models) (IMLH). AI Policy and Practice (AIPP) Working Group, MacArthur-funded. TA for first offering of "Choices and Consequences in Computing."
- Google Accelerated Science, Student Researcher, Remote, May 2020 - Aug 2022: interpreting ML predictions via alternate predictions trained on intermediate representations; Blender simulated examples; depth info in fundus images for DME prediction.
- Google Brain/Health, Software Engineer, Sep 2016 - Aug 2019: retinal fundus models (cardiovascular risk factors incl. age/gender; disease progression), interpretability, DB/labeling infra, co-supervised two interns.
- Google Payments Infrastructure, SWE, Sep 2014 - Sep 2016.
- Earlier research: UCSF Douglas Lab (DNA origami, summer 2014), NYUAD Magzoub Lab (capstone, 2013-14), NYU Brujic Lab (2013); Google internships 2012, 2013.
