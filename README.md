# Git Anatomy

See what each Git command really does.

Git Anatomy is an interactive, browser-only app: a small Git engine written in TypeScript, a visual commit graph, and guided scenarios where every step is checked against the real state of the repository. No server, no real Git underneath. The Git model is implemented in this repository, and that is the point.

**Status:** work in progress. The live demo arrives with the bootstrap step.

## Documentation

- [Architecture](docs/ARCHITECTURE.md): the Git model, the engine, the UI, and every design decision with its alternatives.
- [Plan](docs/PLAN.md): one pull request per step, each with a "done when".

## Stack

TypeScript (strict) · React · Vite · SVG · Vitest · ESLint + Prettier · GitHub Actions · GitHub Pages

## License

[MIT](LICENSE)
