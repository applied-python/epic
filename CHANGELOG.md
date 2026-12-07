# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [0.1.0] - 2026-12-06

Initial release.
Replaces the workflow guides in pro-analytics-02.

### Added

- EPIC Workflows: Explore Existing Project, Perform First Modification, Implement Custom Project, and Communicate Professionally.
- Task-based pages with verification checklists and an operating system picker.
- Workflows that support creating new analytics projects.
- View analytics, also displayed during breaks.
- Optional marimo notebook publishing in the docs deploy workflow.

### Changed

- Ruff and Markdown lint settings simplified.

### Removed

- Links to Google Gemini Notebooks (previously NotebookLM).

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible
  - **PATCH** - fixes, documentation, tooling
- Versions are driven by git tags. Tag `vX.Y.Z` to release.
- Docs are deployed per version tag and aliased to **latest**.

## Release Procedure (Required)

Follow these steps exactly when creating a new release.

### Task 1. Update release metadata (manual edits)

1.1. `CITATION.cff` - update `version` and `date-released`
1.2. `pyproject.toml` - update `version`
1.3. `CHANGELOG.md`: add section, move unreleased entries, update links

### Task 2. Update and Validate

Run each command from the repository root.

```shell
# Recommended: Keep uv current
uv self update

# Recommended on Windows: Keep git current
git update-git-for-windows

# Update GitHub Actions and pin all action references to immutable SHAs.
# Run once per workflow folder (this repo and every template layer).
uvx gha-tools autoupdate --pin=all -s specific --write .github/workflows

# Then audit every workflow folder for security findings
uvx zizmor@latest .github/ ALL/.github/ ALL-PY/.github/ ALL-PY-SRC/.github/ ALL-PY-SRC-PYPI/.github/ templates/workflows/
# one informational/ignored and some suppressed are still fine

# Validate CITATION
uvx cffconvert --validate

# Recommended, requires Node.js
npx markdownlint-cli2 --fix
```

```shell
# Get situated, if Windows
.\sit.ps1
# Get situated, if Mac/linux
bash sit.sh
```

Recommended. Check docs. CTRL+c to quit.

```shell
uv run python -m zensical serve
```

### Task 4. Commit, push, tag

```shell
git add -A
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success:

```shell
git tag vX.Y.Z -m "X.Y.Z"
git push origin vX.Y.Z
```

## Only As Needed (delete a tag)

```shell
git tag -d vX.Z.Y
git push origin :refs/tags/vX.Z.Y
```

## Links

[Unreleased]: https://github.com/applied-python/epic/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/applied-python/epic/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
