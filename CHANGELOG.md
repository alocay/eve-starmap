# Changelog

All notable changes to `eve-starmap` and `eve-starmap-react`. Both packages
are always released together at the same version. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/) (pre-1.0: minor versions may
change the API).

## [0.1.3] - 2026-12-09

### Performance
- `StarmapRenderer.draw()` strokes all visible stargates as one path instead
  of one `stroke()` per gate. The bundled data lists every gate in both
  directions, so each line was also drawn twice; gates are now deduplicated
  once at construction. With the whole cluster in view a frame went from
  ~12,400 `stroke()` calls (~17 ms) to one (~1 ms).
- With `systemDotOpacity: 0` the system dot pass (dots and their labels) is
  skipped entirely instead of drawing thousands of invisible arcs.

### Other
- Releases run from a GitHub Actions workflow (Actions → Release) using npm
  trusted publishing. Versions are staged on npm and go live once a
  maintainer approves them.

## [0.1.2] - 2026-07-22

### Changed
- `heatmapAreaLayer`'s default `radius` is now 18 (was 40), so scattered
  sources no longer blend into one blob when zoomed out over the cluster.

### Other
- Playground is deployed to GitHub Pages as a live demo, with a flat set of
  layer toggles and separate gooey/contour heat-area buttons.
- Added `scripts/release.js` to bump, tag and publish both packages together.

## [0.1.1] - 2026-07-22

### Fixed
- `heatmapAreaLayer` contour style dropped systems with low values relative
  to the maximum on skewed datasets (e.g. ISK losses with a few huge
  outliers); they now show.

## [0.1.0] - 2026-07-21

### Added
- `heatmapAreaLayer`: heat drawn as areas rather than per-system dots, in two
  styles: `gooey` (blended blobs) and `contour` (banded regions).
- `routeLayer`: draws a route with per-leg security-colored gradients
  (optional), plus `fetchRoute` to get a route from ESI.
- `SystemNode.security`: each system's security status is bundled in the
  universe data.
- `createSecurityColorLookup`, `defaultSecurityColors` and `round1` for the
  game's security tier colors.

### Fixed
- `heatmapAreaLayer` gooey style saturated to white where many sources
  overlapped, and low-value sources showed as opaque dark blobs instead of a
  faint glow.
- `heatmapAreaLayer` contour style ignored `opacityMin`/`opacityMax`.

### Other
- READMEs reorganized around a per-layer catalog; playground has one tab per
  layer.

## [0.0.5] - 2026-07-10

### Other
- README fixes for both packages.

## [0.0.4] - 2026-07-10

### Other
- Added `repository` metadata to both packages, so npm links back to GitHub.

## [0.0.3] - 2026-07-04

### Changed
- The default system dot color is dimmer.

### Other
- `regionLabelLayer` examples in the READMEs (core and React).

## [0.0.2] - 2026-07-04

### Added
- `regionLabelLayer`: region names on the map, using bundled region data.
- System dot radius, color and opacity are configurable
  (`systemDotRadius`, `systemDotColor`, `systemDotOpacity`), and can be
  changed after mount with `setSystemDotStyle()`. The React component takes
  the same three as props.

### Fixed
- The map was mirrored: world y now points up, matching the in-game map.
- `eve-starmap-react` depends on `eve-starmap` `^0.0.1` instead of a
  wildcard range, which was unsafe once both were published.

## [0.0.1] - 2026-07-03

First release.

### Added
- `StarmapRenderer`: framework-agnostic Canvas 2D renderer for EVE Online's
  2D star map, with pan, zoom, hover/click hit-testing, level of detail and
  quadtree culling.
- Pluggable layers, drawn over the base map, and `heatmapLayer` with
  value-based color, opacity and radius ranges.
- Bundled universe data (`defaultUniverseData`) built from the SDE, with
  `validateUniverseData`, `createColorScale`, and `excludeRegions` /
  `POCHVEN_REGION_ID` to filter regions.
- Multiple hover handlers (`onHover()`), cleared when the pointer leaves the
  canvas; `systemDotOnTop`; `setViewport()` and `focusOn()` to fit the view
  to a set of systems.
- `eve-starmap-react`: `EveStarmap` component, with `focusSystemIds` /
  `autoCenter` (derived from layers such as a heatmap when not given).

[0.1.3]: https://github.com/alocay/eve-starmap/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/alocay/eve-starmap/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/alocay/eve-starmap/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/alocay/eve-starmap/releases/tag/v0.1.0
[0.0.5]: https://www.npmjs.com/package/eve-starmap/v/0.0.5
[0.0.4]: https://www.npmjs.com/package/eve-starmap/v/0.0.4
[0.0.3]: https://www.npmjs.com/package/eve-starmap/v/0.0.3
[0.0.2]: https://www.npmjs.com/package/eve-starmap/v/0.0.2
[0.0.1]: https://www.npmjs.com/package/eve-starmap/v/0.0.1
