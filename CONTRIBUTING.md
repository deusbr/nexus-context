# Contributing to NEXUS Context

Thanks for your interest in improving NEXUS Context. This project is intentionally small and zero-dependency: please keep changes focused and verifiable.

## Prerequisites

- Node.js >= 24.0.0 (the project uses the built-in `node:sqlite` module with FTS5).
- No `npm install` step is required: there are no runtime or dev dependencies.

## Local checks

Run the same checks CI runs before opening a pull request:

```bash
npm run check
npm test
node benchmarks/validate-report.js
```

Useful subsets while iterating:

```bash
npm run test:core
npm run test:mcp
```

## Pull requests

- Branch from `main` and keep each PR to one logical change.
- Add or update tests in `tests/` for behavior changes; documentation-only changes do not need new tests.
- Keep LF line endings (see `.gitattributes`) so benchmark hashes stay stable across Windows, macOS, and Linux.
- Do not commit secrets, tokens, personal data, or local database files.
- If AI tools helped write the change, say so honestly in the PR description; a human is responsible for reviewing and testing it.

## Reporting issues

Open an issue with the Node.js version, operating system, the exact command or MCP tool call, and the smallest reproduction you can share (redact secrets and personal data first).

## License

By contributing, you agree that your contributions are licensed under the [MIT License](./LICENSE).
