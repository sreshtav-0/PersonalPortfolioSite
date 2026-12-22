# Sreshtav.me — Design System Specification
Version 1.1 | GitHub Pages MVP | Approved direction: Concept C, Hybrid Academic + Technology, refined with Concept B's warmth and readability.

## 1. Experience goals
Feels like a thoughtful student with serious technical interests, not a corporate startup or trophy wall. Personal and community story lead; technical evidence is immediately accessible. Editorial readability, premium but restrained, warm and authentic. Avoid generic AI art of the student; only approved genuine photos.

## 2. Visual tokens (initial implementation proposal, adjustable after real-asset review)
### Color — light
- canvas `#F8F7F3` warm off-white
- surface `#FFFFFF`
- ink `#14243A` deep navy
- muted text `#475569`
- border `#DCE3E8`
- primary `#125B70` muted teal
- primary hover `#0C4658`
- accent `#2563EB` selective blue
- soft teal `#E7F3F3`
### Color — dark
- canvas `#0D1726`
- surface `#17253A`
- ink `#F5F7FA`
- muted text `#C3D0DC`
- border `#34445A`
- primary `#69C7D2`
- primary hover `#9EDCE3`
- accent `#8AB4FF`
- soft teal `#183B46`
Use semantic CSS variables (`--color-bg`, `--color-surface`, `--color-text`, `--color-muted`, `--color-primary`, `--color-border`) and verify contrast in both themes. Never communicate status by color alone.

## 3. Typography
- Headings: editorial serif such as Georgia fallback or locally hosted licensed serif; avoid external font requests by default.
- Body: system UI sans stack; technical labels: restrained monospace.
- Hero clamp(2.5rem, 5vw, 5rem), line-height 1.08; H1 on interior 2.5–3.5rem; H2 1.8–2.6rem; body 1–1.125rem with line-height 1.6–1.75; captions >=0.875rem.
- Limit long-form content measure to 68–74 characters; strong heading hierarchy; no all-caps paragraphs.

## 4. Layout and spacing
- Container max width 1200px; prose max 760px; side padding 20px mobile, 32px tablet, 48px desktop.
- 8px spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Sections 64–112px vertical desktop; 48–72px mobile.
- Cards radius 16px; buttons 12px; subtle borders/shadows; no glassmorphism overload.
- Desktop hero: 55/45 text/portrait; mobile: stack text and portrait with CTA visible early. Avoid full-screen hero that hides content.

## 5. Components
- SiteHeader: wordmark, six max primary links, resume CTA, accessible mobile disclosure, optional theme switch.
- Hero: small eyebrow 'Student • Builder • Mentor' (only if approved), first-person headline, concise subheading, primary CTA 'Explore My Work', secondary CTA 'About Me', real portrait.
- SectionIntro: eyebrow, heading, one-sentence context.
- ProjectCard: actual screenshot or approved illustrative fallback, title, question/problem, tech tags, status, evidence CTA.
- ImpactStory: authentic photo, contribution, beneficiaries, reflection, verified outcome; never make metric the only content.
- CredentialRow: credential name, issuer, date, verification status (internal only); no inflated badge styling.
- ResearchCaseStudy: sticky mini table of contents on desktop; overview, question, role, method, results, limitations, code/demo/video resources.
- VideoPreview: image, title, accessible play button, iframe only after click; privacy notice.
- OpportunityCTA: warm invitation to discuss mentorship, research, internships, collaboration.
- ContactForm: explicit labels, help/error text, submit state, anti-spam integration, privacy statement.
- Footer: sitemap, social links, contact, copyright, privacy, no sensitive data.

## 6. Interaction rules
- Hover 150–200ms ease-out; card translate max 2–3px; focus ring visible 2–3px; never hide keyboard focus.
- Section reveal only where nonessential and `prefers-reduced-motion` respected; no autoplay video, parallax, 3D or looping heavy background.
- Filter chips update results and announce count to assistive technology; URL query sync optional P1.
- Theme toggle optional P1: honor system preference initially, persist only if privacy decision allows; both themes complete.

## 7. Photography and media
- Real approved portrait for homepage, not generated likeness. Crop 4:5 or 1:1, natural light, no exaggerated cinematic grading.
- Project screenshots: show actual app or research evidence, not fake charts. Preserve readable UI. Prefer WebP/AVIF and responsive `srcset`.
- Impact photos: use only with consent, avoid revealing minors/locations inadvertently; remove EXIF location metadata. Provide meaningful alt text without sensitive personal data.
- YouTube thumbnails use explicit click-to-load; no autoplay.
- No major visual reused across multiple sections; select different genuine assets.

## 8. Page composition
Home: warm portrait-led hero → personal motivation → community and peer impact (early, not buried) → flagship AI case study → other technical work → understated academic proof → beyond classroom → opportunity CTA.
About: narrative, photos, interests, growth, future questions. Projects: strong feature + compact filters/cards. Impact: stories, not just counters. Achievements: clean categorized list. Beyond: human interests. Contact: welcoming and concise. Journal: readable article format.

## 9. Responsive and accessibility
Breakpoints are content-driven: small 320–639, tablet 640–1023, desktop >=1024. Cards 1/2/3 columns as appropriate. Touch targets >=44px. No horizontal scrolling at 320px. Alt text, keyboard controls, skip link, visible focus, semantic headings, reduced motion, WCAG 2.2 AA target, contrast >=4.5:1 for normal text. Test light/dark at each breakpoint.

## 10. Design acceptance checklist
At first viewport visitor can identify Sreshtav, his interests, and an obvious route to work. Community impact is visually prominent. Project pages expose methods and evidence. Text readable without zoom on mobile. No fictional personal portrait or invented data. All images approved. No placeholder visible in production. Lighthouse/accessibility goals as in PRD. Site feels warm and personal, not a corporate pitch deck.

## 11. GitHub Pages design and asset constraints
- The initial deployment is `https://sreshtav-0.github.io/`, a root user-site URL. All navigation and image paths must use shared URL helpers and respect Astro `base` so the same design works at a future custom domain or repository subpath.
- Avoid server-dependent UI or runtime image optimization requiring a backend. Generate responsive static images at build time.
- Keep contact-form presentation independent of the external form provider; loading, error and success states must work with a static-hosted site.
- Use click-to-load YouTube embeds and lightweight, deferred analytics. Do not add heavyweight animations or client-side app frameworks solely for design effects.
- Custom-domain switch changes canonical/meta URLs and perhaps DNS/host configuration, not layout, component styling or content design.
