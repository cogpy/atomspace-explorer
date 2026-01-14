# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AtomSpace Explorer is a visualization tool for [Atoms](https://wiki.opencog.org/w/Atom) in the [AtomSpace](https://github.com/opencog/atomspace). It fetches Atomese data from an AtomSpace (via CogServer WebSocket) and displays it as a 2D force-directed graph using D3.js.

**Key Technologies:**
- Angular 5.x (legacy framework)
- D3.js v4 for graph visualization
- ng2-atomspace-visualizer (NPM package for D3 AtomSpace charting)
- Electron for desktop application packaging
- TypeScript 2.6
- Node.js 20 (with legacy OpenSSL provider)

## Build Commands

```bash
# Install dependencies
npm install

# Start development server (http://localhost:4200)
npm start

# Start on custom port
npm start -- --port=8080

# Production build
npm run build:prod

# Run tests
npm test

# Run e2e tests
npm run e2e

# Run linter
npm run ng lint
```

## Electron Desktop App Commands

```bash
# Build and run Electron app (development)
npm run electron:build

# Build for all platforms
npm run dist

# Platform-specific builds
npm run dist:mac      # macOS .dmg
npm run dist:win      # Windows installer
npm run dist:linux    # Linux AppImage and .deb
```

## Project Architecture

```
src/
├── app/                    # Angular application
│   ├── app.component.ts    # Root component
│   ├── app.config.ts       # App configuration (sample data file, etc.)
│   └── shared/             # Shared modules
│       ├── services/       # API services (opencog_API.service.ts)
│       ├── directives/     # Custom Angular directives
│       ├── validators/     # Form validators
│       └── pipes/          # Custom pipes
├── assets/                 # Static assets and sample data
│   └── atoms.*.json        # Sample AtomSpace data files
├── ng2-atomspace-visualizer/  # Local D3 visualization component
├── environments/           # Environment configs
└── index.html              # Main HTML entry point
```

## Key Configuration Files

- `angular-cli.json` - Angular CLI configuration
- `tsconfig.json` / `src/tsconfig.json` - TypeScript configuration
- `karma.conf.js` - Test runner configuration
- `protractor.conf.js` - E2E test configuration
- `electron.js` - Electron main process
- `semantic.json` - Semantic UI configuration

## JSON Data Formats

The app supports two JSON formats for AtomSpace data:

**New Format (Recommended):**
```json
[
  {"type": "ConceptNode", "name": "human"},
  {"type": "InheritanceLink", "outgoing": [
    {"type": "ConceptNode", "name": "Abe"},
    {"type": "ConceptNode", "name": "human"}
  ]}
]
```

**Old Format (Legacy):** Wrapped in `result.atoms` with `handle`, `incoming` fields.

## Development Notes

1. **Node.js Version:** Use Node.js 20 (see `.nvmrc`). The `--openssl-legacy-provider` flag is required and is already configured in npm scripts.

2. **Angular CLI Version:** Must remain at 1.7.4 due to TypeScript compliance requirements of ng2-atomspace-visualizer.

3. **Sample Data:** Configure default sample file in `src/app/app.config.ts` via `sample_data_file` setting.

4. **CogServer Connection:** WebSocket URL format: `ws://localhost:18080/json`

5. **Build Output:** Production builds go to `dist/` directory; Electron builds go to `release/`.

## Common Issues

- If `npm install` fails with node-sass errors, ensure you're using Node.js 20
- Electron builds require the Angular production build to complete first
- Large AtomSpace datasets may cause performance issues in D3 visualization
