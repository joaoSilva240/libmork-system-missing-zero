# MISSING — Edição ZERO

Standalone Libmork plugin for the MISSING horror RPG system, authored for `@libmork/sdk` and built with `@libmork/plugin-kit`.

## Contents

The package contains the plugin manifest and slots, character creation/sheet/card components, A Voz, investigation board and session ledger panels, 2d6 rules, scoped theme, compendium seeds, manual PDF slot, and an idempotent PostgreSQL-to-MongoDB migration script.

## Development

The Libmork host loads enabled plugins and supports local plugin reload. The SDK and plugin-kit are not yet published to npm, so this repository cannot yet install its build dependencies from the public registry. Install those packages from source or wait for their npm release before running standalone CI.

Run `npm run typecheck`, `npm test`, `npm run validate`, and `npm run build` after installing dependencies. The focused plugin tests, typecheck, plugin-kit build, and manifest validation passed during extraction.

## Migration and integration

`npm run migrate` requires `DATABASE_URL`, `MONGODB_URI`, and `MONGODB_DATABASE`. It copies legacy MISSING records to `character_sheets`, `campaign_system_states`, and `session_logs` with stable IDs and insert-only upserts. The migration has not been run against production databases.

The host's MISSING routes and components remain as fallback. The plugin slots are an initial extraction and must be exercised in the installed host before removing those fallbacks.
