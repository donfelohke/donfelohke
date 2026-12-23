# FELOH GitHub Portfolio Review

**Review date:** 15 December 2026  
**Scope:** Public GitHub portfolio presentation, repository roles, discoverability, evidence and governance  
**Status:** Focused portfolio review; not a complete source-code, runtime, security or deployment audit  
**Account:** [@donfelohke](https://github.com/donfelohke)

## Executive assessment

The portfolio has a coherent identity and a defensible polyrepo structure. Its main weakness is not the number of repositories or the brand architecture; it is the distance between the strength of that architecture and the speed with which a first-time visitor can understand the work, inspect evidence and identify the right entry point.

The profile README has therefore been revised around three practical questions:

1. What are the distinct practices?
2. Where can a visitor inspect each practice?
3. What is research, what is operational, and where do transactions belong?

The revision reduces doctrine-heavy repetition, moves the three practices forward, gives each a clear destination, and keeps research and shared governance visible without presenting them as commercial products.

## Portfolio architecture

| Layer | Repository | Role | Public maturity statement |
|---|---|---|---|
| Public entry | [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | NAKEBUSEN-first public website | Website source and release checks require separate human, device and live-deployment verification. |
| Founder identity | [donfelohke](https://github.com/donfelohke) | Profile and portfolio navigation | Navigation layer; not a separate operating practice. |
| Commercial | [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | Loc-care enterprise | Sole commercial and transaction interface. |
| Engineering | [WARENA](https://github.com/donfelohke/WARENA) | Systems engineering and infrastructure | Keep research, qualification, implementation and deployment claims distinct. |
| Shared governance | [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | Identity, terminology, evidence, provenance and cross-project governance | Shared source of record; specialist repositories remain authoritative for their work. |
| Research | [Ikai](https://github.com/donfelohke/Ikai) | Reflective-computing research | Research / work in progress; not a released product. |
| Creative | [Genje](https://github.com/donfelohke/Genje) | Sound, code, movement and performance | Creative practice; not a checkout or booking surface. |
| Asset governance | [Gallery](https://github.com/donfelohke/Gallery) | Rights, consent, provenance and publication approvals | Supporting governance repository, not a practice domain or public CDN. |
| External reference | [engstrand-config/dwl-guile](https://github.com/engstrand-config/dwl-guile) | Guile-configurable dwl compositor project | External project; WARENA's configuration or integration does not imply source ownership or maintenance. |
| External reference | [engstrand-config/home-service-dwl-guile](https://github.com/engstrand-config/home-service-dwl-guile) | Guix Home integration project | External project; no WARENA source ownership or maintenance claim. |

## Findings

### 1. Identity and positioning — strong

The GRACE / GRIT / GLORY architecture is clear and distinctive:

- GRACE = NAKEBUSEN
- GRIT = WARENA
- GLORY = GENJE / GENJENESS

FELOH remains the human author and founder. IKAI is research at the intersection of NAKEBUSEN and WARENA. FELOH Corpus is the shared governance layer. These are not additional commercial practices.

**Action:** preserve this architecture; do not flatten it into one generic technology or lifestyle brand.

### 2. First-visit discoverability — improved, still needs measurement

The prior profile README contained accurate material but asked visitors to process a large amount of doctrine and navigation before seeing concise descriptions of the work.

**Action completed in this change:** reorganised the profile into practice-first sections, added direct repository entry links, clarified supporting repositories and shortened the principles section.

**Still required:** observe the profile on mobile and desktop, verify link destinations, and test whether a new visitor can identify the correct project without prior context.

### 3. Evidence and proof of execution — principal gap

The repository descriptions establish purpose and research direction, but this review does not certify a portfolio-wide set of deployed products, reproducible builds, runtime demonstrations, customer outcomes or measured benchmarks.

**Action:** build evidence-led case studies only from verifiable repository artefacts. Each case study should state:
- problem and intended user;
- scope and design constraints;
- architecture and upstream dependencies;
- exact repository revision;
- reproducible commands and environment;
- test/build/runtime results, with dates;
- limitations, unresolved risks and next gate.

Do not manufacture showcase metrics or describe a proposal as a shipped capability.

### 4. Maturity signalling — needs consistency

A visitor should be able to distinguish operational enterprise work, engineering research, prototypes, creative research and deployed software without reading several documents.

**Action:** add a short, maintained status block to each specialist README where the status is not already unmistakable. Use controlled terms such as **OPERATING**, **RESEARCH**, **PROPOSED**, **PROTOTYPE**, **IMPLEMENTED**, **VALIDATED**, **DEPLOYED** and **RETIRED**. Do not promote a status without evidence.

### 5. Documentation and governance — substantial foundation

The profile, WARENA, IKAI, GENJE and FELOH Corpus READMEs provide meaningful navigation and boundaries. The Corpus explicitly states that it connects specialist records rather than replacing them. This is the correct polyrepo governance model.

**Action:** improve selectively. Do not replace substantial specialist documentation with generic boilerplate or duplicate research into the profile repository.

### 6. Website and conversion — separate release gate

The public website is NAKEBUSEN-first. The website change tracked in [PR #253](https://github.com/donfelohke/donfelohke.github.io/pull/253) must be assessed independently from this profile review. Human Kiswahili review, device/browser/accessibility checks, merge review and post-merge deployment verification remain distinct gates.

**Action:** do not treat a passing source-level workflow as proof of a successful live release or customer conversion.

### 7. Account metadata and pinned repositories — manual account-level work

The intended pinned order remains:

1. donfelohke.github.io
2. NAKEBUSEN
3. WARENA
4. feloh-corpus
5. Ikai
6. Genje

Repository descriptions, topics, homepage metadata and profile pins are account/repository metadata tasks. They were not changed by this documentation PR and must not be reported as complete.

## Prioritised implementation plan

### P0 — Public entry and navigation

- [x] Rework profile README around practice-first navigation.
- [x] Link the profile to this review and the portfolio operating map.
- [ ] Review the profile on mobile and desktop.
- [ ] Verify all profile links and pin order manually.
- [ ] Complete the independent website PR #253 review and its outstanding human QA.

### P1 — Proof and maturity

- [ ] Create one evidence-backed case study per practice only where source artefacts support it.
- [ ] Add explicit maturity/status summaries to specialist READMEs where useful.
- [ ] Record reproducible engineering demonstrations for WARENA and supporting repositories.
- [ ] Keep IKAI research and GENJE creative research clearly distinguished from implemented outputs.

### P2 — Portfolio metadata and maintenance

- [ ] Set accurate repository descriptions and relevant topics.
- [ ] Apply the approved six-repository pin sequence.
- [ ] Reconcile stale/open PRs individually against current base branches and evidence.
- [ ] Review branch governance and security controls using permissions that can actually read those settings.
- [ ] Run a dated link and documentation-index audit across all ten repositories.

## Guardrails

- No new repositories are needed for this portfolio improvement.
- No force-push, history rewrite, mass merge or mass closure.
- No changes to account settings, repository settings, pins, production deployment, DNS or payment configuration are implied by this report.
- Preserve the authority of specialist repositories and FELOH-MANIFEST-001.
- **ONLY NAKEBUSEN TRANSACTS.**
- Keep facts, research, proposals, prototypes, validation and deployment separate.

## Completion criteria

The portfolio is ready to be called overhauled only when each repository has a current source-backed review, focused changes have been reviewed and merged, links and pins are verified, project-specific validation is recorded, and public deployments are independently checked.

This review records the current assessment and a focused profile improvement. It does not claim those wider completion criteria have been met.

---

**F3L0H 🇰🇪 · @donfelohke · #HisGenjeness**  
**GRACE · GRIT · GLORY · GENJE ZA WARENA**
