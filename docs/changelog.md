# Changelog

Release notes for `nyc-mesh` are published on GitHub Releases:

- [random-walks/nyc-mesh releases](https://github.com/random-walks/nyc-mesh/releases)

For the next public release, make sure the release notes summarize:

- the new subpackage and examples structure
- the implemented loaders, terrain, and export surfaces
- docs and packaging changes that affect installation or usage

## Unreleased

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
