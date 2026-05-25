# box-companion (on-prem variant)

Generate a paired companion markdown for a binary in the local Box Drive workspace. **No Box AI Extract** — local agent inspection only. Hash-anchored via SHA256.

## Usage

```
/box-companion <relative-path> [--team=<team>] [--tags=<a,b,c>] [--force] [--check]
```

Examples:
- `/box-companion files/contract.pdf` — by relative path
- `/box-companion files/contract.pdf --check` — is existing companion still current?
- `/box-companion files/drawing.dwg --tags=cad,turbine --team=engineering`

## What it does

1. Verify workspace + backend
2. Resolve binary at `<workspace_root>/<relative_path>`
3. Read metadata via local `stat`: size, mtime
4. Check existing companion — compare current SHA256 against companion's stored SHA256
   - Match → companion current; show content unless `--force`
   - Differ → stale; regenerate
5. Compute current SHA256 (stream-hash local file)
6. **Review the file** via local tools:
   - PDF/DOCX/XLSX → if a local extraction tool is available (e.g. `pdftotext`), agent reads. Otherwise: filename + size description only.
   - CAD (DWG, DXF, RVT) → filename + size; honest "agent didn't parse this format" note
   - Code/markdown → fetch raw content locally
   - Images → local multimodal description if agent capable
   - Audio/video → filename + size; honest gap
7. Generate companion ID (ULID) + slug from binary filename
8. Build frontmatter with `companion_for: { local_path, filename, sha256, size_bytes, ... }`. Note: `file_id: null` (Box assigns only after sync).
9. Compose body — same sections as cloud variant
10. Acquire workspace lock
11. Write companion `.md` (sibling layout: next to binary; or folder layout)
12. Update `_index.json`
13. Release lock
14. Report

## Why no Box AI Extract

Box AI Extract Structured is server-side. Calling it from this plugin would break the air-gap claim. So for PDFs/TIFF/PNG/JPEG (which the cloud variant OCR's via Box AI), the on-prem variant generates a sparse companion noting the format wasn't parseable.

If you need OCR for regulated workflows: use a **local** OCR tool (`tesseract`, `ocrmypdf`) outside the plugin. The agent runs OCR, then `/box-write` saves the OCR output as a regular memory. Air-gap preserved.

## Hash mismatch handling

If existing companion's SHA256 differs from binary's current:

1. Report explicitly: "Existing companion at sha256:abc was reviewed <date>. Binary's current sha256:xyz. Regenerating."
2. Show old companion's first paragraph
3. Generate fresh companion
4. Mark old companion `status: superseded`, `superseded_by: <new-id>`

`--check` just reports the result without regenerating.

## Be honest about what couldn't be parsed

The "What the agent did NOT verify" section is required. A small honest companion ("50 MB CAD file; can't extract layer info locally") beats a fabricated one.

## See also

- [[Schema]] — companion frontmatter
- [[box-index-rebuild]] — detects stale companions across a folder
- [[Architecture]] — why companions instead of RAG
- [[Supported LLM Configurations]] — self-hosted LLMs that could supplement
- Source: [`skills/box-companion/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-companion/SKILL.md)
