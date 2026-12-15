# Architecture

## Current site

The portfolio is a static website served from the repository root by GitHub Pages. Pages are `index.html`, `resume.html`, `digital-business-suite.html`, `advertising-platform-development.html`, and `advertising-stack-modernization.html`; they share `style.css`. Local assets include `headshot.jpg`. The README documents preview with Python's built-in HTTP server.

There is no application build pipeline or dependency requirement. Keep pages deployable as static files and preserve current page paths, homepage anchors, and cross-page navigation.

## Sprint 1 direction

- Continue with semantic HTML and the shared stylesheet; do not introduce a framework or paid dependency.
- Keep the existing dark visual identity while improving small-screen layout, keyboard access, and print behavior.
- Keep professional experience as the main homepage proof; give project evidence its own case-study pages.
- Use the homepage `.project-grid` / `.project-card` pattern for project summaries; label planned case studies and do not create dead links.
- Use a consistent case-study outline: business challenge, role and responsibilities, approach and execution, competencies, and deliverables/supported outcomes. Use only supplied or verified evidence, omit confidential details, and do not imply unprovided results.
- Digital Business Suite v0.3.0 represents the workflow as ordered semantic steps: Streamlit instructions, local/mock provider architecture, structured plan and validation, required human approval, then local rendering/export.
- Keep project documentation under `docs/`. Future project pages should follow a documented naming and navigation convention without disrupting existing URLs.

Phase 1 adds a skip link to the main content, page-specific metadata, and existing professional contact links on the resume. Existing homepage anchor IDs and page paths are retained.

The two professional case studies use the shared article styling, page-specific metadata, skip navigation, and links back to the homepage project section. They avoid unsupported outcome claims and omit proprietary implementation details while retaining concise confidentiality notes.

The Digital Business Suite case study uses a compact release summary and project-ownership section. The resume print rules favor natural pagination and avoid keeping whole role blocks together. The owner reports manual browser print pagination passed.

## External services and AI

Do not add external AI provider calls. Digital Business Suite v0.3.0 describes local and mock provider paths; live AI provider integration remains disabled. No external runtime service is required for the portfolio.

## Publication boundary

GitHub Pages publication is a human-approved release action. Validate the static pages locally before requesting approval; do not treat a successful local preview as publication approval.
