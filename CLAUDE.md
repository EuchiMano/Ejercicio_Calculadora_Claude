# Super Calculator

## Project overview
A small, beginner-friendly calculator built with Angular, used as a teaching exercise. All logic and UI live in a single root component. The three student exercises (sign toggle, percent, light/dark theme) described in `requirements.md` are implemented.

## Tech stack
- Angular 19 (standalone components)
- TypeScript 5.7
- Karma + Jasmine for unit tests

## How to run
- Install: `npm install`
- Dev server: `npm start` → http://localhost:4200
- Tests: `npm test`

## Project structure
- `src/app/app.component.ts` — component state and all button-handler logic (digits, operators, clear, sign toggle, percent, theme toggle).
- `src/app/app.component.html` — template with the display and button grid, wired to the component via Angular event/property bindings.
- `src/app/app.component.css` — scoped styles, including the dark (default) and light theme variants.
- `src/app/app.component.spec.ts` — unit tests covering digit entry, arithmetic, clearing, sign toggle, and percent.
- `requirements.md` — the original exercise spec this project was built against.

## Exercises
`requirements.md` originally left three methods empty as student exercises. All three are now implemented:
- `pressToggleSign()` — flips the sign of the displayed number.
- `pressPercent()` — divides the displayed number by 100.
- `toggleTheme()` — switches between dark (default) and light mode, paired with the `.light` CSS rules in `app.component.css`.

## Coding conventions
- `display` is always a `string`; convert to number with `parseFloat`, convert back with `.toString()`.
- Button-handler methods are named `press<Action>()` (e.g. `pressDigit`, `pressOperator`) or `toggle<Thing>()` for the theme toggle.
- Prefer guard clauses/early returns over deep nesting.
- JSDoc comments above each method describe its purpose; section-divider comments (`// ─── Name ───`) separate state, button handlers, and private helpers.
