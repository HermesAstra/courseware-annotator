# Changelog

All notable changes to `courseware-annotator` are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [v0.1.1] - 2026-12-19

### Changed

- Clarified the installation guide: install only `SKILL.md`, `scripts/`, `templates/`,
  and `LICENSE`; keep `.git/`, `.github/`, `README.md`, `CHANGELOG.md`, and Git metadata
  out of the skills folder.

## [v0.1.0] - 2026-12-19

### Added

- Initial public release of the annotation pipeline: per-page manifest, batch slicing,
  JSON validation, PDF build, single-page/front-matter preview, and automated QA.
- Three-to-six-page front matter: cover, reading legend, knowledge-point index with real
  handout page numbers, cross-page keyword lookup, and chapter bookmarks.
- Cross-platform CJK font discovery in `scripts/fonts.py`
  (`COURSEWARE_FONT_HEI` / `COURSEWARE_FONT_KAI` overrides).
- Repository documentation and metadata: `README.md`, MIT `LICENSE`, `.gitignore`, and
  `.gitattributes`.
- GitHub Actions release workflow: pushing a `v*` tag creates a GitHub Release whose body
  is read from the matching section of this changelog.

### Fixed

- `wrap_cjk()` no longer lets a closing punctuation mark start a line when it follows
  another hanging closing mark (for example `（…）、…` or `…）。`).

### Notes

- Requires Python 3.9+ and `pymupdf`; PPTX input additionally requires PowerPoint on
  Windows for the one-time conversion step.
- Annotations are Chinese; the layout code itself is language-agnostic.
