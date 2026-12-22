# Sreshtav Portfolio — Cursor-Ready Product Requirements Document
Version: 1.1 — GitHub Pages MVP | Prepared: December 21, 2026 | Target public MVP: December 28, 2026

## 0. Operating instructions for Cursor
This document is the product source of truth. Read `DESIGN_SYSTEM.md` alongside it. Implement incrementally, not in a single massive generation. Before each task: inspect repository, state plan and files to change, implement smallest vertical slice, run tests/build, report changes and open questions. Do not publish until content approval. Never invent achievements, first-person reflections, testimonials, scores or research results.

## 1. Vision and positioning
Create a polished, authentic, admissions- and opportunity-oriented portfolio for Sreshtav Gollamudi, a high-school junior graduating June 2028. Audiences in priority order: college admissions officers; professors/research mentors; internship recruiters; scholarship committees; student collaborators; general visitors. Purpose: show *who he is*, what he cares about, peer/community contribution, technical inquiry and evidence, and readiness to learn. Do not make a trophy wall or generic startup/developer landing page. Explicitly welcome research mentorship, summer 2027 programs and internships, without suggesting any selection is guaranteed.

### Agreed voice
Home/About: first-person, subject to Sreshtav's approval. Projects: factual and technical, accessible to nonspecialists. Impact: personal reflection plus validated evidence. Achievements: factual, restrained. No unverified superlatives.

### Hard privacy exclusions
Do NOT publish or include in public source, JSON, metadata, alt text, Git history, generated copy, sitemap or analytics: immigrant family background; first-generation educational journey; family agricultural roots; family financial details; private family information. Do not publish personal phone number, home address, birth date, school schedule, or private records. Do not copy the raw master knowledge base or original unredacted resume into the site repository. Only approved photos, including consent for any identifiable third parties.

## 2. Scope and priorities
P0 launch: responsive Home, About, Projects listing and at least one approved flagship case study, Leadership & Impact, Achievements, Beyond Classroom, Contact, public privacy-safe résumé, GitHub/LinkedIn links, YouTube-ready preview component, accessible navigation, SEO, privacy notice, basic page analytics, functional contact delivery, secure external sharing workflow, deployment. P1 if time: filters, theme toggle, section entrance animations, event analytics, journal first post. Phase 2: authenticated private area, advanced visitor journeys, custom admin dashboard, richer case studies. Never show blank or 'coming soon' public pages; hide unpublished items from navigation and sitemap.

## 3. Information architecture
- `/` Home: portrait + authentic introduction; 'What drives me'; community and peer impact; featured technical work; understated credentials; beyond classroom; opportunity invitation.
- `/about/` First-person story, curiosity, motivation, interests and aspirations; approved photos.
- `/projects/` Filterable optional listing; featured flagship AI benchmarking first; categories AI, Cybersecurity, Engineering, Software; each item clearly tagged `completed`, `ongoing`, or `exploration`.
- `/projects/[slug]/` Layer 1: 30-second overview; Layer 2: problem/question, personal role, approach, methods, architecture, testing, results, limitations, lessons, next questions; Layer 3: approved GitHub/README/demo/video/artifacts.
- `/impact/` Cyber awareness, peer tutoring, coding club, STEM outreach, gardening donations, swim assistance, other leadership; explain motivation, personal contribution, beneficiaries, verified outcomes, learning.
- `/achievements/` Verified academics, AP/SAT, certifications, competitions; date, source/status, individual vs team attribution.
- `/beyond/` Swimming, gardening, maritime interest, chess and other approved interests; no family-origin narrative.
- `/journal/` Learning & Exploration, unpublished until an approved article exists. `/journal/[slug]/` optional.
- `/contact/` Form, existing professional email via button, GitHub and LinkedIn; research/internship/collaboration/general categories.
- `/privacy/`, `/404/`.

Global navigation: Home, About, Projects, Impact, Achievements, Contact; Beyond and Journal via About/footer if necessary. Persistent resume link or CTA. Keyboard and mobile access.

