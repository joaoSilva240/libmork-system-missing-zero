# MISSING — Edição ZERO

Standalone Libmork plugin for MISSING — Edição ZERO, authored for `@libmork/sdk` and built with `@libmork/plugin-kit`.

## Contents

Version 1.0.1 contains the plugin manifest, character creation, editable sheet, player card and public sheet slots, A Voz, investigation board and session ledger panels, 2d6 rules, scoped theme, compendium seeds, manual PDF slot, and an idempotent PostgreSQL-to-MongoDB migration script.

## Development

The Libmork host loads enabled plugins and supports local plugin reload. The SDK and plugin-kit are available from npm. Install dependencies with `npm install`, then run:

`npm run build` produces the standalone client and rules bundle; `npm run pack` creates the installable `.lmpkg` artifact. The package version in `manifest.json` is the version shown by the host.

## Migration and integration

`npm run migrate` requires `DATABASE_URL`, `MONGODB_URI`, and `MONGODB_DATABASE`. It copies legacy MISSING records to `character_sheets`, `campaign_system_states`, and `session_logs` with stable IDs and insert-only upserts. The migration has not been run against production databases.

The host's MISSING routes and components remain as fallback. The plugin repo now includes the player and public sheet slots, but the installed host flows still need to be validated against version 1.0.1 before those fallbacks can be removed. The MISSING rulebook PDF is a user slot; this repository does not redistribute the commercial PDF.
