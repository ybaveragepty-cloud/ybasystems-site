# Repository Guidelines

## Project Structure & Module Organization
This repository is currently initialized but has no committed files yet. Use the structure below as the standard when adding code:
- `src/` - application source (pages, components, utilities).
- `public/` - static assets (images, icons, downloadable files).
- `tests/` - automated tests mirroring `src/` paths.
- `docs/` - design notes, architecture decisions, and contributor docs.

Example:
`src/components/NavBar.tsx` should have a matching test at `tests/components/NavBar.test.tsx`.

## Build, Test, and Development Commands
Prefer npm scripts and keep them defined in `package.json`:
- `npm install` - install dependencies.
- `npm run dev` - start local development server.
- `npm run build` - create production build artifacts.
- `npm test` - run the test suite.
- `npm run lint` - run static analysis checks.
- `npm run format` - apply code formatting.

If a script is introduced, document it in `README.md` and keep script names consistent with the list above.

## Coding Style & Naming Conventions
- Use 2-space indentation for JavaScript/TypeScript, JSON, and Markdown.
- Use `camelCase` for variables/functions, `PascalCase` for components/classes, and `kebab-case` for file and directory names unless framework conventions require otherwise.
- Keep modules focused; avoid files that mix UI, business logic, and data access.
- Use Prettier + ESLint (or equivalent) and run lint/format before committing.

## Testing Guidelines
- Place unit tests under `tests/` with filenames ending in `.test.ts` or `.test.tsx`.
- Add tests for new logic and regression tests for bug fixes.
- Target meaningful coverage on critical paths (routing, forms, API calls), not only line-count metrics.

## Commit & Pull Request Guidelines
This repo has no commit history yet, so adopt Conventional Commits from the start:
- `feat: add hero section`
- `fix: handle missing config values`
- `docs: add setup notes`

Pull requests should include:
- a short summary of changes,
- linked issue/ticket (if available),
- test evidence (`npm test` / `npm run lint` output),
- screenshots for UI changes.

## Security & Configuration Tips
- Never commit secrets. Store local values in `.env.local` and commit only `.env.example`.
- Pin and review dependencies regularly.