## 4. Content inventory and publication gate
Source inputs supplied outside the public repository: `SRESHTAV_CURSOR_MASTER_CONTEXT.md` and `Gollamudi_Sreshtav_Resume_CSIntern.pdf`. They are research material, NOT public content. Resume contains newer reported SAT 1560, GPA 4.0, AP Scholar with Distinction, CyberPatriot rankings, solo Governor's Cup claim, 350+ lb annual produce, 100+ prompts and service numbers; master context contains older/different reports (e.g. SAT 1540 superscore, gardening 100+ lb/year and 500+ lb/three years, team Governor's Cup). Do not resolve by guessing. Require approved evidence before publishing contested numbers. Project candidate: multi-model LLM benchmarking, repo `https://github.com/sreshtav-0/GenAI/tree/Multi-Modal-StreamLit-ChatBot`; verify repository accessibility, README, individual role, methods, data, outcomes. Other experience/award/activity entries become internal draft records and are published only when approved.

Use an INTERNAL verification register, stored outside deployed assets: claim_id, claim, source, evidence_path, owner, last_checked, status (`draft`, `needs_evidence`, `approved`, `rejected`), public_copy. All production content must have `approved: true`; enforce build-time filtering and tests. For numeric metrics, verify official score sheets, certificates, event records or contemporaneous logs; distinguish parent-reported from independently documented. First-person copy must be reviewed by Sreshtav.

## 5. Content schemas
Use Astro content collections (Markdown/MDX or structured JSON/YAML) with typed validation. Project fields: slug, title, shortSummary, question, motivation, role, status, category[], tech[], date, featured, approved, thumbnail, alt, problem, methodology, implementation, results, limitations, lessons, nextSteps, repoUrl?, demoUrl?, youtubeId?, artifactLinks[], updatedAt. Impact fields: slug, title, category, role, context, contribution, beneficiaries, outcomes[], reflection, photos[], approved, updatedAt. Achievement fields: title, category, date, issuer, individualOrTeam, description, evidenceRefInternal, approved. Journal fields: title, date, category, relatedProjects[], approved, body. Keep internal evidence references out of generated output. Missing media: render clean fallback, not broken links. Never embed private files in `/public` or `dist`.

## 6. Functional requirements and acceptance criteria
**FR-01 Navigation**: All published routes accessible with keyboard; active states; responsive menu; no broken links; 404 fallback.
**FR-02 Project portfolio**: Featured project links to dedicated case study; card supports image, summary, tech, status, repo/demo/video. If video missing, omit control. All external links `rel=noopener noreferrer` when opening new tabs.
**FR-03 YouTube**: Store video ID/URL as data; show thumbnail and play affordance; embed only on click (privacy-enhanced embed where feasible); consent/privacy notice; no empty embeds. Test no video and valid video cases.
**FR-04 Impact**: At least three approved stories at launch, if evidence available; otherwise show fewer, never invented placeholders. No unapproved third-party faces.
**FR-05 Contact**: Name, email, optional organization, inquiry type (Research, Internship, Collaboration, General), message, validation, spam controls, success/error feedback, email notification. Do not include visitor messages or PII in analytics. No secrets in client JS. Select a production-supported third-party form service or serverless endpoint; verify delivery before launch. Rate limit or anti-bot verification server-side if custom endpoint.
**FR-06 Résumé**: Public redacted PDF under stable URL `/resume.pdf`; parent approval; no phone/private information. Private extended version shared only through externally hosted access-controlled expiring links, not shipped with static site. Record only aggregate download events.
**FR-07 Analytics**: Free privacy-first page-level visits, referrers, approximate geography, popular pages. Optional custom event tracking for project opens, GitHub, résumé, video clicks, form success only after tool and privacy review. Never claim anonymous visitor real identities. Only voluntarily submitted contact data is identifiable; keep separate from analytics. Private provider dashboard, least privilege, privacy notice, retention policy.
**FR-08 SEO**: per-page title/description, canonical based on configurable `SITE_URL`, Open Graph, sitemap, robots, noindex drafts/previews where controllable, structured data without private claims. No canonical links to unregistered domain until configured.
**FR-09 Accessibility**: WCAG 2.2 AA target; semantic landmarks; contrast >=4.5:1 normal text; focus-visible; alt text; captions/transcripts for videos; reduced motion; no motion-only information.
**FR-10 Performance**: Lighthouse target >=90 performance/accessibility/SEO on representative mobile test, LCP <=2.5s, CLS <=0.1, INP <=200ms where measured; optimize images, lazy-load below-fold, defer YouTube iframe.
**FR-11 Security**: HTTPS, secure headers where host supports them, no credentials in repo, dependency auditing, form input validation, private content outside public deployment, admin MFA, least privilege. Site is not an access-control mechanism for files merely hidden in navigation.
**FR-12 Content governance**: Draft/pending/approved/published workflow; parent reviews sensitive images, contact changes and major claims; Sreshtav may update approved technical material; preview branch before production; rollback via Git.

