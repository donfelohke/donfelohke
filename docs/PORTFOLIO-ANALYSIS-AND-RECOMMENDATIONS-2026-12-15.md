# FELOH GitHub Portfolio — Analysis and Recommendations

**Date:** 15 December 2026  
**Status:** ANALYSIS / RECOMMENDATIONS  
**Scope:** Ten public repositories, portfolio presentation, evidence quality, project maturity, discoverability, governance and execution priorities  
**Companion documents:** [Portfolio review](PORTFOLIO-REVIEW-2026-12-15.md) · [Research and proposals](PORTFOLIO-RESEARCH-AND-PROPOSALS-2026-12-15.md) · [Portfolio operating map](PORTFOLIO-OVERHAUL-2026-12-15.md)

## 1. Executive judgement

The FELOH portfolio is not best understood as ten unrelated GitHub repositories. It is a governed polyrepo ecosystem with three authored practices, one research programme, shared governance, asset stewardship, supporting engineering and a customer-facing public website.

Its differentiation is the combination of:
- an operating specialist loc-care enterprise;
- a libre-first systems engineering practice;
- a Genge-rooted creative practice;
- reflective-computing research;
- cross-project evidence, terminology and governance;
- rights-aware creative asset stewardship.

The architecture is coherent. The immediate opportunity is to make its evidence and outputs more visible without flattening the practices into one generic brand.

**Overall recommendation:** stop expanding portfolio-level description for now. Shift the next improvement cycle toward a small number of verified, public proof artefacts, supported by a concise profile and authoritative specialist documentation.

## 2. Portfolio assessment

Scores are qualitative judgements from the inspected repository READMEs and portfolio documentation. They are not external ratings, measured user research or source-code audit scores.

| Dimension | Assessment | Evidence-based rationale |
|---|---|---|
| Identity coherence | Strong | The GRACE / GRIT / GLORY roles are consistently explained. |
| Repository architecture | Strong | Specialist repositories retain authority; Corpus connects rather than replaces them. |
| Commercial boundary | Strong | NAKEBUSEN is explicitly the sole transaction interface. |
| Research maturity honesty | Strong | IKAI and WARENA distinguish plans and research from completed implementation. |
| Technical proof visibility | Needs work | Root documentation is stronger on purpose and qualification than on concise, reproducible demonstrations. |
| Creative proof visibility | Needs work | GENJE explains methods and provenance but needs a small, rights-cleared work sample to make the practice tangible. |
| Customer-facing clarity | Promising | NAKEBUSEN publishes fixed scopes and prices, location caveats and enquiry safeguards. Live usability and customer outcomes remain unmeasured. |
| Navigation and discoverability | Good foundation | Cross-links exist, but long indexes and repeated governance context can delay access to the best evidence. |
| Security and release assurance | Incomplete assessment | Available repository review does not establish account-wide security settings or full branch protections. |
| Portfolio maintenance | Needs consolidation | Several open PRs and overlapping programme records need individual status reconciliation. |

## 3. Strategic analysis

### 3.1 The portfolio has two distinct public audiences

**Audience A — customers and service prospects.** Their task is to understand NAKEBUSEN's loc-care services, prices, location and enquiry process. They should not have to understand the full FELOH ecosystem.

**Audience B — collaborators, technical peers, researchers, creative partners and general portfolio visitors.** Their task is to understand the founder's practices, inspect work, evaluate evidence and find the correct specialist repository.

These audiences require different entry points.

**Recommendation:** retain the NAKEBUSEN-first website as the customer surface. Use the GitHub profile as the cross-practice portfolio index. Do not turn the customer website into an ecosystem portal or the GitHub profile into a second service catalogue.

### 3.2 The strongest differentiator is governance plus craft, not a claim of scale

The inspected repositories show careful separation of:
- commercial operations and engineering capability;
- research hypotheses and tested results;
- local changes and upstream source;
- creative work and cultural attribution;
- asset possession and publication permission;
- enquiry and confirmed booking.

This is a credible operating philosophy. It should be demonstrated through concrete examples rather than repeated as slogans.

**Recommendation:** select proof artefacts that show the method in action: a verified customer journey, a reproducible build, a measured bench test, a rights-cleared creative work sample and a source-backed research synthesis.

### 3.3 The portfolio should not optimise for repository count or activity theatre

