# Project rules

- Keep the existing TanStack Start file routes and Tailwind v4 stylesheet; this imported project is not a Classic React Router app.
- Reference edited portrait media through Lovable Assets JSON pointers to avoid storing binaries in the repository.
- Keep the hero portrait anchored to the section's bottom and right edges with separate mobile sizing, so the tabletop remains its natural base without covering the text.
- Keep the root document shell responsible for the stylesheet link and hydration scripts, and guard browser globals in router creation so server rendering can load the page.
