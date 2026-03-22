# Contributing Guidelines

Contributions must prioritize clear, auditable documentation for the course deliverables.

## Language and Writing Rules

- Write all new and updated content in English.
- Keep terminology consistent across pages (MVP, seller, customer, administrator, multi-tenant).
- Use concise academic/technical style.
- Do not mix placeholder text (for example: "TBD", "to be attached") in final sections.
- Keep dates in a clear format, for example: `dd/mm/year`.

## Markdown Standards

- Use `#` for the page title and `##`/`###` for sections and subsections.
- Prefer short paragraphs and bullet lists for requirements and decisions.
- Use tables only when comparison is needed.
- Keep Mermaid diagrams in fenced blocks with `mermaid`.
- Keep line length readable and avoid unnecessary HTML unless required for images.

## Git Strategy: GitHub Flow

**Justification:** We have adopted GitHub Flow for the Gol90Store project. This strategy is chosen for its simplicity and alignment with continuous integration practices. Since the team is focused on rapid iterations for Sprint 1, GitHub Flow allows us to maintain a stable `main` branch while ensuring all features and documentation updates are reviewed through Pull Requests before integration.

### Workflow Overview
1. **Branching:** All new work (features, docs, or fixes) begins in a dedicated branch created from `main`.
2. **Commits:** Regular commits are made to the branch with descriptive messages.
3. **Pull Request:** Once the task is complete, a PR is opened to merge into `main`.
4. **Review:** At least one peer review and a "green" status from automated checks (if applicable) are required.
5. **Merge:** After approval, the branch is merged into `main` and deleted.

## Branch Naming Convention

Use lowercase branch names:
<type>/<short-description>

Optional with issue/task number:
<type>/<id>-<short-description>

Examples:

- `docs/update-section-2-requirements`
- `docs/34-add-sprint1-traceability-table`
- `chore/fix-broken-image-links`

Recommended branch types:

- `docs` for wiki/documentation changes
- `chore` for maintenance updates
- `fix` for correcting incorrect content or broken links
- `feat` for new functional features

## Commit Message Convention

Use Conventional Commits:
<type>(<scope>): <short description>

Examples:

- `docs(section-1): clarify mvp scope and objectives`
- `fix(mockups): replace outdated figma prototype link`
- `chore(home): add navigation links to all wiki pages`

Common types for this repo:

- `docs`
- `fix`
- `chore`
- `feat`

## Pull Request Expectations

Each PR should include:

1. Summary of what changed.
2. Why the change was needed.
3. Pages affected.
4. Evidence links/screenshots (if applicable).
5. Sprint traceability note (if applicable).

Before requesting review, confirm:

- Links work.
- Headings are consistent.
- Content is in English.
- New pages are linked from `Home.md`.