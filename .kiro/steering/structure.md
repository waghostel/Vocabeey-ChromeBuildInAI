# Architecture

## Structure

```
src/
├── background/    # Service worker (message routing, lifecycle)
├── content/       # Content scripts (DOM interaction)
├── offscreen/     # AI processing (heavy computation)
├── ui/            # Learning interface
├── types/         # Centralized TypeScript interfaces
└── utils/         # Single-responsibility modules
```

## Data Flow

```
Content Script → Service Worker → Offscreen → AI APIs
     ↓                ↓               ↓
Storage Manager ← Cache Manager ← Results
```

## Conventions

- Kebab-case file names
- Centralized types in `src/types/index.ts`
- Named exports (no default exports)
- `import type` for type-only imports

## Chrome Extension Rules

- Service worker: No DOM/window access
- Content scripts: Full DOM, limited Chrome APIs
- Use typed message interfaces
- Versioned storage schema with migrations

## Development Flow

1. Define types in `src/types/`
2. Build utilities in `src/utils/`
3. Wire components together
4. Test (unit → integration)
5. Validate with `pnpm validate:extension`
