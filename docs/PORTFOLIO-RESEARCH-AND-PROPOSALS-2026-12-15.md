# FELOH GitHub Portfolio — Research and Proposals

**Date:** 15 December 2026  
**Scope:** Ten public repositories; profile presentation, project evidence, discovery, governance and next-stage execution  
**Status:** RESEARCH / PROPOSAL — recommendations are not implementation approvals  
**Account:** [@donfelohke](https://github.com/donfelohke)

## 1. Executive recommendation

Do not redesign the portfolio as a generic software-engineering profile, a single umbrella company, or a conventional product catalogue.

The repository evidence supports a distinctive polyrepo portfolio:

- **NAKEBUSEN** — the operating loc-care enterprise and sole transaction interface.
- **WARENA** — systems engineering and infrastructure practice.
- **GENJE** — creative practice: sound, code, movement and performance.
- **IKAI** — reflective-computing research / work in progress.
- **FELOH Corpus** — shared identity, evidence, terminology, provenance and governance.
- **Gallery** — asset rights and publication governance.
- **dwl-guile** and **home-service-dwl-guile** — supporting engineering repositories with upstream dependencies and licence obligations.
- **donfelohke.github.io** — NAKEBUSEN-first public customer website.
- **donfelohke** — founder profile and portfolio navigation.

The portfolio should make these distinctions legible in seconds, then let visitors inspect primary evidence in the repository that owns each claim.

**Recommended direction:** an evidence-led founder portfolio, not a collection of decorative project tiles.

## 2. Research method and evidence boundaries

This review combines:
1. Inspection of the ten repository root READMEs.
2. Review of the profile portfolio map and current portfolio review.
3. Review of the current profile/portfolio pull request context.
4. Comparison against GitHub's published guidance for profile customisation, pinned work, repository READMEs, documentation writing and repository security.

This is a README- and repository-navigation-level review. It is not a full source-code audit, user study, browser/accessibility audit, security configuration audit, live-service test, customer research study or deployment certification.

### External reference set

- GitHub, [Customizing your profile](https://docs.github.com/en/account-and-profile/how-tos/profile-customization): profile README and pinned repositories are intended to help visitors understand the person and work.
- GitHub, [Pinning items to your profile](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/pinning-items-to-your-profile): up to six repositories and gists can be pinned; order can be customised.
- GitHub, [About the repository README file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes): a README should explain what the project does, why it is useful, how to start, where to get help and who maintains it.
- GitHub, [Best practices for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories): README, licence, contribution guidance and security practices are part of responsible repository operation.
- GitHub, [Best practices for GitHub Docs](https://docs.github.com/en/contributing/writing-for-github-docs/best-practices-for-github-docs): user needs, clear purpose, priority ordering, short paragraphs, meaningful headings and scannable structure.
- GitHub, [Using your GitHub profile to enhance your resume](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume): highlight a small set of strong projects and make them easy to understand and explore.

These sources establish platform guidance, not a universal formula for portfolio success. The recommendations below are adapted to the actual project boundaries and evidence found in this account.

## 3. Findings from the repositories

### 3.1 Portfolio-level strengths

**Clear ownership and boundaries.** The READMEs consistently distinguish the commercial enterprise, engineering practice, research, creative practice, shared governance and asset governance.

**Maturity honesty.** WARENA, IKAI, GENJE and the supporting engineering repositories explicitly warn against treating research plans or successful compilation as proof of a deployed product. This is a strong foundation.

**Operational clarity in NAKEBUSEN.** The README names the sole current operating base as Eldoret, preserves Lodwar as provenance, lists fixed service prices and scopes, and states that an enquiry is not a booking. It also avoids publishing unverified payment identifiers or claiming an exact shop entrance.

**Technical provenance awareness.** The two dwl/Guix supporting repositories distinguish local work from upstream source and avoid assuming a licence or compatibility result without evidence.

**Governance and consent.** Gallery distinguishes ingestion from approval and records rights, consent, provenance and publication scope. This is a substantive differentiator, not merely administrative overhead.

### 3.2 Portfolio-level weaknesses and opportunities

**A. Too much navigation can obscure the best evidence.** WARENA and the Corpus have extensive research catalogues. The profile should not reproduce those catalogues. Each repository needs a small number of high-value entry points, with the complete index one level deeper.

**B. The portfolio needs proof objects, not more claims.** The README layer explains intent and boundaries well. The next improvement is a small number of inspectable artefacts: reproducible build records, test logs, design decisions, research evidence registers, approved service information and published creative work with rights clearance.

**C. The public website and GitHub portfolio serve different audiences.** The website is intentionally NAKEBUSEN-first and should remain focused on the customer journey. It should not become a multi-practice founder portal. The GitHub profile is the cross-practice portfolio index.

**D. Status terminology should be consistent but not forced.** Some repositories already have precise status statements. Add a status block only where it improves comprehension; do not add meaningless badges or claim every repository is a released product.

**E. Visual assets are not a shortcut to credibility.** Gallery requires explicit human approval. Do not publish generated or uploaded assets as documentary proof, use unlicensed logos, or add remote images merely to decorate READMEs.

**F. Account metadata is a separate task.** The intended pins and repository descriptions/topics require account/repository settings access. The documentation changes do not perform those changes.

## 4. Proposals

### Proposal P1 — Preserve a two-layer public experience

**Profile README:** founder identity, three practices, selected proof, research/shared foundations, supporting engineering and contact routes.

**NAKEBUSEN website:** customer-facing loc-care information only. Keep its language, prices, location and enquiry journey grounded in the NAKEBUSEN source of record.

Do not add WARENA, IKAI or GENJE service menus to the NAKEBUSEN website. Do not turn the profile README into a second NAKEBUSEN landing page.

**Acceptance criteria**
- A first-time visitor can identify the three practices and their repository destinations quickly.
- A customer seeking loc care reaches NAKEBUSEN without navigating the wider research ecosystem.
- A technical visitor can reach WARENA and supporting code without interpreting NAKEBUSEN as a technology marketplace.

### Proposal P2 — Add a small, evidence-backed featured-work section

Do not write generic case studies for all ten repositories. Start with at most four proof-led entries, only after the source artefacts exist.

| Candidate | Evidence object to publish | What it must not claim |
|---|---|---|
| NAKEBUSEN | Approved service catalogue, customer journey, bilingual website release record and documented QA | Revenue, customer satisfaction, conversion or service volume without measured evidence and consent. |
| WARENA | One reproducible, bounded engineering demonstration with source revision, environment, commands, logs and recovery notes | A sovereign platform, production deployment or performance advantage without validation. |
| IKAI | One research protocol and results from a controlled optical/display bench test, if actually executed | A completed mirror, biometric capability, diagnostic value or integrated product. |
| GENJE | One rights-cleared creative/technical artefact with creator credits, context and format/provenance | Implemented interoperability or cultural continuity without demonstrated work and appropriate evidence. |

FELOH Corpus and Gallery should be presented as governance infrastructure and evidence stewardship, not as competing products.

**Acceptance criteria**
- Each featured item links to a primary source artefact.
- Revision, date, method and result are recorded.
- Limitations and unresolved questions are visible.
- No unsupported numerical performance, impact or adoption claims.

### Proposal P3 — Introduce a shared project evidence card

Where useful, add a short consistent section to specialist READMEs:

- **Purpose:** one sentence.
- **Status:** one controlled state and date.
- **Current verified result:** link to the best evidence.
- **How to inspect or reproduce:** exact starting point.
- **Limitations:** the most material known caveat.
- **Next gate:** the next test or decision, not a vague roadmap.

Suggested status vocabulary:
- **OPERATING** — a real service or operation is active; specify its scope.
- **RESEARCH** — investigation is underway; no implementation implied.
- **PROPOSED** — design or decision is not approved/implemented.
- **PROTOTYPE** — an artefact exists; state what has and has not been tested.
- **IMPLEMENTED** — the described code or process exists at a stated revision.
- **VALIDATED** — defined tests passed under recorded conditions.
- **DEPLOYED** — the stated version is running in the named environment.
- **RETIRED** — no longer active; preserve historical provenance.

Do not use these labels as decorative badges. A status without a date, scope and evidence is weak.

### Proposal P4 — Strengthen technical proof in WARENA and supporting repositories

**WARENA**
1. Select one bounded demonstration from existing research rather than starting a new platform.
2. Identify upstream projects and exact revisions.
3. Record inputs, channels, toolchain, build environment and outputs.
4. Record clean build, evaluation, runtime and recovery as separate checks.
5. Publish known limitations and hardware requirements.
6. Do not publish private host details, secrets or personal data.

**dwl-guile**
1. Establish exact upstream base and local patch delta.
2. Reconcile component-level licences and copyright notices.
3. Define a repeatable build environment.
4. Record compositor launch, session, input/output and Guile REPL behavior separately.
5. Avoid claiming general wlroots compatibility or production readiness.

**home-service-dwl-guile**
1. Reconcile the package source with the actual upstream and fork revisions.
2. Document channel identity and fingerprint provenance from authoritative sources.
3. Record evaluation, build, activation, runtime and rollback separately.
4. Test whether the custom package override can use the WARENA fork; do not imply it works until tested.

### Proposal P5 — Keep IKAI research safe, bounded and falsifiable

1. Prioritise one optical/display bench question.
2. Define the measurement method, calibration needs, environment and repeatability.
3. Keep optional sensing out of scope until privacy, consent and necessity are justified.
4. Maintain local-first data handling and participant control.
5. Record null results and failed tests.
6. Do not claim diagnosis, emotion recognition, identity inference or autonomous judgement.

### Proposal P6 — Make GENJE's creative work inspectable

1. Choose one original, rights-cleared creative artefact.
2. Publish creator/performer/choreographer credits and permissions.
3. Record source format, timebase, coordinate assumptions and transformation history where technical formats are involved.
4. Distinguish notation, motion capture, animation, interpretation and performance.
5. Publish a demonstrator only when it exists and can be inspected.
6. Do not treat a format comparison or research protocol as an implemented converter.

### Proposal P7 — Make FELOH Corpus and Gallery easier to navigate

**FELOH Corpus**
- Maintain one authoritative ecosystem map and one programme register.
- Show owners, current status, latest evidence and next gate.
- Link to specialist sources instead of duplicating their content.
- Mark broad topic atlases as discovery maps, not completed research.

**Gallery**
- Keep the human approval workflow mandatory.
- Publish only approved assets with purpose-specific rights and consent.
- Add a compact public-facing asset index only if it helps visitors inspect released work; do not expose restricted or pending material.

### Proposal P8 — Finish portfolio discovery metadata

Recommended six pins:
1. [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) — NAKEBUSEN public entry.
2. [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) — operating enterprise.
3. [WARENA](https://github.com/donfelohke/WARENA) — engineering practice.
4. [feloh-corpus](https://github.com/donfelohke/feloh-corpus) — shared governance and evidence.
5. [Ikai](https://github.com/donfelohke/Ikai) — research.
6. [Genje](https://github.com/donfelohke/Genje) — creative practice.

The pin order is a proposed editorial hierarchy, not a ranking by technical maturity or quality. Confirm eligibility and set pins manually in GitHub profile settings.

For all ten repositories:
- Write a unique, plain-language description.
- Add only a small number of accurate, relevant topics.
- Set a homepage URL only when it is genuinely useful for that repository.
- Do not apply identical topics or generic descriptions indiscriminately.
- Do not claim metadata changes until verified on GitHub.

### Proposal P9 — Apply proportionate repository assurance

Use GitHub's repository guidance as a baseline, but assess each repository according to its function and actual permissions.

- Review licence and upstream provenance before asserting a repository-wide licence.
- Provide contribution and security reporting guidance where the repository is intended for external collaboration.
- Verify Dependabot alerts, secret scanning, push protection and code scanning availability/status rather than assuming they are enabled or disabled.
- Use branch protection and required checks on repositories with active production/publication risk where permissions and workflow support allow.
- Keep branch and PR changes small, reviewable and reversible.
- Do not introduce empty boilerplate files solely to make repositories look standardised.

## 5. Priority and sequence

| Priority | Proposal | Why now | Dependency |
|---|---|---|---|
| P0 | Complete profile PR review and link validation | Establish a coherent entry point | CI and human review |
| P0 | Complete NAKEBUSEN website PR review separately | Protect the real customer-facing surface | Conflict inspection, Kiswahili review, device/accessibility QA |
| P1 | Create one WARENA reproducible demonstration | Highest-value technical proof opportunity | Select bounded existing work and environment |
| P1 | Publish one NAKEBUSEN release/QA record | Demonstrates operational discipline without exposing customer data | Real device/browser/accessibility results |
| P1 | Create one GENJE rights-cleared work sample | Makes creative practice tangible | Asset provenance and approval |
| P1 | Execute one IKAI bench protocol | Converts research plans into measured evidence | Test setup, method and calibration |
| P2 | Add evidence cards to specialist READMEs | Consistent maturity signalling | Verified artefacts first |
| P2 | Apply descriptions, topics and pins | Improve discovery | Manual metadata access and eligibility |
| P2 | Reconcile open/stale PRs and issues | Reduce maintenance noise | Per-PR source and conflict review |
| P3 | Security and branch governance audit | Improve operational resilience | Permission to inspect settings |

## 6. Measurement plan

Do not invent targets before collecting a baseline. Measure:
- time for a new visitor to identify the three practices and the correct destination;
- successful navigation to the intended repository or customer enquiry route;
- proportion of specialist READMEs with a current status and evidence link;
- proportion of technical claims with a reproducible or inspectable artefact;
- stale links and duplicate navigation records;
- PR age, review latency and unresolved conflicts;
- completion of human QA and release checks.

For NAKEBUSEN, any customer journey analytics must be privacy-respecting and must not introduce tracking contrary to the website's approved constraints. Prefer qualitative usability testing and aggregate, consent-based operational measures over invasive visitor profiling.

## 7. Risks and non-goals

- **Brand dilution:** do not collapse NAKEBUSEN, WARENA and GENJE into a generic umbrella business.
- **Research inflation:** a programme, proposal, literature review or test plan is not a completed result.
- **Commercial confusion:** only NAKEBUSEN handles commercial enquiries and transactions.
- **Privacy risk:** do not publish customer data, private host configuration, secrets, biometric data or identifying participant records.
- **Rights risk:** no Gallery asset is public by default; obtain specific approval.
- **Upstream/licensing risk:** preserve source attribution and component-level licence requirements.
- **Maintenance burden:** do not create more dashboards, repositories, badges or workflows unless they remove a demonstrated problem.
- **False assurance:** a green CI check does not establish accessibility, runtime behavior, security posture or a successful live deployment.

## 8. Decisions requested

These are recommendations for staged adoption, not permission to bypass existing repository review rules.

1. Adopt the two-layer public experience: GitHub profile as cross-practice portfolio; NAKEBUSEN website as customer-facing service entry.
2. Prioritise evidence artefacts over further decorative profile redesign.
3. Select one bounded WARENA demonstration, one NAKEBUSEN QA record, one GENJE work sample and one IKAI bench protocol.
4. Apply the proposed six-pin order after confirming eligibility.
5. Keep repository metadata and security-setting changes separate from content PRs.
6. Review and approve each repository-specific implementation before merge or deployment.

## 9. Definition of done

The portfolio is materially stronger when:
- visitors can distinguish the three practices and their boundaries without reading internal governance documents;
- each featured claim has an inspectable source artefact;
- research, prototype, implementation, validation and deployment are not conflated;
- NAKEBUSEN's public customer journey remains clear, accurate and privacy-respecting;
- specialist repositories remain authoritative for their own work;
- metadata, pins and security controls are verified rather than assumed;
- all public releases have appropriate human review and documented QA.

---

**F3L0H 🇰🇪 · @donfelohke · #HisGenjeness**  
**GRACE · GRIT · GLORY · GENJE ZA WARENA**
