# Copilot Instructions

## Repository overview

- This workspace currently contains a single Create React App project in `client/`.
- The application source is JavaScript and React 19; it does not currently use TypeScript.
- Use `npm` and the existing `package-lock.json` for dependency and script operations.
- The repository is at an early scaffold stage. Do not assume that a backend, API, routing library, state-management library, or design system already exists.

## Work from the client directory

Run all project commands from `client/` unless the task explicitly concerns repository configuration outside that directory.

```powershell
cd client
npm start
npm test -- --watchAll=false
npm run build
```

- `npm start` runs the Create React App development server.
- `npm test -- --watchAll=false` runs the Jest test suite once.
- `npm run build` creates a production build in `client/build/`.
- Do not run `npm run eject`; ejecting is irreversible and should require a separate explicit user decision.

## Source layout

- `client/src/index.js` is the browser entry point and mounts `<App />` with `React.StrictMode`.
- `client/src/App.js` is the top-level React component.
- Component styling currently lives in `App.css`, while global styles live in `index.css`.
- `client/src/setupTests.js` registers the Jest DOM matchers.
- `client/src/App.test.js` contains the existing React Testing Library test.
- `client/src/reportWebVitals.js` contains the optional web-vitals helper.
- `client/public/` contains static HTML, manifest, icons, robots configuration, and other browser assets.

## Implementation conventions

- Preserve the existing Create React App structure unless the user explicitly requests a migration or architectural change.
- Use small, focused function components and the existing ES module syntax.
- Prefer React hooks for local state and side effects.
- Keep application behavior in components or extracted modules that have a clear responsibility; do not add an unnecessary framework or abstraction for small changes.
- Co-locate styles with the relevant component area, following `App.css` for component styles and `index.css` for global styles.
- Use semantic HTML and accessible labels, names, roles, and keyboard interactions.
- Preserve responsive behavior and respect `prefers-reduced-motion` where animations are involved.
- Do not add external packages unless the task requires one; if a dependency is needed, update `package.json` and `package-lock.json` through npm rather than hand-editing them.

## Testing expectations

- Use React Testing Library for component behavior tests and `jest-dom` matchers for DOM assertions.
- Test behavior from the user's perspective: accessible text, roles, form interactions, and rendered outcomes.
- Add or update focused tests for behavior changed by a code modification.
- For small changes, run the smallest relevant test command first, then run the full suite and build when the change may affect the application broadly.
- Do not mock application behavior merely to make a snapshot or implementation assertion pass.

## Change discipline

- Make surgical changes and preserve existing behavior unless the request intentionally changes it.
- Read the relevant source and test files before editing.
- Update directly related documentation and test coverage.
- Do not modify generated dependencies, `client/build/`, or `client/node_modules/` unless explicitly requested.
- Do not remove the Create React App boilerplate files solely for cleanup when they are still usable.
- When requirements are ambiguous, prefer an explicit implementation aligned with the existing scaffold and surface the assumption in the final summary.