Ten repositories are already enough to express the ecosystem. More repositories, badges, generated contribution graphics, visitor counters or frequent cosmetic commits would add maintenance without necessarily increasing trust.

**Recommendation:** optimise for usefulness, provenance, reproducibility and visitor comprehension. Keep the repository count stable unless a real ownership boundary requires a new repository.

### 3.4 The portfolio has a proof imbalance

The READMEs are detailed about purpose, scope, policies and research directions. They are less immediately effective at surfacing a small, dated, verifiable result at the top of each project.

This is especially visible in:
- WARENA: many technical qualification and research plans, but the front page needs one clear, bounded, reproducible result.
- IKAI: a well-bounded research proposition and safety model, but proposed bench work must be distinguished from executed measurements.
- GENJE: thoughtful format and authorship principles, but an inspectable creative artefact would help visitors understand the practice.
- Supporting compositor/Guix repositories: useful build and provenance cautions, but validation must remain tied to exact revisions and environments.
- NAKEBUSEN: clear published service terms, but public-facing QA and customer outcomes should be evidenced separately.

**Recommendation:** one high-quality proof artefact per practice is more valuable than many new overview documents.

## 4. Repository-specific analysis and recommendations

### 4.1 Founder profile — portfolio index

**Assessment:** identity and boundaries are clear; the revised profile has improved practice-first navigation. The remaining risk is that the profile still becomes a documentation directory instead of a showcase.

**Recommendations**
1. Keep the introduction to one compact statement.
2. Keep GRACE, GRIT and GLORY as the main visual and information hierarchy.
3. Add a featured-work section only when there are real artefacts to feature.
4. Put Corpus, Gallery and supporting engineering below the three practices.
5. Keep detailed governance and historical records one level deeper.
6. Verify mobile rendering, dark/light themes, link destinations and screen-reader flow.

**Do not:** add unverified skills lists, technology badges, contribution statistics, customer counts or performance metrics.

### 4.2 NAKEBUSEN — operating enterprise

**Assessment:** strongest operational clarity in the portfolio READMEs. The service scope, fixed prices, Eldoret operating base, Lodwar provenance, direct enquiry model and customer safeguards are stated with useful precision.

**Recommendations**
1. Treat the approved service catalogue as the controlling commercial record.
2. Run a real customer-task review: identify a service, understand its price/scope, locate the business, initiate an enquiry and understand what happens next.
3. Conduct device/browser/accessibility checks and record actual results.
4. Obtain human Kiswahili review from a competent speaker before treating translations as final.
5. Keep the exact entrance and arrival instructions explicitly unverified until confirmed.
6. Keep any customer outcomes anonymised, consent-based and evidence-backed.
7. Do not add checkout, payment automation, appointment confirmation or tracking without a separate, justified decision and explicit approval.

**Success evidence:** a dated QA report and verified customer journey, not a claim of increased sales or conversion without measurement.

### 4.3 WARENA — systems engineering

**Assessment:** strong engineering doctrine: libre-first, local-first, reproducibility, interoperability, upstream respect and honest maturity. The risk is that breadth of research can overshadow a demonstrated engineering result.

**Recommendations**
1. Select one bounded, already-scoped engineering problem.
2. Freeze the source revision and toolchain.
3. Publish exact dependencies, inputs, commands, logs and outputs.
4. Separate evaluation, build, installation, runtime and recovery outcomes.
5. Include a clean-room reproduction or a second independent reproduction where practical.
6. Publish limitations and known failure modes.
7. Link the demonstration from the root README; retain the complete research index deeper in docs.

**Success evidence:** another technically capable person can reproduce the stated result under the documented conditions.

### 4.4 IKAI — reflective-computing research

**Assessment:** the README is appropriately explicit that IKAI is research/work in progress, not a released product. Its participant authority and non-diagnostic boundaries are important.

**Recommendations**
1. Choose one narrow optical/display question before expanding sensing.
2. Write a protocol with a measurable hypothesis, variables, equipment, calibration and repeatability criteria.
3. Record test conditions and raw/processed results with provenance.
4. Include null results and uncertainty.
5. Keep optional sensing out of scope until necessity, privacy and consent are justified.
6. Keep data local and participant-controlled.

