# FilesInfo Wiki

FilesInfo is a compact toolkit that answers two key questions about any filename:

1. **What kind of file is this extension?**  
2. **Which operating systems or sandboxes should handle it?**

The project ships as both a Python package and a command-line tool, backed by thousands of curated extension records. This page collects the essential information to help you get the most out of FilesInfo.

---

## Table of Contents

- [Overview](#overview)
- [Dataset Structure](#dataset-structure)
- [CLI Quick Reference](#cli-quick-reference)
- [Python API Examples](#python-api-examples)
- [Dataset Update Workflow](#dataset-update-workflow)
- [Visual Snapshot](#visual-snapshot)
- [Publishing Checklist](#publishing-checklist)
- [Useful Links](#useful-links)

---

## Overview

FilesInfo combines static extension catalogs with a dynamically generated MIME-based dataset. Each entry records:

- Extension (e.g. `.exe`, `.pyc`)
- Human-readable description
- Target platform(s) (`windows`, `linux`, `macos`, `cross-platform`, etc.)
- Category (`executable`, `developer`, `system`, …)

The repository includes:

- `filesinfo/` — Python package with API and CLI
- `filesinfo/data/external_extensions.json` — auto-generated MIME dataset
- `scripts/update_extension_dataset.py` — pulls fresh MIME info
- `tests/` — unittests covering key behaviors
- `docs/` — internal publishing notes, dataset charts (optional)

---

## Dataset Structure

| Category       | Description                                      | Source                           |
|----------------|--------------------------------------------------|----------------------------------|
| `executable`   | Native binaries, scripts, installers              | curated static list              |
| `commondata`   | Documents, archives, multimedia                   | curated static list              |
| `system`       | OS-specific artifacts (logs, configs, caches)    | curated static list              |
| `developer`    | Code, project files, tool metadata                | curated static list              |
| `commontext`   | Plain text, configs, markup                       | curated static list              |
| `crossplatform`| Extension is likely to work anywhere              | curated static list              |
| `external`     | MIME-derived entries (cross-platform by default)  | `update_extension_dataset.py`    |

Lookup helpers provide:

- `file_info_expert("payload.exe") -> ["windows"]`
- `get_extensions_for_platform("linux")`
- `get_extension_records_for_platform("macos")`
- `get_dataset_issues()` to inspect validation warnings

---

## CLI Quick Reference

```bash
# Resolve platforms for filenames
filesinfo payload.exe archive.tar.gz

# List extensions for given platforms
filesinfo --platform windows --platform linux

# Include cross-platform records
filesinfo --platform linux --include-cross-platform

# Detailed metadata (extension + category, description, platform)
filesinfo --platform macos --details

# Show dataset validation issues (if any)
filesinfo --show-dataset-issues