## 7. Architecture decision
Preferred: Astro static-first + TypeScript + Tailwind CSS, minimal JS islands, GitHub source control, Markdown content collections. Deploy the MVP to GitHub Pages using the `sreshtav-0.github.io` user-site repository and GitHub Actions. Cloudflare hosting is out of MVP scope; preserve static-site portability for later. No database, user accounts, CMS, or bespoke protected-file service for MVP. External secure sharing for private documents. Use provider-agnostic site configuration and environment/config values for `SITE_URL`, `BASE_PATH`, `PUBLIC_ANALYTICS_TOKEN`, form endpoint. No hardcoded domain in content or links. Keep URL path helpers and asset URL helpers centralized. If GitHub Pages project URL is used, set Astro `base` to repo path and ensure all links/assets use base-aware helpers; if GitHub user site or custom domain, base is `/`. Use an environment-specific build configuration. Configure canonical domain only after registration/selection.

### Domain scenarios
1. `sreshtav.me`: future custom-domain preference, NOT registered/availability unconfirmed. Site remains fully buildable before purchase. On registration: set SITE_URL, DNS, HTTPS, redirects and analytics host.
2. `sreshtavg.com`: no code/content redesign; same configuration changes. Availability unverified.
3. GitHub Pages (SELECTED MVP): user-site repository `sreshtav-0.github.io` and public URL `https://sreshtav-0.github.io/` (subject to account/repository confirmation). Alternative project site uses `https://USERNAME.github.io/REPO/`. Repo-path hosting affects asset paths, internal links, canonical URLs, sitemap and social previews. GitHub Pages is static; contact form must use a third-party service or separate serverless endpoint. It supports custom domains, so a later domain can still use GitHub hosting.
When migrating after public launch: use 301 redirects if old host supports them, update canonical, sitemap, analytics, form allowlists, social metadata, and test links; GitHub project URL may not provide arbitrary server-side redirect controls, so plan migration before distributing widely.

## 8. Suggested repository structure
`src/pages/`, `src/layouts/`, `src/components/{navigation,hero,project,impact,contact,media}/`, `src/content/{projects,impact,achievements,journal}/`, `src/styles/`, `src/lib/{site-config,urls,analytics}/`, `public/{images,icons,resume.pdf}/`, `tests/`, `docs/`, `.github/workflows/`. Keep `docs/PRD.md`, `docs/DESIGN_SYSTEM.md`, `docs/CONTENT_REVIEW.md` (without sensitive raw source). Use `.env.example` without secrets. Exclude `private/`, raw resumes, evidence, keys from repo and deploy.

## 9. Cursor execution playbook — exact sequence
For each prompt below, paste the text into Cursor Agent mode with `docs/PRD.md` and `docs/DESIGN_SYSTEM.md` attached or referenced. After each step, review diff and run build before proceeding. Do NOT paste the raw master context into Cursor's public project.

