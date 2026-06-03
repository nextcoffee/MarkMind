# AGENTS.md — MarkMind

## What This Is

Chrome extension (Manifest V3) that uses AI to auto-organize bookmarks. Popup-only UI — no full-page app, no routing library. React 19 + TypeScript + Vite + @crxjs/vite-plugin.

## Commands

```bash
npm install
npm run dev        # Vite dev server with HMR (load dist/ as unpacked extension)
npm run build      # tsc && vite build → dist/
npm run lint       # eslint src/ (no typecheck script — build covers it)
```

Build **must** pass `tsc` before Vite bundles. If `npm run build` fails, run `tsc` alone to isolate type errors.

## Architecture

- **Popup entry**: `src/popup.html` → `src/main.tsx` → `src/App.tsx` (400×650px fixed viewport)
- **Background service worker**: `src/background.ts` — handles bulk organize AI calls, keeps itself alive via `chrome.alarms` during long operations
- **AI providers**: `src/services/ai/providers/` — one file per provider (Gemini, OpenAI, Anthropic, OpenRouter, custom). All implement the same interface; new providers add a file there + register in `index.ts`
- **Hooks**: `src/hooks/` — one folder per hook (e.g., `useBulkOrganize/`, `useTheme/`)
- **Components**: `src/components/` — one folder per component, co-located CSS
- **Types**: `src/types/` — domain-separated files (`ai.ts`, `bookmarks.ts`, `organize.ts`, `messaging.ts`, etc.)
- **Config**: `src/config/services.ts` — AI provider definitions with storage keys and endpoints

### Key Data Flow

1. Popup sends `START_ORGANIZE` message → background service worker
2. Background calls `organizeBookmarks()` (in `services/ai/bulkOrganize.ts`) with AI provider
3. AI returns folder plan + assignments → saved to `chrome.storage.local` as `OrganizeSession`
4. Popup polls `GET_ORGANIZE_STATUS` or receives `ORGANIZE_COMPLETE` notification

## Conventions

- **CSS**: All styles use CSS custom properties from `src/styles/index.css`. No hardcoded colors/spacing in component CSS. Design tokens are the single source of truth.
- **Dark mode**: `[data-theme="dark"]` selector on `:root` overrides tokens. No per-component dark-mode logic.
- **ESLint**: `no-explicit-any` is **off** — Chrome API interop requires `any` in places. Unused vars/params prefixed with `_` are allowed.
- **Component structure**: Each component gets its own folder under `src/components/` with co-located CSS file (e.g., `Button/Button.tsx`, `Button/Button.css`).
- **No test framework**: No tests exist. No test runner configured.

## Chrome Extension Quirks

- `@crxjs/vite-plugin` reads `src/manifest.json` and auto-resolves paths — do not manually copy assets to `dist/`
- `public/theme-init.js` runs before React mounts to prevent flash-of-wrong-theme
- API keys stored in `chrome.storage.local`, keyed per provider (defined in `src/config/services.ts`)
- Background service worker is the only place that makes AI API calls (popup would time out)
- `chrome.alarms` keeps the service worker alive during long AI calls (interval ≈ 24s)

## Lint Ignores

`vite.config.ts` and `dist/` are excluded from ESLint. Don't add lint directives to `vite.config.ts`.
