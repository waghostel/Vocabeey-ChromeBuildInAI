# Development Guide

Complete guide for developing and contributing to Vocabeey.

## Quick Start

```bash
# Install dependencies
pnpm install

# Setup git hooks
pnpm prepare

# Start development (watch mode)
pnpm dev

# Build for production
pnpm build
```

See [Quick Start Guide](./quick-start.md) for detailed setup instructions.

## Development Workflow

### Daily Commands

```bash
# Development
pnpm dev              # Watch mode with auto-rebuild
pnpm build            # Production build

# Testing
pnpm test             # Run all tests
pnpm test:coverage    # With coverage report

# Code Quality
pnpm lint             # Check code quality
pnpm format           # Format code
```

### Development Cycle

1. Make changes in `src/`
2. `pnpm dev` auto-rebuilds
3. Reload extension in Chrome
4. Test changes
5. Run `pnpm test`
6. Commit (hooks run automatically)

## Project Structure

```
src/
├── background/       # Service worker (message routing)
├── content/         # Content scripts (page extraction)
├── offscreen/       # AI processing (heavy computations)
├── ui/              # User interface components
├── types/           # TypeScript definitions
└── utils/           # Shared utilities

tests/               # Test files (740+ tests)
docs/                # Documentation
scripts/             # Build scripts
```

## Code Quality

### Linting & Formatting

```bash
pnpm lint             # ESLint + Oxlint
pnpm lint:fix         # Auto-fix issues
pnpm format           # Prettier formatting
```

### Pre-commit Hooks

Husky automatically runs before each commit:

- Linting
- Formatting
- Type checking
- Tests

### TypeScript

Strict mode enabled. Run type checking:

```bash
pnpm type-check
```

## Testing

### Running Tests

```bash
pnpm test             # All tests
pnpm test:watch       # Watch mode
pnpm test:coverage    # Coverage report
pnpm test:ui          # UI mode
```

### Test Structure

- **Unit tests**: Individual functions/modules
- **Integration tests**: Component interactions
- **E2E tests**: Full workflows

See [Testing Guide](../testing/README.md) for details.

## Debugging

### Chrome DevTools

**Service Worker:**

- `chrome://extensions/` → Click "service worker"

**Content Scripts:**

- Open page → F12 → Console tab

**Offscreen Documents:**

- `chrome://extensions/` → Find offscreen → "inspect"

### Debug Logging

```typescript
import { debugLog } from '@/utils/debug-console';
debugLog('Feature', 'Message', { data });
```

See [Debugging Best Practices](./DEBUGGING_BEST_PRACTICES.md) and [Troubleshooting Guide](./TROUBLESHOOTING_GUIDE.md).

## Contributing

### Workflow

1. Fork the repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Make changes and test
4. Commit: `git commit -m "feat: add feature"`
5. Push: `git push origin feature/my-feature`
6. Submit pull request

### Commit Messages

Follow conventional commits:

```
feat: add new feature
fix: resolve bug
docs: update documentation
test: add tests
refactor: improve code
style: format code
chore: update dependencies
```

### Pull Request Guidelines

- Clear description of changes
- Link related issues
- Include tests
- Update documentation
- Pass all CI checks

## Additional Resources

- **[Quick Start](./quick-start.md)** - Get running in 5 minutes
- **[Setup Guide](./setup.md)** - Detailed installation
- **[Chrome Dev Workflow](./chrome-dev-workflow.md)** - Extension development
- **[Debugging Best Practices](./DEBUGGING_BEST_PRACTICES.md)** - Debug effectively
- **[Troubleshooting](./TROUBLESHOOTING_GUIDE.md)** - Common issues
- **[Performance Monitoring](./PERFORMANCE_MONITORING_README.md)** - Optimize performance

## Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/vocabeey/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/vocabeey/discussions)
