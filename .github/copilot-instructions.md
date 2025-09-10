# Copilot Instructions for Ders Dostum

## Project Overview
- This is a Next.js project using React and Tailwind CSS. The main app code is in `src/`.
- The project structure includes:
  - `src/App.js`: Main React entry point (may be legacy, check `src/app/page.jsx` for Next.js routing).
  - `src/app/`: Next.js app directory with `layout.jsx`, `page.jsx`, and global styles.
  - `public/images/`: Static assets.
  - `styles.css`, `globals.css`: CSS files for Tailwind and global styles.

## Architecture & Patterns
- Uses Next.js app directory structure (`src/app/`).
- Styling is handled via Tailwind CSS (`tailwind.config.js`, `postcss.config.js`).
- Images and static assets are served from `public/images/`.
- State management is local React state (see README for flashcard example).
- Conditional rendering and class application are common (see README flashcard logic).

## Developer Workflows
- **Start Dev Server:**
  ```bash
  npm run dev
  ```
- **Build for Production:**
  ```bash
  npm run build
  ```
- **No explicit test setup found.** Add tests in `src/` and configure as needed.
- **Debugging:** Use browser devtools and React/Next.js error overlays.

## Conventions & Patterns
- Use boolean state for UI toggles (e.g., flashcard flip logic).
- Use Tailwind utility classes for styling; global styles in `globals.css`.
- Page components go in `src/app/page.jsx` and layouts in `src/app/layout.jsx`.
- Static assets go in `public/images/`.

## Integration Points
- No external API/service integrations found in the scanned files.
- All dependencies managed via `package.json`.

## Key Files & Directories
- `src/app/`: Next.js app structure (pages, layouts, global styles).
- `src/App.js`: Main React entry (may be legacy).
- `public/images/`: Static assets.
- `tailwind.config.js`, `postcss.config.js`: Tailwind setup.
- `README.md`: Contains example UI logic and onboarding hints.

## Example: Flashcard Flip Logic
- Use a boolean state to track flipped/unflipped.
- Use an onClick handler to toggle state.
- Conditionally apply the `flipped` class based on state.

---

**If any conventions or workflows are unclear or missing, please provide feedback so this guide can be improved.**
