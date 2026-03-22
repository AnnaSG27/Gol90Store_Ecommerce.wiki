# Contributing Guidelines

Contributions must prioritize clear, auditable documentation for the course deliverables.

## Language and Writing Rules

- Write all new and updated content in English.
- Keep terminology consistent across pages (MVP, seller, customer, administrator, multi-tenant).
- Use concise academic/technical style.
- Do not mix placeholder text (for example: "TBD", "to be attached") in final sections.
- Keep dates in a clear format, for example: `2026-03-21`.

## Markdown Standards

- Use `#` for the page title and `##`/`###` for sections and subsections.
- Prefer short paragraphs and bullet lists for requirements and decisions.
- Use tables only when comparison is needed.
- Keep Mermaid diagrams in fenced blocks with `mermaid`.
- Keep line length readable and avoid unnecessary HTML unless required for images.

## Evidence and Assets

- Every claim based on external information (pricing, competitor features, etc.) should include a source link.
- If images are used, provide meaningful `alt` text.
- Prefer stable assets (tracked files or reliable links) over temporary links.
- If a page depends on external evidence, add a short note describing what the evidence proves.

## Sprint 1 Alignment Checklist

When contributing content related to Sprint 1 instructions, verify:

1. Deliverables are clearly identified and traceable.
2. Business case version changes are documented with rationale.
3. Functional test case design includes: objective, input/preconditions, expected result.
4. Software quality evidence is included:
    - Naming standards applied.
    - Static analysis results or summary.
    - Any agreed extra quality checks.
5. Development progress is documented with concrete evidence (screenshots, links, or commits).
6. Presentation/support material is prepared for both audiences (client and professor) when applicable.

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