# teamv02.com

Projects/accelerator identity site. Apps launch here first and may graduate to their own domains. Currently hosted on GitHub Pages (CNAME teamv02.com); migration to Render planned (job #1 for the tv-sites profile) to unify with teamvagner.com.

- Repo: `tv-jasonvagner/tv-jasonvagner.github.io` (GitHub account: jason@teamvagner.com)
- Hosting: GitHub Pages (CNAME teamv02.com) → target: Render (Astro or static)
- Content: static HTML (`index.html`)

## Conventions

- CNAME file sets custom domain teamv02.com
- GPX Life App Store URLs currently point here (teamv02.com) — keep stable until migration completes
- Migration plan: stand up Render static site, switch DNS, then retire GitHub Pages

## Dev bot notes (tv-sites profile)

- Owned by the `tv-sites` Hermes profile (manages teamvagner.com + teamv02.com as a pair). Conventions live here (auto-loaded), not in memory.
- Validation gate: site must build/serve cleanly; keep GPX Life App Store URLs reachable throughout migration.
- No public publishing of copy changes without review (draft-first for public content).
- Account: commits/pushes under jason@teamvagner.com (tv-jasonvagner).
