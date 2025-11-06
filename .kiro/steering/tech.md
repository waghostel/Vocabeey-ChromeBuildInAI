# Technology Stack

## Stack

- TypeScript (ES2022, strict mode) + pnpm + Node 18+
- Chrome Extension Manifest V3 with service worker
- Vitest + jsdom for testing
- Oxlint + Prettier for code quality

## Key Commands

```bash
pnpm dev              # Watch mode
pnpm build            # Production build
pnpm test             # Run tests
pnpm lint:fix         # Fix linting issues
```

## AI Integration

- Primary: Chrome Built-in AI (Summarizer, Translator, Rewriter, Language Detector)
- Fallback: Gemini API
- Content: Readability.js → Jina Reader API → DOM parsing

## Workflow Rules

- Answer questions in chat, not markdown files
- Create docs only for system guides (place in `docs/` subdirectories)
- Don't create Kiro Specs unless explicitly requested
