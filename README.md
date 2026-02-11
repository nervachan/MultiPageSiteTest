# MultiPage — Vue 3 Multi-Page Site

A minimal, multi-page website built with **Vue 3**, **Vue Router 4**, **TypeScript**, and **Vite**. The emphasis is on a clean, scalable folder structure rather than elaborate design.

---

## Project Structure

```
src/
├── assets/            # Global CSS and static assets
│   ├── base.css       # CSS reset, variables, dark-mode tokens
│   └── main.css       # App-wide styles imported by main.ts
│
├── components/        # Reusable UI components (shared across pages)
│   ├── AppHeader.vue  # Site-wide navigation header
│   └── AppFooter.vue  # Site-wide footer
│
├── layouts/           # Page layout shells (header + footer + slot)
│   └── DefaultLayout.vue
│
├── pages/             # One component per route / page
│   ├── HomePage.vue   # "/"
│   └── AboutPage.vue  # "/about"
│
├── router/            # Vue Router configuration
│   └── index.ts       # Route definitions
│
├── App.vue            # Root component — renders <RouterView />
└── main.ts            # App entry — creates app, registers router
```

### Why this layout?

| Directory     | Purpose                                                                             |
| ------------- | ----------------------------------------------------------------------------------- |
| `pages/`      | Each file maps 1-to-1 with a route. Easy to find and navigate.                      |
| `layouts/`    | Wraps pages in a consistent shell (header/footer). Swap layouts per page if needed. |
| `components/` | Small, reusable pieces shared by multiple pages or layouts.                         |
| `router/`     | Centralised route definitions. Lazy-imports keep the bundle small.                  |
| `assets/`     | Global styles and static files (images, fonts, etc.).                               |

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 20.19 (or ≥ 22.12)
- **npm** (comes with Node)

### Install & Run

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server (hot-reload at http://localhost:5173)
npm run dev

# 3. Type-check & build for production
npm run build

# 4. Preview the production build locally
npm run preview
```

---

## Adding a New Page

Follow these three steps to keep the project consistent:

### 1. Create the page component

Add a new `.vue` file in `src/pages/`:

### 2. Register the route

Open `src/router/index.ts` and add an entry to the `routes` array:

### 3. Add a nav link (optional)

In `src/components/AppHeader.vue`, add inside the `<nav>`:

That's it. the new page inherits the shared layout, is lazy-loaded, and appears in navigation.

---

## Deployment

The production build outputs static files to `dist/`:

npm run build
