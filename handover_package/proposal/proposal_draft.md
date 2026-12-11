# Fieldnote — Contest Proposal Draft

## Prompt Requirements Checklist
- [x] Placeholder name `Fieldnote` used consistently; no invented logos or brand guidelines.
- [x] Every cost figure, user metric, and technical assumption labeled `[Estimate]`, `[Hypothesis]`, or `[Assumption]`.
- [x] Independent standalone open-source application with own backend/identity (not a Mastodon fork or wrapper).
- [x] Target length: strictly **8 to 9 pages** (`Fieldnote_Fediverse_Product_Proposal.pdf`) with zero awkward page breaks or orphan headings.
- [x] Judging weights addressed: Audience & Need (25%), Product Distinctiveness (20%), UX/Accessibility/Journeys (20%), Technical Feasibility & Assumptions (20%), MVP Discipline & Open-Source Plan (15%).
- [x] Embedded visuals: 4 annotated wireframes (`Wireframe_01`–`04`) + 1 System Architecture diagram (`05_system_architecture.png`).
- [x] Required tables: At-a-Glance Summary, Competitive Gap, In-Scope v1 vs Deferred v1.5/v2, Cross-Server Interop Test Matrix, Effort & Cost Estimates, Infrastructure Cost Assumptions, Third-Party License Disclosure.

## Layout Plan
- **Archetype**: Archetype 1 (Continuous Flow) with Page 1 executive cover/summary block, flowing cleanly across 8–9 A4 portrait pages (`margin: 15mm 15mm 17mm`), running footer `"Fieldnote — Product & Architecture Proposal | Page X of Y"`.
- **Palette**: Neutral slate (`#0F172A` primary ink, `#334155` body text, `#F8FAFC` subtle surface, `#CBD5E1` borders) + single functional accent `#0F766E` (teal), matching the wireframes and architecture diagram.
- **Typography**: `Inter, 'DejaVu Sans', sans-serif` at `10.5pt` body (`line-height: 1.48`), `10pt` tables, `9pt` captions/footnotes, `'DejaVu Sans Mono'` for handles, ActivityPub types, and status tags.
- **Pagination**: Target 8–9 pages total. Keep wireframes paired cleanly with their journey commentary, and keep tables/callouts unsplit (`break-inside: avoid` on `tr`, `.callout`, `figure`).

---

## Executive Summary & Product Thesis
Fieldnote is a standalone, open-source **work-in-progress (WIP) build-log platform** for independent hardware builders, open-source maintainers, indie toolmakers, and civic researchers. It solves a structural gap across existing tools: chronological microblogs bury multi-week progress, real-time chat traps debugging solutions, and long-form blogs impose too much friction for daily bench updates.

ActivityPub **amplifies** Fieldnote rather than defining it. A creator's primary workflow—posting a 60-second build log with a status tag (`PROTOTYPE`, `BLOCKED`, `SOLVED`, `SHIPPED`)—automatically assembles a structured **Living Project Timeline** locally while federating out as readable `Note`/`Article` objects to Mastodon, Misskey, and Pixelfed followers.

## Section 1: Product Vision & Initial Audience
- **Primary Persona**: Maya, an independent environmental hardware builder designing a solar LoRaWAN watershed sensor over 10 weeks. She needs fast daily capture, structured milestone history, and targeted peer debugging when blocked—without maintaining a full blog or managing a Discord server.
- **Competitive Gap**: Mastodon/Elk (ephemeral stream), Discord (unindexed chat black hole), Substack/Ghost (high-friction newsletter), Fieldnote (60-second WIP logs + Living Timeline + Reply-to-Milestone promotion).
- **Retention Loop**: Capture (`<60s` log) -> Federate (broadcast `BLOCKED` or `PROTOTYPE` to Fediverse) -> Debug (receive cross-instance replies) -> Curate (`Promote to Milestone` / `Branch Sub-Log`) -> Compound (public Living Timeline attracts contributors).
- **4 Falsifiable Hypotheses**: H1 (60s capture cadence), H2 (Reply-to-Milestone conversion), H3 (Starter Pack Day-1 retention), H4 (GitHub README badge referral loop).

## Section 2: Distinctive Experience, UX & Wireframes
- **Signature Feature**: Reply-to-Milestone Promotion & Project Branching.
- **Wireframes 01–04** embedded with user journey flows, WCAG 2.1 AA compliance (`4.5:1+` contrast, `44x44px`+ touch targets, mandatory alt-text, `J/K/C/P` shortcuts, ARIA landmarks).
- **Mobile / PWA Strategy**: Responsive web + installable PWA at launch; native iOS/Android deferred until `>1,500 WAU [Hypothesis]` and verified push/camera demand.

## Section 3: Focused MVP & Scope Discipline
- **In-Scope v1 vs. Deferred v1.5/v2** table.
- **Cold-Start Mitigation**: Direct WebFinger follow-by-handle, curated Starter Packs, Mastodon `following.csv` import, per-project RSS/Atom feeds.
- **Account Recovery**: WebAuthn/Passkeys primary + email magic link fallback + 8 single-use recovery codes + ActivityPub `Move` migration.
- **Launch Moderation**: `Block`, `Mute`, `Flag` federation, shared domain blocklists, CW `summary` tags, Admin Moderation Queue.

## Section 4: Preliminary Technical Approach
- **Clean-Slate Modular Monolith**: Python/Django + Celery vs. TypeScript/Fedify comparison; why Mastodon fork is rejected.
- **Architecture Diagram** (`05_system_architecture.png`) embedded.
- **Cross-Server Interoperability Test Matrix**: `Follow`, `Create`, `Reply`, `Delete` (Tombstones), `Block` across Mastodon, Misskey, Pixelfed, GoToSocial.
- **Honest AP Limitations**: `Followers-only` depends on remote enforcement; `Delete` is best-effort; no universal quote-post standard.

## Section 5: Delivery & Operating Plan
- **13-Week Phased Roadmap**: Phase 0 Discovery (W1–W2), Phase 1 Core Web (W3–W6), Phase 2 Federation & Moderation (W7–W10), Phase 3 Closed Alpha & Hardening (W11–W13).
- **Effort & Cost Ranges (`[Estimates]`)**: Phase 0 Discovery, Web MVP, Later Native Mobile, Monthly Maintenance.
- **Infrastructure Cost Estimate (`[Assumptions]`)**: 1,000 MAU, 200 DAU, 2 posts/user/week, 40% with 800KB image, ~150GB CDN egress -> ~$65–$110/mo.
- **Top 4 Technical Unknowns** requiring paid discovery.

## Section 6: First Community, Open-Source & Handover Plan
- **First 100 Active Users Playbook**: Pre-launch cohort (15–20 builders), weekly federated Demo Fridays curator bot, 1-click GitHub README live changelog badges.
- **Open-Source Governance**: AGPL-3.0 core + MIT/Apache-2.0 SDKs, `CONTRIBUTING.md`, single-command `docker-compose` with local federation test harness.
- **Third-Party License Disclosure Table**.
