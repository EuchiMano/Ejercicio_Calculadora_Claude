# Super Calculator

A beginner-friendly Angular 19 calculator built for teaching purposes.
See [requirements.md](requirements.md) for the original exercise spec.

---

## Requirements

| Tool | Minimum version |
|------|----------------|
| Node.js | 18.x or 20.x |
| npm | 8+ |

> Angular 19 does **not** support Node 22+ yet. Stick to Node 18 or 20.

---

## Install

```bash
# 1. Go into the project folder
cd super-calculator

# 2. Install dependencies (only needed once)
npm install
```

---

## Run

```bash
npm start
```

Then open your browser at **http://localhost:4200**

The page reloads automatically every time you save a file.

---

## Project structure

```
src/
└── app/
    ├── app.component.ts    ← component logic (TypeScript)
    ├── app.component.html  ← template (HTML + Angular bindings)
    └── app.component.css   ← styles scoped to this component
```

---

## ✅ Exercises resolved

All three student exercises from `requirements.md` are implemented:

- **Exercise 1** — `pressToggleSign()`: the `+/-` button flips the sign of the displayed number.
- **Exercise 2** — `pressPercent()`: the `%` button divides the displayed number by 100.
- **Exercise 3** — `toggleTheme()`: the 🌙/☀️ button switches between dark (default) and light mode.

All related unit tests (`app.component.spec.ts`) are also implemented — run them with:

```bash
npm test
```

### Extra fixes made along the way

- **Missing test dependencies:** `karma`, `karma-jasmine`, `karma-chrome-launcher`, `karma-jasmine-html-reporter` and `karma-coverage` were required by `karma.conf.js` but were missing from `package.json`, so `npm test` couldn't run. They were added as devDependencies.
- **Light mode not fully applying:** `[class.light]` was only bound to the `.calculator` div, so the `:host.light` page background never activated, and the display text kept its dark-mode color even on a light background. Fixed by binding the `light` class to the component host as well and adding a text-color override for `.display__value` in light mode.

---

## Build for production

```bash
npm run build
```

Output goes to the `dist/` folder.
