# FELOH Portfolio System & Public Presentation
**Revision:** 2026-12-21  
**Authority:** shared portfolio navigation and presentation policy; specialist repositories remain authoritative for their own content.

## Purpose

This document aligns the public website, GitHub profile and specialist repositories without collapsing distinct work into one generic brand or implying that every research programme is a released product.

The public experience has two complementary jobs:

1. **NAKEBUSEN conversion:** make loc-care services, fixed scope, prices, location, contact and the human-confirmed appointment process immediately understandable.
2. **F3L0H proof of work:** make engineering, creative practice and research inspectable through the correct specialist repository and evidence record.

The website is the audience-facing front door. GitHub is the source, history, documentation and contribution layer.

## Canonical identity and practice architecture

- **F3L0H / @donfelohke / #HisGenjeness** — founder identity and authorial connection.
- **GRACE → NAKEBUSEN** — loc-care enterprise and the only commercial transaction interface.
- **GRIT → WARENA** — systems engineering, infrastructure and technical capability.
- **GLORY → GENJE** — Genge-rooted creative expression, sound, code, movement and performance.
- **IKAI** — reflective-computing research at the intersection of NAKEBUSEN and WARENA; research / work in progress, not a released product.
- **FELOH Corpus** — shared terminology, evidence, provenance, governance and cross-project navigation.
- **Gallery** — asset rights, consent, provenance and publication approval; not a public CDN or fifth practice domain.

**ONLY NAKEBUSEN TRANSACTS.** WARENA, GENJE, IKAI, the Corpus and Gallery are not parallel checkouts or booking surfaces.

## Verified repository inventory

The following eight repositories were visible under the `donfelohke` owner account on 2026-12-21. This is an ownership and navigation inventory, not a claim that every file, issue, release or workflow in each repository has been independently audited.