**Success evidence:** a reproducible bench result with stated uncertainty. A test plan alone does not satisfy this criterion.

### 4.5 GENJE — creative expression

**Assessment:** the repository explains the relationship between sound, code, movement and performance and correctly distinguishes formats and authorship. The practice remains difficult to experience through a README alone.

**Recommendations**
1. Select one original, complete and rights-cleared work sample.
2. Record creators, performers, collaborators, source material and permissions.
3. Supply a concise context note and an inspectable media or source artefact.
4. For technical motion/music work, record timebase, coordinate system, format version and transformation loss.
5. Separate concept sketches, research, notation, implementation and performance.
6. Do not publish private or culturally restricted material merely to make the portfolio look active.

**Success evidence:** a public artefact with explicit authorship, rights, context and provenance.

### 4.6 FELOH Corpus — shared governance and evidence

**Assessment:** the source-of-record model is sound. The principal risk is information overload and duplicate navigation across a large research programme.

**Recommendations**
1. Maintain one authoritative ecosystem map and programme register.
2. Give each programme a named owner, status, last reviewed date, evidence pointer and next gate.
3. Label broad subject atlases as discovery maps, not completed research.
4. Link to specialist repositories rather than copying their operational facts.
5. Reconcile open pull requests against current base branches one by one.
6. Preserve historical decisions and superseded records with clear status rather than silently rewriting history.

**Success evidence:** a visitor or contributor can identify the authoritative source and current status without reconciling conflicting copies.

### 4.7 Gallery — asset governance

**Assessment:** strong rights and consent discipline. Gallery correctly states that ingestion or a commit does not grant publication approval.

**Recommendations**
1. Keep explicit human approval as a release gate.
2. Separate internal archive, pending curation and approved public assets.
3. Record the permitted channel and purpose for every published asset.
4. Preserve originals and transformation history.
5. Create a public showcase only when there are approved assets and a clear audience need.

**Success evidence:** every public asset has a traceable source, rights basis, consent scope and approval record.

### 4.8 dwl-guile — compositor engineering

**Assessment:** the README correctly warns that compile success does not prove session stability or compatibility. Upstream provenance and component licensing are material.

**Recommendations**
1. Record exact upstream base, local delta and component licence inventory.
2. Pin and document the build environment.
3. Add a test/validation plan only where it can be run reliably.
4. Record build, launch, session, input/output and REPL checks separately.
5. Publish supported and untested configurations.
6. Avoid broad claims of compatibility or production readiness.

### 4.9 home-service-dwl-guile — Guix integration

**Assessment:** README surfaces a significant package-source distinction: the default package definition points to the upstream tag and does not automatically package the separate WARENA-maintained fork.

**Recommendations**
1. Make the source relationship visually explicit in the README.
2. Record the exact upstream and fork revisions.
3. Verify channel identity/fingerprint from authoritative source records.
4. Test package override behavior before claiming support for the WARENA fork.
5. Separate evaluation, build, activation, runtime and rollback results.

### 4.10 Public website — NAKEBUSEN entry

**Assessment:** correct separation from the wider GitHub portfolio. Its constraints protect speed, privacy and customer clarity.

**Recommendations**
1. Keep the static, bilingual, text-first implementation unless evidence demonstrates a real limitation.
2. Test core tasks on common mobile devices and constrained connections.
3. Review keyboard navigation, focus, contrast, semantic structure and screen-reader announcements.
4. Confirm translations with a human reviewer.
5. Test the actual WhatsApp enquiry route and ensure wording does not imply automatic booking.
6. Verify the live deployment independently after any merge.

## 5. Prioritised recommendations

### P0 — Protect correctness and finish existing release gates

1. Review the profile portfolio PR as one coherent change; validate all links and document structure.
2. Keep the NAKEBUSEN website PR separate. Resolve conflicts through review, not force-push.
3. Complete human Kiswahili review and device/accessibility QA.
4. Reconcile the existing issue and PR backlog. Do not mass-close or mass-merge.
5. Preserve the commercial, research and governance authority boundaries.

### P1 — Produce evidence, not more portfolio copy

1. WARENA: one reproducible engineering demonstration.
2. NAKEBUSEN: one dated customer-journey and release QA record.
3. GENJE: one original rights-cleared work sample.
4. IKAI: one executed and documented optical/display bench protocol.

