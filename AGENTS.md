# AGENTS.md

## Environment setup

- Node/npm are NOT on the default `PATH`. Source nvm before any npm/npx command:

  ```sh
  export NVM_DIR="$HOME/.nvm" && . "$NVM_DIR/nvm.sh"
  ```

## Stack

- Next.js App Router (`app/`), TypeScript, React.
- ESLint (`eslint-config-next` flat config) and Prettier.

## Commands

```sh
npm run dev     # dev server
npm run build   # production build (also runs the TS typecheck)
npm run start   # serve the production build
npm run lint    # lint with ESLint
npm run format  # format with Prettier
```

## Lint & formatting

- ESLint is configured via `eslint.config.mjs` (flat config) using `eslint-config-next/core-web-vitals` + `eslint-config-next/typescript`, with `eslint-config-prettier` to disable formatting conflicts.
- Prettier is configured via `.prettierrc.json`; ignored paths are listed in `.prettierignore` (includes `.agents/`, `.next/`, generated artifacts).
- Run `npm run lint` before finishing a task; run `npm run format` to format, and never hand-edit formatting that Prettier manages.

## Gotchas

- `next build`/`next dev` auto-edit `tsconfig.json` (e.g. set `jsx` to `react-jsx`, add `.next/dev/types/**/*.ts` to `include`) and generate `next-env.d.ts`. Do not hand-edit these; changes are expected after a build.
- `next-env.d.ts` and `.next/` are generated artifacts — never edit, never commit.
