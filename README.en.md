# Zotero Rubbish

[中文](README.md) | English

Prioritize your Zotero reading, then choose to keep, defer, or move papers into a recoverable **!Rubbish** collection.

[Get started](#get-started) · [Review example](#review-example) · [Installation](#installation) · [Restore](#local-results-and-restoration) · [Development](CONTRIBUTING.en.md)

## Review example

**Synthetic demonstration.** Scores and original collections come from the [public fictional fixture](tests/fixtures/sample-inventory.json). Human decisions, moves and restoration illustrate the workflow.

> Find numerical methods for heat conduction in heterogeneous materials, with clear derivations and reproducible examples.

- **Keep · R0002**: fictional paper B, a finite volume method. Fit score **5/5**; its abstract describes relevant derivations and reproducible examples.
- **Defer · R0003**: fictional paper C, a materials method awaiting an abstract. **More evidence needed**; the title alone does not establish its fit.
- **Proposed move · R0001**: fictional paper A, a food-packaging market survey. Fit score **1/5**, with little relevance to this question; the fictional reader has read it and confirmed the decision.

**Move preview:** remove R0001 from “示例主题” (Example topic) and “其他主题” (Other topic), and add it to !Rubbish. Keep the original item, PDFs, notes and annotations.

**Restore preview:** add back those two original collections, then remove the !Rubbish membership added by this workflow. Preserve memberships added later.

You can [generate the reading page from this fixture locally](CONTRIBUTING.en.md#preview-the-public-example). No live library operation was performed for this example.

## Get started

1. [Install the skill](#installation). Have Zotero Desktop, an existing Zotero integration, Python 3.10+ and a modern browser available. Local utilities use only the Python standard library.
2. Give the AI your current direction, question, background and scope: an entire library or a named collection. Subcollections are included by default. Save results in your current project.
3. Open the generated `review.html`, choose and read papers, mark keep, defer or move, and export your decisions. Return to the AI to check the preview.

Use this first request:

```text
Use $zotero-rubbish.
I am a graduate student starting heat conduction in heterogeneous materials.
I want to learn numerical methods. I know basic differential equations and
numerical computing, and want clear derivations and reproducible examples.
Screen the "Heat Conduction" collection including subcollections, and save
results in this project. Wait for me to choose and read papers after scoring.
```

Scores use the profile supplied for this invocation and readable abstracts or body passages, with reasons and source locators. Usable existing MinerU parses are preferred.
A missing Zotero abstract still allows scoring from a parsed abstract or body evidence; insufficient evidence is marked explicitly.
**Scores guide reading, never trigger moves, and do not measure paper quality.** You can defer papers you do not understand yet.

The integration needs to read papers and memberships, create collections and change memberships; llm-for-zotero MCP is preferred.
A read-only connection cannot perform moves. **Live library moves have not been tested**; existing validation covers fictional library workflows, local records and browser interactions.
Actual runs recheck connectivity, capabilities and item state. If the connection is unavailable, progress is retained and unfinished steps are identified.

## Installation

### Ask Codex to install

Give Codex this prompt:

```text
Install the inner zotero-rubbish skill from
https://github.com/Leestars21/zotero-rubbish into my user-level skill directory.
Check for an existing installation first, preserve its content, and verify
that the installed directory contains SKILL.md directly.
```

### Install manually

Download or clone the repository and copy its inner `zotero-rubbish/` folder
into `$HOME/.codex/skills/`, or `%USERPROFILE%\.codex\skills\` on Windows.
The installed folder should contain `SKILL.md` directly.

Windows PowerShell example, when the same skill is not already installed:

```powershell
$ErrorActionPreference = 'Stop'
git clone https://github.com/Leestars21/zotero-rubbish
$skillTarget = Join-Path $env:USERPROFILE '.codex\skills\zotero-rubbish'
if (Test-Path -LiteralPath $skillTarget) { throw 'Skill folder already exists.' }
Copy-Item -LiteralPath '.\zotero-rubbish\zotero-rubbish' -Destination $skillTarget -Recurse
```

Start a new Codex session to check that `$zotero-rubbish` is available.
The installed directory should contain `SKILL.md` directly; do not copy the
entire outer repository.

## Read, save and execute

Search, sort and mark papers individually or in a batch; stable record numbers make later checks easier. Links open Zotero items or PDFs.
Confirm you have read proposed moves, then export the decisions together. For separate reading sessions, export progress and import it next time.
Save before closing; the page does not rely on automatic saving or a permanent service.

Exporting saves decisions and **does not authorize execution**. Return to the AI for a concrete preview:

```text
Continue batch <run ID>. I explicitly confirm using its saved research profile.
I have exported my decisions. Please check them and show the move preview.
```

The default removes **all original memberships** from approved papers, including collections outside the screening scope, leaving only !Rubbish.
Request any memberships you want to retain before execution. After checking, explicitly ask to execute:

```text
Execute this batch's read-confirmed decisions. Move approved papers out of
all original collections into !Rubbish.
```

When an explicit instruction already authorizes this batch's specific moves, the AI shows the preview and continues without asking again.

## Local results and restoration

Results live in the calling project's `.zotero-rubbish/runs/<run ID>/`:
profile, scores, reading page, decisions, previews, and recoverable membership
records. Operations produce `Rubbish/操作记录.md`, with partial and unverified
states shown separately.

All original memberships are saved before a move and checked afterward.
Timeouts trigger verification before resuming. Restoration adds back original
memberships before removing !Rubbish that this workflow added, preserving later
user-added memberships. If an original collection was deleted, you choose the
restoration target.

```text
Use $zotero-rubbish for batch <run ID>, using its saved profile as I confirm.
Restore R0001 to its recorded original collections, keeping later memberships.
```

Local results carry Git ignore rules and are not public repository content.
Do not submit real profiles, inventories, decisions, full PDFs, or Zotero
databases in public feedback.

Local page and record utilities use the Python standard library. Generated pages
load no external resources. How the AI reads and transmits literature depends on
your client and Zotero integration.

## Documentation and feedback

- [Local batches, scoring evidence and resuming](zotero-rubbish/references/local-workflow.md)
- [Zotero moves, verification and restoration](zotero-rubbish/references/zotero-operations.md)
- [Development, tests and contributing](CONTRIBUTING.en.md)

Report problems or suggestions through
[Issues](https://github.com/Leestars21/zotero-rubbish/issues), or submit a PR.
Include your operating system, AI client, Zotero integration, workflow stage,
error, and expected behavior. Use fictional or anonymized examples; do not
include secrets, private libraries, or complete paper attachments.

## License

MIT License. See [LICENSE](LICENSE).
