# AGENTS.md

Static portfolio site with no build step. Netlify publishes the `public/` directory directly (see `netlify.toml`).

- `public/index.html` contains all main-page markup, inline CSS and inline JS (theme toggle, menu, project filter, mailto contact form).
- `public/projects/*.html` are self-contained demo projects linked from the portfolio's project cards.
- `public/assets/` holds the resume PDF, the Skill Setu logo, and project screenshots.
- `profile.jpg` / `about.jpg` are intentionally absent; `<img onerror>` falls back to Unsplash placeholders until the owner adds photos.
- The contact form opens the visitor's email client via `mailto:`; it does not submit to a server.

Conventions: keep files dependency-free, edit HTML directly, keep relative asset paths.
