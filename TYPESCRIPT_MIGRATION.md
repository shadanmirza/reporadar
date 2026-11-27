# TypeScript migration checklist

RepoRadar already has TypeScript installed, strict compiler options in `tsconfig.json`, and typed files under `src`. The following 29 JavaScript files remain to be migrated.

For files containing JSX, change the extension from `.jsx` to `.tsx`. For plain JavaScript, change `.js` to `.ts`. Update imports that include explicit `.jsx` extensions after renaming.

## 1. Hooks and shared context

- [ ] `src/hooks/useLocalStorage.js` → `.ts` 👍
- [ ] `src/context/ThemeContext.jsx` → `.tsx` 👍

## 2. Reusable components

- [ ] `src/components/ui/Button.jsx` → `.tsx`
- [ ] `src/components/ui/Card.jsx` → `.tsx`
- [ ] `src/components/ui/Input.jsx` → `.tsx`
- [ ] `src/components/ui/Skeleton.jsx` → `.tsx`
- [ ] `src/components/ErrorBoundary.jsx` → `.tsx`
- [ ] `src/components/SEO.jsx` → `.tsx`
- [ ] `src/components/RepoCard.jsx` → `.tsx`

## 3. Layout and page sections

- [ ] `src/components/layout/AnalyticsSection.jsx` → `.tsx`
- [ ] `src/components/layout/BenefitsSection.jsx` → `.tsx`
- [ ] `src/components/layout/FAQSection.jsx` → `.tsx`
- [ ] `src/components/layout/FeaturesSection.jsx` → `.tsx`
- [ ] `src/components/layout/Footer.jsx` → `.tsx`
- [ ] `src/components/layout/HeroSection.jsx` → `.tsx`
- [ ] `src/components/layout/Layout.jsx` → `.tsx`
- [ ] `src/components/layout/Navbar.jsx` → `.tsx`
- [ ] `src/components/layout/PagesNavbar.jsx` → `.tsx`
- [ ] `src/pages/Compare.jsx` → `.tsx`
- [ ] `src/pages/Home.jsx` → `.tsx`
- [ ] `src/pages/NotFound.jsx` → `.tsx`
- [ ] `src/pages/RepoProfile.jsx` → `.tsx`

## 4. Charts

- [ ] `src/components/charts/CommitActivityChart.jsx` → `.tsx`
- [ ] `src/components/charts/ContributorsChart.jsx` → `.tsx`
- [ ] `src/components/charts/LanguageChart.jsx` → `.tsx`

## 5. App entry and service worker registration

- [ ] `src/App.jsx` → `.tsx`
- [ ] `src/main.jsx` → `.tsx`
- [ ] `src/registerSW.js` → `.ts`

## 6. Tooling config

- [ ] `vite.config.js` → `vite.config.ts`
- [ ] Update `package.json` imports/scripts as needed and add a `typecheck` script (for example, `tsc --noEmit`).
- [ ] Ensure `tsconfig.json` checks the Vite config too, or add a separate config for it; its current `include` only covers `src`.

## Existing TypeScript files

These are already TypeScript and do not need conversion: `src/utils/chartHelpers.ts`, `src/types/github.ts`, `src/services/githubApi.ts`, `src/hooks/useRepository.ts`, `src/hooks/useGitHubData.ts`, `src/hooks/useDebounce.ts`, `src/components/ui/SearchBar.tsx`, `src/components/ui/Badge.tsx`, and `src/vite-env.d.ts`.

With `strict: true`, expect to add explicit prop types, context value types, event types, and safe types for API/JSON data as each file is migrated.
