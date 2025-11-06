# Vocabeey Documentation

Complete documentation for the Vocabeey language learning Chrome extension.

## Quick Links

- **[User Guide](user-guide/README.md)** - How to use Vocabeey
- **[Development Guide](development/README.md)** - Setup and contribution
- **[API Reference](api/README.md)** - Chrome AI integration
- **[Architecture](architecture/README.md)** - Technical design
- **[Testing](testing/README.md)** - Test suite and coverage

## What is Vocabeey?

Vocabeey transforms web articles into interactive language learning experiences using Chrome's built-in AI. Read real content with smart vocabulary highlighting, instant translations, and interactive learning cards.

## For Users

- **[Installation Guide](../README.md#-installation)** - Get started in minutes
- **[User Guide](user-guide/README.md)** - Complete feature walkthrough
- **[Keyboard Shortcuts](user-guide/README.md#keyboard-shortcuts)** - Learn faster with hotkeys
- **[Troubleshooting](user-guide/README.md#troubleshooting)** - Common issues and solutions

## For Developers

- **[Quick Start](development/quick-start.md)** - Get running in 5 minutes
- **[Architecture Overview](architecture/README.md)** - System design
- **[API Documentation](api/README.md)** - Chrome AI APIs
- **[Testing Guide](testing/README.md)** - Run and write tests
- **[Contributing](development/README.md#contributing)** - Join the project

## Project Structure

```
src/
├── background/       # Service worker (message routing, state management)
├── content/         # Content scripts (page content extraction)
├── offscreen/       # AI processing (heavy computations)
├── ui/              # User interface (learning interface, settings)
├── types/           # TypeScript definitions
└── utils/           # Shared utilities (AI, storage, caching)

docs/
├── api/             # Chrome AI API documentation
├── architecture/    # Technical architecture
├── development/     # Development guides
├── testing/         # Testing documentation
└── user-guide/      # End-user documentation
```

## Key Technologies

- **Chrome Extension**: Manifest V3 with service worker
- **AI**: Chrome Built-in AI APIs (Translator, Summarizer, Rewriter, Language Detector)
- **Language**: TypeScript with strict mode
- **Testing**: Vitest (740+ tests, 22 test files)
- **Code Quality**: ESLint, Prettier, Husky pre-commit hooks

## Quick Commands

```bash
# Development
pnpm install          # Install dependencies
pnpm dev              # Start development (watch mode)
pnpm build            # Build for production

# Testing
pnpm test             # Run all tests
pnpm test:coverage    # Run with coverage report

# Code Quality
pnpm lint             # Check code quality
pnpm format           # Format code
```

## Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/vocabeey/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/vocabeey/discussions)
- **Documentation**: This docs folder

## License

MIT - See [LICENSE](../LICENSE) for details
