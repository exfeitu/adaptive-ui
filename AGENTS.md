# Repository maintenance

This repository is the user's shared collection of reusable AI agent skills.

- Put each skill in skills/<skill-name>/SKILL.md. Use lowercase kebab-case names and matching YAML frontmatter name fields; include a concise description of purpose and triggers.
- Keep skills self-contained and portable. Use relative links to optional references, scripts and assets; do not require an unrelated skill unless explicitly documented.
- Add optional client metadata under agents/ only when needed. Avoid empty directories and boilerplate.
- Update the root README skill index and stable raw link when adding a skill. Preserve existing skill paths; do not rename or remove them without explicit user approval.
- Distinguish shared reusable rules from project-specific instructions. Do not add private project files, credentials, personal data or machine-specific paths to this public repository.
- Keep changes reviewable in Git; update the canonical file rather than creating parallel versioned copies. Validate frontmatter, relative links and the README index before committing.