Each item must have a source revision/date, method, result, limitations and responsible repository.

### P2 — Improve repository discovery and consistency

1. Add compact evidence/status blocks where they materially help.
2. Reduce duplicated navigation and long root-level catalogues.
3. Write unique repository descriptions and accurate topics.
4. Apply the proposed pin order manually after confirming eligibility.
5. Check links, case-sensitive paths and external references on a schedule.

### P3 — Improve assurance proportionately

1. Inspect workflow permissions and third-party action pinning.
2. Review branch rules and required checks for repositories with meaningful release risk.
3. Verify Dependabot, secret scanning, push protection and code scanning states where available.
4. Review licence and upstream provenance.
5. Keep security findings, settings and remediation evidence in a dated register.

## 6. Recommended pin order

The six-pin proposal is an editorial sequence, not a quality ranking:

1. **donfelohke.github.io** — public NAKEBUSEN entry.
2. **NAKEBUSEN** — operating loc-care enterprise.
3. **WARENA** — engineering practice.
4. **feloh-corpus** — shared evidence and governance.
5. **Ikai** — research.
6. **Genje** — creative practice.

This ordering places the customer entry first, then the three practices and the shared governance/research layers. If the primary portfolio audience changes toward technical collaborators, WARENA may move ahead of NAKEBUSEN; pin order should follow audience intent rather than vanity.

## 7. What not to do

- Do not create more repositories to solve a navigation problem.
- Do not make the NAKEBUSEN website a portfolio portal.
- Do not turn IKAI into a public product prematurely.
- Do not describe WARENA research plans as deployed infrastructure.
- Do not claim GENJE format interoperability without a working, tested implementation.
- Do not publish Gallery assets without explicit rights and release approval.
- Do not add generic badges, counters, inflated skills lists or invented metrics.
- Do not standardise every README into the same boilerplate.
- Do not enable broad automation or security settings without understanding permissions, cost, workflow impact and recovery.
- Do not merge or deploy solely because a workflow is green.

## 8. Measurement and review cadence

Set a baseline before setting numeric targets.

**Monthly**
- Link and navigation integrity.
- Open PR age, review state and conflict status.
- Project status and evidence freshness.
- Unresolved licence/provenance questions.

**At each release**
- Revision and environment.
- Build/test/runtime results appropriate to the project.
- Human review and accessibility checks where user-facing.
- Known limitations and rollback/recovery path.
- Live deployment verification where applicable.

**Quarterly**
- Portfolio comprehension review with a first-time reader.
- Pin and metadata relevance.
- Repository security posture and workflow permissions.
- Whether each active research programme still has a justified next gate.

## 9. Decision register

| Recommendation | Decision status | Next responsible action |
|---|---|---|
| Preserve three-practice architecture | Existing canon | Maintain; do not rebrand. |
| Keep website NAKEBUSEN-first | Existing architecture | Complete independent website QA. |
| Keep profile as ecosystem index | Recommended | Review and merge profile PR through normal process. |
| Prioritise evidence artefacts | Recommended | Select bounded deliverables and owners. |
| Create four proof artefacts | Proposed | Confirm feasibility and execute one at a time. |
| Apply six repository pins | Proposed | User to set manually in profile UI. |
| Update descriptions/topics | Proposed | Apply individually and verify. |
| Expand security controls | Requires audit | Verify current state, then propose exact changes. |

## 10. Final recommendation

The next portfolio cycle should be an **evidence-production cycle**, not another redesign cycle.

Start with WARENA because a reproducible engineering demonstration can establish technical credibility and provide a concrete example of the portfolio's core principles: upstream respect, local control, reproducibility and honest reporting.

In parallel, complete NAKEBUSEN's real customer-journey QA because it is the live commercial interface. Then publish a GENJE creative artefact and execute a narrow IKAI bench protocol when the necessary equipment and method are ready.

Only after those artefacts exist should the profile add a featured-work section. This prevents the portfolio from becoming a polished description of work that visitors cannot yet inspect.

**Decision standard:** every public claim should have an authoritative owner, a current status, and an evidence path. If any of those is missing, label the claim as research, proposal or unknown.

---

**F3L0H 🇰🇪 · @donfelohke · #HisGenjeness**  
**GRACE · GRIT · GLORY · GENJE ZA WARENA**
