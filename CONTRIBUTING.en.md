# Development and contributing

[中文](CONTRIBUTING.md) | English

This repository contains a skill, a local reading page and batch-record utilities. It uses existing Zotero integrations to read and change collection memberships. The local script does not connect to Zotero or modify its database directly.

## Files and responsibilities

- `README.md`, `README.en.md`: installation, screening, authorized moves and restoration for users.
- `zotero-rubbish/SKILL.md`: the AI workflow, scope and stopping conditions.
- `zotero-rubbish/references/`: evidence, local batches and Zotero operation rules.
- `zotero-rubbish/scripts/review.py`, `assets/review.html`: local record utilities and the reading-page template.
- `tests/`: fictional library fixtures and local regression tests.

Run data belongs in the calling project's `.zotero-rubbish/`. `_local/` holds ignored local development material. Never commit live libraries, decision exports, PDFs or personal configuration.

## Local checks

Tests need Python 3.10+ and no additional Python packages:

```text
python -m unittest discover -s tests
```

Tests use fictional data and temporary directories without accessing a live Zotero library. If Codex skill-creator is installed, its `scripts/quick_validate.py` can check the inner `zotero-rubbish/` skill directory. GitHub Actions runs the local regression tests.

For documentation changes, check relative links, anchors, image references and rendered Markdown; synchronize both READMEs. View both languages at desktop and narrow widths, in light and dark themes. Record local compatibility previews separately from GitHub pages, and leave unseen scenarios unverified. For reading-page changes, use fictional fixtures to check desktop and narrow layouts, stable numbers, batch decisions, reading confirmation, and import/export. Do not use live library data for screenshots or examples.

## Preview the public example

README scores and original collections come from `tests/fixtures/sample-inventory.json`; human decisions, moves and restoration are a synthetic demonstration. Keep record numbers, scores, evidence and original memberships consistent with the fixture when updating the example. Never present synthetic decisions as live operation receipts.

Run these PowerShell commands from the repository root to generate a local reading page from the same public fixture:

```powershell
$ErrorActionPreference = 'Stop'
$previewProject = Join-Path ([System.IO.Path]::GetTempPath()) ('zotero-rubbish-preview-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $previewProject | Out-Null
python .\zotero-rubbish\scripts\review.py create --input .\tests\fixtures\sample-inventory.json --project $previewProject --run-id fictional-preview
$previewPage = Join-Path $previewProject '.zotero-rubbish\runs\fictional-preview\review.html'
Write-Output $previewPage
```

Open the printed page path in a browser. All decisions start as pending; you can search, mark papers and export synthetic decisions. These actions only affect local files. Zotero links use fictional item identities; do not open them to check a live library. The preview neither connects to Zotero nor moves or restores papers. Keep generated files and screenshots in the temporary directory, outside Git.

## Changes and feedback

Describe the concrete problem, reproduction steps and expected behavior. Keep PRs focused and describe the final change and relevant validation. Update existing documentation without adding task summaries, handoff records or duplicate reports.

Changes to scope, scoring evidence or restoration also update the skill and relevant references. Preserve the boundaries between scoring and human reading, exported decisions and authorization, and verifiable, recoverable membership moves. Synthetic tests are not evidence of live library verification.

Public issues and PRs contain only redacted information. Do not attach real profiles, inventories, secrets, decision exports, complete papers or Zotero databases. Describe security or privacy issues by type and location without publishing the original content.