**Prompt 1 — Project foundation:**
> Read docs/PRD.md and docs/DESIGN_SYSTEM.md. Scaffold an Astro static-output TypeScript and Tailwind project for GitHub Pages user-site repository `sreshtav-0.github.io`. Use current stable supported packages, no unnecessary React/backend. Create typed site config with SITE_URL and BASE_PATH, centralized base-aware URL helpers, semantic layout, lint/typecheck/build scripts, and a clear README. Do not create fictional biography or achievements. Show files changed and run the build.

**Prompt 2 — Design tokens and shell:**
> Implement the approved hybrid academic/technology design system exactly as DESIGN_SYSTEM.md specifies. Create typography, colors, spacing, light/dark tokens, buttons, cards, nav, footer, mobile menu, focus states and reduced-motion behavior. Use neutral approved-content placeholders only in development, not production. Verify responsive widths 320, 375, 768, 1024, 1440.

**Prompt 3 — Content collections and publishing gate:**
> Implement validated Astro content collections for projects, impact, achievements, journal. Add `approved` and `status` fields, build-time filtering and tests ensuring unapproved entries never appear in generated pages, navigation, search, sitemap or structured data. Populate one synthetic DEVELOPMENT-ONLY fixture and keep it out of production.

**Prompt 4 — Home and About:**
> Build Home and About using approved design, with sections identity, motivations, community impact, featured work, understated credentials, beyond classroom and opportunity CTA. Keep copy in clearly marked content files for Sreshtav to review. Do not assert unverifiable claims. Use a neutral portrait placeholder until an approved real image is supplied.

**Prompt 5 — Projects and case study:**
> Implement project index, optional filters, project detail route and three-layer case study. Add GitHub/demo/video links and a click-to-load YouTube thumbnail component with privacy-aware embed. Make missing media graceful. Do not claim results from the resume without evidence approval. Test URL and empty states.

**Prompt 6 — Impact, Achievements, Beyond and Journal:**
> Build Impact, Achievements and Beyond pages from approved collection entries. Journal route exists only if approved entries exist; otherwise omit from public navigation and sitemap. Do not expose excluded family-background topics or private content in metadata or generated files.

**Prompt 7 — Contact, résumé, analytics on static hosting:**
> Build an accessible contact form with validated fields, inquiry categories, clear success/error states, and a third-party static-site form endpoint (recommend Formspree for evaluation; verify production suitability, limits, spam features and account setup before use). Do not implement server-only APIs inside GitHub Pages. Do not store provider secrets in frontend. Integrate Cloudflare Web Analytics beacon for privacy-first page views if approved, regardless of hosting provider; custom event tracking is P1 and must not send PII. Provide `/privacy/` and a stable privacy-reviewed `/resume.pdf` link only when an approved asset exists. Document external provider account steps, domain allowlists, and end-to-end manual tests.

**Prompt 8 — GitHub Pages deployment (selected):**
> Set up production deployment ONLY to GitHub Pages user site `sreshtav-0.github.io` with Astro static output and official `withastro/action` GitHub Actions workflow, using the current supported versions. Set SITE_URL to `https://sreshtav-0.github.io` and BASE_PATH to `/` for this user-site repository. Add `.github/workflows/deploy.yml` with minimal permissions (`contents: read`, `pages: write`, `id-token: write`), checkout, build, deploy steps. Document enabling Settings → Pages → GitHub Actions, repository permissions, how to inspect deployment logs, and rollback. Verify deep links, assets, sitemap, canonical URLs, 404, and HTTPS. Do not deploy without approval. Keep an optional documented future configuration for a project-site subpath or custom domain, but do not build a second hosting pipeline. Do not assume `sreshtav.me` is registered.

**Prompt 9 — QA and hardening:**
> Audit against every P0 requirement in PRD.md. Run typecheck, build, accessibility, mobile, broken-link, privacy-leak and basic performance tests. Inspect dist for unapproved content, excluded phrases, private files, phone numbers and secrets. Produce a concise issues list by severity; fix blockers; do not deploy automatically.

