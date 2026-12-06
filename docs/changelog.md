# Changelog

Release notes are also published on
[GitHub Releases](https://github.com/random-walks/nyc-mesh/releases). Tags up to
0.2.0 have no `v` prefix; later tags use `vX.Y.Z` like the sibling packages.

## Unreleased

## 0.2.1 - 2026-12-06

### Docs

- README: plain "Features" list with a status line, POSIX placeholder paths
  instead of `C:/...`, linked examples, uv-first install, fixed sentence
  fragment in the assumptions list.
- This changelog replaces an internal release-notes TODO and gains entries for
  0.1.0 to 0.2.0.
- PyPI metadata: dead Discussions URL removed (Discussions are disabled);
  Portfolio and author links point to blaiseoss.com; Changelog URL points to
  this page.
- Security and conduct contact is now `albisburdige@protonmail.com`; the
  previous address is retired.

### CI

- Dependabot's `uv` entry also covers the example projects under `examples/`.

### Security

- Raise the runtime floor to `lxml>=6.1.0`
  ([GHSA-vfmq-68hx-4jfw](https://github.com/advisories/GHSA-vfmq-68hx-4jfw),
  high: the default parser config could read local files through XML entities).
  `nyc_mesh.io` already builds its parser with `resolve_entities=False`, so the
  default code path was not exposed, but the floor stops installs from resolving
  a vulnerable lxml.
- Refresh `uv.lock` and the example locks: lxml 6.2.1, certifi 2026.11.20
  (emSign root distrust), urllib3 2.8.0, pymdown-extensions, pytest, pylint,
  mkdocs-material, idna.

## 0.2.0 - 2026-04-04

First release that works on official data.

- Study-area asset manifests for CityGML, PLUTO, footprints, DEM, and LiDAR.
- Loaders for zip-wrapped CityGML/LiDAR sources and GeoTIFF DEMs.
- Examples and docs rewritten around real-data archives and local caches.

## 0.1.1 - 2026-04-03

- README and docs restructured to match the nyc311 layout; Read the Docs config
  tightened; simpler release guide.

## 0.1.0 - 2026-04-03

- Initial CityGML-to-GeoJSON workflow with packaging, public-API audit, and
  smoke tests.
