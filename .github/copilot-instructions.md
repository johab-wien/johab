# Copilot Instructions

## Repository overview

- This repository is currently a minimal starter project.
- `README.md` is the only tracked file and contains only the project title.
- Do not assume frameworks, build systems, package managers, test runners, or coding conventions that are not present in the repository.

## Working in this repository

- Prefer precise, focused changes that match the user's request.
- Before editing, inspect relevant files and existing repository history or patterns.
- Keep unrelated files, directories, and working-tree changes untouched.
- Preserve ASCII in existing documentation unless Unicode is already established or the user requests it.

## Documentation

- Use Markdown for repository documentation.
- Keep `README.md` accurate, concise, and directly useful.
- Update documentation in the same change whenever behavior or setup instructions change.

## Code changes

- Establish the project structure and available tooling before introducing dependencies or generated files.
- Follow existing conventions once a convention exists.
- Do not add dependencies merely for convenience.
- Keep public behavior backward-compatible unless the user explicitly asks for a breaking change.
- Add the smallest tests needed for behavior changes, using the project's established test framework. If no framework exists, do not invent one without the user's approval.

## Validation

- Run the smallest relevant validation command when a project-specific command is available.
- When no build or test system exists, verify the exact changed files and report the limitation clearly.
- Do not claim that tests pass when no tests or validation commands were run.
