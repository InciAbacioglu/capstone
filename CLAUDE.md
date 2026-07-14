# CLAUDE.md

Guidance for AI assistants (Claude Code / Cursor) working in this repository.

## Project

Frontend AI Engineering capstone for the FlyRank AI internship. A single-page
web application built with a modern, type-safe frontend stack.

## Stack

- **React 19** with function components and hooks (no class components)
- **Vite 6** as the dev server and bundler
- **TypeScript 5** in `strict` mode

## Project structure

```
capstone/
├── index.html          # Vite entry HTML
├── src/
│   ├── main.tsx        # React root / bootstrap
│   └── App.tsx         # Root component
├── vite.config.ts
├── tsconfig.json
└── package.json
```

## Conventions

- **Language:** TypeScript only in `src/`. No plain `.js`/`.jsx`.
- **Components:** Function components; one component per file; `PascalCase` filenames.
- **Formatting:** 2-space indentation; double quotes; semicolons.
- **Types:** Prefer explicit types on public APIs; avoid `any`.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) —
  `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.

## Working agreement for AI assistants

- Keep changes small and scoped; match the surrounding style.
- Run `npm run build` to type-check before considering a change done.
- Do not commit `node_modules/`, `dist/`, or `.env` files.
- Ask before adding new dependencies.
