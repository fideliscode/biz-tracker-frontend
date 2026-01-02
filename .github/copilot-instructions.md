<!-- Copilot / AI agent guidance for biz-tracker-frontend -->
# Copilot instructions — biz-tracker-frontend

Purpose: help AI coding assistants be immediately productive in this Angular frontend.

- Quick start commands
  - Dev server: `npm start` (runs `ng serve`, default port 4200)
  - Build: `npm run build` (uses Angular build; output -> `dist/`)
  - Watch/dev build: `npm run watch`
  - Tests: `npm test` (project uses `ng test` with Vitest)

- Big picture
  - Single-page Angular application. Entry point: `src/main.ts`. See `angular.json` where `architect.build.options.browser` points to `src/main.ts` and `assets.input` includes the `public/` folder.
  - Root component is defined in `src/app/app.ts`. Routing is configured via `src/app/app.routes.ts` and wired in `src/app/app.config.ts` (uses `provideRouter`).
  - Project uses Angular 21+ features (standalone components, `signal()` reactive API). Examples: `src/app/app.ts` uses `imports: [RouterOutlet]` and `signal()`.

- Conventions & patterns to follow
  - Prefer standalone components and the new `ApplicationConfig` providers pattern (see `src/app/app.config.ts`).
  - Templates and styles are external: `.html` and `.css` files live alongside TypeScript components (e.g., `src/app/app.html`, `src/app/app.css`).
  - Static assets are served from the `public/` folder (configured in `angular.json`).
  - Tests run via Angular CLI hooks but the test runner is Vitest (check `devDependencies` in `package.json`).

- Integration points / dependencies
  - Angular core packages (see `package.json`): `@angular/*` @ 21.x and `typescript` ~5.9.
  - No backend code in this repo — typical integration points are external APIs called from services (search for `fetch`/`HttpClient` when adding features).

- Files to inspect when making changes
  - App bootstrap & entry: `src/main.ts`
  - Root component: `src/app/app.ts`
  - Routing: `src/app/app.routes.ts`, `src/app/app.config.ts`
  - Global styles: `src/styles.css` and `src/app/app.css`
  - Build config: `angular.json`, `tsconfig.app.json`, `package.json`

- Small examples (typical edits)
  - Add a route: update `src/app/app.routes.ts` and ensure `provideRouter(routes)` is present in `src/app/app.config.ts`.
  - New standalone component: use `ng generate component my-comp --standalone` or mirror existing `app.ts` pattern for `imports` and external template/style.

- Tests & CI notes
  - Unit tests: run `npm test`. There is no e2e framework wired by default.
  - CI should run `npm ci` then `npm test` and `npm run build`.

- When to ask for clarification
  - If work touches backend integrations, ask which API mock/URL to use.
  - If adding global state beyond `signal()`, confirm whether to add a small service or introduce a state library.

If anything here is unclear or you want more examples (component scaffold, routing example, or test template), tell me which area to expand.
