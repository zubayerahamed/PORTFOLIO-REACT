# Personal portfolio (owner's personal website, zubayerahamed.com: not a Karbar24 product)

**Shared context (every project of the owner, where each repo lives, current state):** @../../karbar24-hub/HUB.md
This project's hub card is `D:/WorkSpace/karbar24-hub/products/portfolio/PRODUCT.md`: update it when the site changes
in a way worth knowing (`/hub-sync`). The hub's owner-wide rules apply here too (commit / push only when asked, never
deploy or touch DNS without the command, plain-language replies).

## Project
- Single-page portfolio: Vite 7 + React 18 + TypeScript, Tailwind 3, icons only from `lucide-react` (don't add UI kits
  or icon packages unless the owner asks). Started from Bolt's `bolt-vite-react-ts` template (`.bolt/`).
- **Content lives in `src/data/portfolio.ts`** (profile, services, skills, experience, projects, certifications,
  gallery). Change text there, not inside components. Sections are in `src/components/` (Hero, About, Services,
  Skills, Experience, Flagship, Projects, Certifications, Gallery, Contact, Navigation, Footer); hooks in `src/hooks/`
  (active section, scroll lock, theme); date helpers in `src/lib/dates.ts`.
- Images in `public/` (`certificates/`, `events/`, …).
- `src/lib/supabase.ts` and `supabase/migrations/` are leftovers from an earlier Supabase-backed version: nothing
  imports them and `@supabase/supabase-js` is not installed. Don't wire Supabase back in without the owner's word.
- Design bar: beautiful, production-worthy, not cookie-cutter; keep light / dark themes working.

## Commands
```bash
npm run dev        # dev server (Vite)
npm run build      # production build → dist/ (git-ignored)
npm run preview    # preview the build
npm run lint       # eslint
npm run typecheck  # tsc --noEmit
```
Run `npm run lint` and `npm run typecheck` before calling a change done.
