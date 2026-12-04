# Changelog

All notable changes to GraphQL Analyzer are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-03

### Changed

- The interface uses the Caido design system, so colours, type and spacing match Caido and follow the active theme, including light mode.
- Settings and Import Schema use standard Caido dialogs.
- The GraphQL view mode follows the request selected in Replay and HTTP History.

### Removed

- The Request Info tab in the GraphQL view mode.
- The expand button on attack results.

## [1.1.0] - 2026-08-03

Improves performance and stability when scanning, importing, exploring and visualizing very large GraphQL schemas.

### Added

- Compact schema encoding, so large introspection results are not stored several times.
- Storage synchronization for changes received through the Caido SDK.
- Automatic retries for storage writes that fail temporarily.
- The built-in documentation covers scanning and importing, the supported introspection JSON formats, the GraphQL view mode and its introspection-query wand action, sending Explorer queries to Replay, sending Explorer sessions and requests to Attacker, and Voyager navigation, minimap and highlighting.

### Changed

- Large-schema scanning, parsing, storage and loading are faster, with fewer UI freezes and long delays.
- Fewer frontend storage writes and expensive schema transformations.
- Voyager renders large schemas with viewport-based node and field virtualization.
- Voyager navigation, minimap updates, highlighting, zoom handling and graph-bound calculations are faster.
- Switching between Explorer, Voyager and Attacks keeps each page's state, so tabs switch faster.
- Schema files are selected and read in the browser instead of being uploaded through a proxy.
- The import dialog has a better loading state and error handling.

### Fixed

- Large schema imports failed with internal server errors.
- Voyager failed to render because of unresolved relative SVG lengths.
- Field virtualization rendered rows outside the visible viewport.
- Voyager search-result counts were wrong.
- Voyager session selection failed when a pending automatic selection referenced a missing session.
- Explorer and Attacks state was not restored when returning to cached tabs.
- "Send to Attacker" repeated after switching between plugin tabs.
- Unreadable or newer-format schema sessions could be silently deleted during later storage updates.

## [1.0.5] - 2026-06-25

### Added

- Send schema Explorer queries to Replay.
- An introspection query in the GraphQL view mode.

### Fixed

- Replay issues.
- GraphQL request detection when clicking a response.