**Prompt 10 — Content approval and production preparation:**
> Read only parent-approved public content and approved assets. Replace development placeholders. Validate external URLs and approved resume. Generate release notes and a manual approval checklist. Do not deploy without explicit parent/Sreshtav sign-off.

### Cursor operating rules
Never ask Cursor to 'build the entire website' in one prompt. Commit after each passing stage. Do not let Cursor silently choose a CMS, paid service, authentication, or analytics tracker. Ask it to list assumptions and unresolved dependencies. Manual browser checks remain mandatory. Domain registration is a separate administrative action; never enter registrar passwords or tokens into chat prompts.

## 10. Ownership, cost and dependencies
Sreshtav: primary developer and approved technical updates. Parent: billing/recovery, sensitive content and significant claim approval. Both: architecture and production signoff. Target operating cost <=$150/year, flexible if justified. GitHub Pages hosting can be $0 for eligible public site; Cloudflare static hosting has free usage tiers; custom domain registration/renewal extra; form provider free tiers have limits and may not be intended for production. Confirm pricing at purchase. Avoid paying for email mailbox, CMS or database initially. Critical external dependencies: GitHub repository and Pages permissions (required); custom domain purchase (optional for initial launch), approved portrait, public redacted resume, project repo/README audit, evidence register, contact form provider/account, analytics account, approved media.

## 11. Definition of done for public MVP
All P0 routes work; no public placeholder or unverified claim; consented imagery only; no private content in built output; form tested end-to-end; analytics pages verified; résumé privacy-reviewed; HTTPS and canonical URL correct for chosen host; mobile navigation and keyboard functional; performance/accessibility tested; Git history and repo reviewed for secrets/private data; Sreshtav and parent approve release. If private-sharing or analytics enhancements are not safe, defer them rather than delaying secure public basics.

## 12. References and assumptions
Source documents are private user-supplied materials, not publication-ready evidence. Product design based on approved Concept C refined with Concept B warmth. Launch date is target, not guarantee. Hosting and domain remain configurable. Current official technical guidance: Astro GitHub Pages docs, GitHub Pages custom-domain/HTTPS docs, Cloudflare Web Analytics docs and the selected external form provider docs. See companion design system.

## 13. GitHub Pages setup — operator checklist
1. Verify GitHub account handle is `sreshtav-0` and that `sreshtav-0.github.io` repository is available under that account. If not, update all site configuration to the actual handle.
2. Create repository `sreshtav-0.github.io` (public on GitHub Free for Pages). Do NOT commit private knowledge-base files, raw résumé, private photos or evidence.
3. Clone repository locally; create `docs/PRD.md` and `docs/DESIGN_SYSTEM.md` from the two supplied deliverables.
4. Execute Cursor prompts 1–7 sequentially, reviewing diff and build after each.
5. Execute Prompt 8 to add GitHub Actions deployment; in GitHub repository Settings → Pages, choose **GitHub Actions** as source. Push approved changes to `main` and verify Actions workflow and published site.
6. Test URL `https://sreshtav-0.github.io/`, internal routes, refresh/deep-link behavior, HTTPS, robots/sitemap, contact form, analytics and asset paths.
7. Later, after registering `sreshtav.me` or `sreshtavg.com`, verify domain ownership in GitHub, set custom domain in Pages, configure DNS, enable HTTPS, change SITE_URL/canonical/OG/sitemap and external provider allowed domains. Keep `base: /`.
8. If instead using a project repository `sreshtav-portfolio`, set `base: /sreshtav-portfolio/` and use centralized base-aware URL helpers for every internal link and asset; this is NOT the selected initial path.

GitHub Pages is public hosting, even when the underlying repository visibility differs on certain plans. Restricted documents must remain on an authenticated external sharing service with expiring links, not in repository, site output, or public assets.
