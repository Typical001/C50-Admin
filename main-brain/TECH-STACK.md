# Tech stack — Admin CMS

## Release checkpoint — November 19, 2026

Production batch checkout uses the Render setting `GOOGLE_PLAY_BILLING_ENABLED`. The mobile EAS profile produces the Play artifact. Operational references cover [batch mapping and purchase verification](../../C50-Project/docs/google-play-billing.md) and [Android release evidence](../../c50-mobile/main-brain/CURRENT-STATE.md).

Initial consolidation on 2026-11-09. Local source/configuration reviewed; historical test and hosted observations are dated below. This documentation pass did not rerun application tests or inspect live services.

Source: [package.json](../package.json), [package-lock.json](../package-lock.json), [.env.example](../.env.example). Values below are declared manifest ranges, not a claim that every package is used or that every installed version matches. Use the lockfile for reproducible resolution.

## Declared dependencies

| Package | Manifest range |
| --- | --- |
| @supabase/supabase-js | ^2.110.3 |
| @tailwindcss/vite | ^4.3.2 |
| lucide-react | ^1.24.0 |
| react | ^19.2.7 |
| react-dom | ^19.2.7 |
| react-hot-toast | ^2.6.0 |
| react-icons | ^5.7.0 |
| react-router-dom | ^7.18.1 |
| tailwindcss | ^4.3.2 |

## Declared development dependencies

| Package | Manifest range |
| --- | --- |
| @types/node | ^24.13.2 |
| @types/react | ^19.2.17 |
| @types/react-dom | ^19.2.3 |
| @vitejs/plugin-react | ^6.0.3 |
| oxlint | ^1.71.0 |
| typescript | ~6.0.2 |
| vite | ^8.1.1 |

## Commands

Run in this app directory after installing dependencies with `npm ci`.

| Script | Actual command |
| --- | --- |
| npm run dev | vite |
| npm run build | tsc -b && vite build |
| npm run lint | oxlint |
| npm run preview | vite preview |

## Configuration

Browser variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`. Administrator authority comes from authenticated identity/profile and database policies, never a bundled server secret.

Keep real values in ignored local environment files or the deployment platform. All VITE_/EXPO_PUBLIC_ values are client-visible; no backend secrets belong there. Package installation is not evidence of a configured product feature. See [workflows](WORKFLOWS.md) for release commands and checks.


## Premium Notes additions — 2026-11-18

No new application dependency. Uses existing React/React Native, Express and Supabase clients. Web `npm run test:premium-notes` runs focused tests; deployment `test:payments` includes them. Browser fixture validation uses a separate temporary Playwright installation, not a runtime dependency. EAS production explicitly configures EXPO_PUBLIC_SUPABASE_URL and EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY (public client configuration; values omitted).
