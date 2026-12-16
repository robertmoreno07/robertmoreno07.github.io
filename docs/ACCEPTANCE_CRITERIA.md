# Acceptance criteria

## Sprint 2 — Career Positioning and Conversion

### Content and structure

- [x] Retain the headline “AdTech & Programmatic Technology Leader” and use the specified hero introduction and supporting paragraph.
- [x] Present the five supplied career highlights: 10+ years in AdTech; $10M+ annual spend managed at Univision; proprietary platform development; advertising-stack modernization and exchange integrations; and independent product development through Digital Business Suite.
- [x] Use one Career Highlights section rather than a duplicate metrics section.
- [x] Order the homepage Hero, Career Highlights, Projects and Case Studies, Core Competencies, Professional Experience, Education, and Contact.
- [x] Keep professional case studies before Digital Business Suite and preserve existing case-study content and links.
- [x] Present education separately from Core Competencies and update navigation order and section anchors.
- [x] Align the resume summary without changing verified career facts.

### Automated local structural validation

- [x] `git diff --check` passes.
- [x] Local structural checks pass for metadata, navigation anchors, internal links, unique IDs, accessibility markup, and CSS integrity.

### Manual QA and publication

- [x] Owner reports all 14 manual browser acceptance tests passed (14/14).
- [x] Owner confirms all five approval items for Sprint 2.
- [x] Publication is approved following final release validation.
- [x] Owner confirms release v1.1.0 was successfully deployed.
- [x] Owner reports all six production smoke tests passed (6/6).
- [x] Sprint 2 status is CLOSED; no outstanding blockers are reported.
- [x] This closeout changes documentation only; production website content and existing release tags are unchanged.
- [x] No additional release tag was created, and no commit or push was performed.

## Sprint 1 release acceptance (historical)

Sprint 1 release acceptance. The owner reports manual browser acceptance passed 8/8 checks on 2026-12-15, including keyboard navigation, focus indicators, responsive layouts, external links, and resume print pagination. Owner factual/confidentiality review and publication approval are complete. Release execution is still pending.

## Positioning and content

- [x] Homepage and resume use the headline “AdTech & Programmatic Technology Leader.”
- [x] Homepage introduction emphasizes advertising technology, product development, technical operations, client success, and cross-functional delivery.
- [x] Homepage presents the six requested competency areas: AdTech & Programmatic; Product & Platform Delivery; Technical Account Management; AI & Business Automation; Data & Measurement; and Operational Leadership.
- [x] Homepage prioritizes professional experience over prototype-development metrics.
- [x] Project summaries place proprietary platform development and advertising stack modernization before Digital Business Suite.
- [x] Resume and homepage use consistent, owner-approved career facts; no employment details, metrics, or accomplishments are invented.
- [x] Proprietary employer information and sensitive personal information are excluded.

## Resume, mobile, and accessibility

- [x] Resume renders at mobile widths and remains readable and useful in browser print/save output.
- [x] Browser print preview confirms the intended two-page resume layout without excessive whitespace or awkward page breaks.
- [x] Existing homepage, resume, case-study, navigation, and section-anchor functionality is preserved.
- [x] Each page has a viewport declaration and a logical heading/landmark structure.
- [x] Keyboard users have a skip-to-content link and visible focus styling.
- [x] Text and controls have adequate contrast, and content remains usable at narrow viewport widths without unintended horizontal scrolling.
- [x] Images have appropriate alternative text; decorative visuals do not obscure meaning for assistive technology.

## SEO and navigation

- [x] Each page has a distinct, descriptive title and summary.
- [x] Social-preview metadata is present and contains no sensitive information.
- [x] Internal page links, homepage anchors, and external link destinations are reviewed.

## Digital Business Suite case study

- [x] Case study identifies the project as v0.3.0.
- [x] It reports 25 automated tests passed and six Windows manual regression tests passed, as owner-verified release facts.
- [x] Release version and test results are visually prominent.
- [x] Project ownership covers product planning, architecture decisions, AI-assisted development, QA, sprint management, and release management.
- [x] It clearly states that live AI provider integration remains disabled.
- [x] Implemented functionality, test evidence, limitations, and planned work are distinguished; no planned capability is presented as shipped.
- [x] The architecture describes local/mock provider paths, structured plans and validation, approval before rendering, and local video export.

## Future case studies and architecture

- [x] Public-safe case-study pages exist for proprietary advertising platform development and advertising-stack modernization, and homepage cards link to them.
- [x] Professional case studies omit metrics-availability disclaimers, minimize repeated content, and retain concise confidentiality statements.
- [x] Owner confirms the Media Tradecraft employer-name formatting and the paused external-user integration statement before publication.
- [x] Each page is approved by the owner before publication.
- [x] Future project pages fit the static GitHub Pages architecture without paid dependencies or breaking existing routes.

## Release controls

- [x] Relevant local checks and content/privacy review are complete; costs and significant decisions are recorded.
- [x] A human explicitly approves publication. No completion of technical checks substitutes for that approval.