| Repository | Portfolio role | Public maturity statement |
|---|---|---|
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | Public website and NAKEBUSEN-first entry | Published static site; deployment and live rendering must be checked separately |
| [donfelohke](https://github.com/donfelohke/donfelohke) | GitHub profile README and portfolio index | Profile narrative and routing |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl) | Commercial loc-care practice | Current operating base: Eldoret, Kenya |
| [WARENA](https://github.com/donfelohke/WARENA-Digital) | Engineering and infrastructure practice | Research, qualification plans and implementation only where evidenced |
| [GENJE](https://github.com/donfelohke/GENJE-Digital-Natives) | Creative practice | Authored creative practice and technical research; do not invent released works |
| [IKAI](https://github.com/donfelohke/IKAI-Reflective-Computing) | Reflective-computing research | RESEARCH / WORK IN PROGRESS; not a released product |
| [FELOH Corpus](https://github.com/donfelohke/Black-Afrika) | Shared governance and knowledge corpus | Source of record for cross-project definitions and evidence |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset governance | Initialized governance workflow; publication requires explicit approval |

### External engineering references

The following repositories are owned by `engstrand-config`, not by `donfelohke`:

- [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile)
- [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile)

They were checked in GitHub repository search on 2026-12-21 and exist. They may be discussed as upstream or external references, but must never be presented as FELOH-owned repositories or as proof of personal authorship without a specific contribution record.

## Audience journeys

### NAKEBUSEN customer

1. Understand the loc-care offer and Eldoret operating location.
2. Compare the three published service scopes and fixed prices.
3. Enquire through WhatsApp or phone.
4. Agree suitability, timing, scope and total directly with a human.
5. Receive explicit confirmation before treating an appointment as booked.

No fake availability, automated booking confirmation or implied payment automation. Independent-works support must remain separate from service payments.

### Engineering, creative and research visitor

1. Understand the practice boundary in plain language.
2. Open the selected project or research record.
3. See its status, evidence, limitations and next validation gate.
4. Reach the correct repository for source, documentation or contribution.

## Public website design system

The design direction is **editorial, tactile, restrained and unmistakable**—not a generic SaaS dashboard, luxury template or motion demo.

- Floating top identity: `GRACE · GRIT · GLORY`, `NAKEBUSEN`, `The Black Pearl`; central icon-only telephone action with `Powered by WARENA` beneath; right-aligned `F3L0H`, `@donfelohke`, `#HisGenjeness`.
- Mobile dock is secondary navigation; it must not duplicate the telephone action.
- NAKEBUSEN service offer and enquiry path remain the dominant commercial journey.
- Project cards show a specific title, owning practice, maturity label, concise context and a direct evidence link.
- Q&A and secondary information use tap-to-reveal disclosures where that reduces initial screen density.
- Motion is limited to purposeful transitions and ambient detail. Respect `prefers-reduced-motion`; no motion-only information.
- Typography and composition carry the identity. Texture, ornament and animation must not reduce readability or obscure the CTA.
- Do not publish unapproved customer, founder or practitioner imagery. Gallery approval is a prerequisite for public asset use.
- Keep the site static, light, keyboard accessible and usable without analytics, trackers, third-party font CDNs or unnecessary runtime dependencies.

## Evidence and maturity rules

Use the most precise applicable status:

- **LIVE** — publicly reachable and currently operational; provide a working destination and date of verification.
- **IMPLEMENTED** — code or artifact exists at a named revision; not necessarily deployed.
- **VALIDATED** — a stated test or measurement passed in a named environment; publish method and result.
- **PROTOTYPE** — an experimental artifact exists; identify what works and what remains unverified.
- **RESEARCH** — source-led investigation, synthesis or test plan; not a delivered capability.
- **PROPOSED** — a design or plan awaiting implementation.
- **UNKNOWN / NOT VERIFIED** — evidence is absent, stale or insufficient.

A repository existing does not prove a product exists. A document does not prove implementation. A passing build does not prove runtime behaviour. A successful deployment workflow does not by itself prove that the public CDN is serving the latest page. A screenshot is not a substitute for accessibility or functional testing.

## Current public implementation — 29 December 2026

The public site now has seven routes: Home, About, NAKEBUSEN, Practices, Work, Research and Visit. The homepage leads with **Beautiful Roots.** and a considered loc-care proposition; NAKEBUSEN retains the direct customer journey and the sole transaction boundary. The Research route is a source-linked atlas for **BEFORE AFRICA · AFRICA TODAY · BECOMING AFRICA**, with research outputs, evidence grades and contribution guidance. The implementation remains static HTML/CSS, text-first and image-free, with no frameworks, analytics, tracking, remote font CDN or booking/payment automation. The existing EN/SW toggle remains on the homepage; full Swahili parity across every new route remains a separate translation task and must not be implied.

## Repository README baseline

Every specialist README should answer, near the top:

1. What this repository is—and what it is not.
2. Its relationship to the FELOH practice architecture.
3. Current maturity and what is demonstrably present.
4. The best starting documents and working entry points.
5. What a visitor can inspect, run, validate or contribute.
6. Important boundaries, limitations, ownership and attribution.

Keep deep research in specialist documents and link to it from the README. Do not duplicate the entire corpus in every repository.

## Review and release gates

Before merging a public portfolio change:

- Verify every internal and external link against its actual destination.
- Check that no repository is presented as owned unless it is owned.
- Check service prices, scope, location and contact against NAKEBUSEN's controlling records.
- Check that the brand triad and transaction boundary remain consistent.
- Run repository-specific tests and static validation.
- Inspect mobile and desktop screenshots, keyboard focus, contrast, reduced motion and tap targets.
- Verify the Pages deployment workflow and then independently inspect the live page; report cache or rendering discrepancies plainly.
- Keep the change set focused and preserve each specialist repository's own governance.

## Research references

- [GitHub Docs — Using your GitHub profile to enhance your resume](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume) — profile README, selected projects, useful READMEs, repository descriptions and tests.
- [R—K ’26: Portfolio led by presence](https://tympanus.net/codrops/2026/04/07/r-k-26-the-thinking-and-code-behind-a-portfolio-led-by-presence/) — identity, rhythm, interaction and sustained visual refinement.
- [Portfolio Redesign 2026 — Alexander Horner](https://www.alexanderhorner.com/work/portfolio-2026) — editorial typography, asymmetry, restrained palette and screenshot-led iteration.

These references inform design decisions; they do not override the user's brand canon, static-site constraints, evidence rules or accessibility requirements.

---

**F3L0H 🇰🇪 · GRACE · GRIT · GLORY**  
**Beautiful Roots. Considered Loc Care.**


## Public copy and presentation standard · 23 December 2026

The cross-repository editorial authority is the [FELOH Public Copy & Editorial Standard](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-PUBLIC-COPY-AND-EDITORIAL-STANDARD-2026-12-23.md). It applies **BEAUTY × TECH × CREATIVE — SHOW, DON'T TELL** without collapsing the practices into one generic agency voice. Each public section must provide a distinctive signal, a plain explanation, inspectable proof, a real action and any necessary boundary.

The current implementation authority is the [homepage designcopy conversion record](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/DESIGNCOPY-CONVERSION-PASS-2026-12-29.md) and the [multi-page experience implementation record](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/MULTI-PAGE-EXPERIENCE-IMPLEMENTATION-2026-12-29.md). Earlier page-by-page planning PRs remain historical provenance, not the current implementation specification. Specialist repositories remain authoritative for their own claims and evidence. Keep project maturity explicit; never treat repository presence, a merged pull request or passing CI as proof of a deployed product or real-world outcome.

### Practice-specific presentation

- **NAKEBUSEN / GRACE:** loc-care offer, fixed scope/prices, Eldoret, direct enquiry and explicit booking/payment safeguards.
- **WARENA / GRIT:** systems, workloads, architecture, reproducibility, validation and operational limits.
- **GENJE / GLORY:** actual sound, movement, code, performance, authorship, collaborators and provenance.
- **IKAI:** research questions, privacy, participant authority, validation and unreleased status.
- **FELOH Corpus:** shared canon, evidence, provenance and institutional governance.
- **Gallery:** rights, consent, asset origin and scoped publication approval.
