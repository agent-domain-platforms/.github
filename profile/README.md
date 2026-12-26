# Agent Domain Platforms

Eleven open-source libraries for editing and checking files. Start with a result, compare your input with the supported profile, then choose the CLI or its optional agent guide.

[Task guides](https://agent-domain-platforms.github.io/agent-domain-platforms/) · [한국어 실행 가이드](https://agent-domain-platforms.github.io/agent-domain-platforms/ko/) · [Task catalog](https://agent-domain-platforms.github.io/agent-domain-platforms/catalog.json) · [Agent skills](https://agent-domain-platforms.github.io/.well-known/agent-skills/index.json)

## What can I check?

Each result comes from a synthetic example. Open the task for instructions or inspect the files directly on GitHub.

| Library source | Task | Checked result |
| --- | --- | --- |
| [PDF catalogs](https://github.com/agent-domain-platforms/publishing-pdf) | [Where did the last catalog row go?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/publishing/#example) | One A4 page with 11 rows. SKU-011 starts page 2 with all four headings repeated. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/publishing/sample) |
| [Weaving drafts](https://github.com/agent-domain-platforms/weaving-wif) | [Which treadle will shorten this float?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/weaving/#example) | Treadle 1 at pick 2 leaves an unbounded warp float. Treadle 4 passes the three-crossing limit on both faces. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/weaving/sample) |
| [Garment patterns](https://github.com/agent-domain-platforms/garment-patterns) | [Can a taller waistband keep the same skirt length?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/garment/#example) | 40 mm band and 475 mm panel. 50 mm band and 465 mm panel, still 515 mm in total. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/garment/sample) |
| [Packaging labels](https://github.com/agent-domain-platforms/packaging-labels) | [Can a readable barcode still fail?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/packaging/#example) | Both label PDFs decode to the same EAN-13. The marked PDF fails both quiet zones and cannot be committed. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/packaging/sample) |
| [Stained-glass design](https://github.com/agent-domain-platforms/stained-glass-design) | [Can I split a piece without changing glass quantities?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/stained-glass/#example) | Two rectangles total 6,000 mm². Three pieces of 1,500, 2,100 and 2,400 mm² keep both material totals. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/stained-glass/sample) |
| [Quilt patterns](https://github.com/agent-domain-platforms/quilting-patterns) | [How much fabric does the larger grid need?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/quilting/#example) | The pattern lists 18 inches where 22½ are needed. Moving from 12 to 20 blocks requires 36 inches and preserves the other size. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/quilting/sample) |
| [Subtitle recuts](https://github.com/agent-domain-platforms/subtitles-recut) | [Which subtitles cross a cut?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/subtitles/#example) | Four cuts leave six cues to review across two SRT tracks. After those decisions the Korean cue at 9.000 s starts at 5.800 s. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/subtitles/sample) |
| [Stage lighting](https://github.com/agent-domain-platforms/lighting-patch) | [Which DMX slots collide?](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/lighting/#example) | Three fixtures match by UUID or an explicit mapping. The update overlaps slots 5–8 in universe 1, so the original handoff stays intact. [Files](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/75f9f4181819ce3458e4986d39e1b14d608e95ab/examples/verified/lighting/sample) |
| [Archival scans](https://github.com/agent-domain-platforms/archive-scans) | [Reconcile a scan intake against an operator-trusted page register, approve explicit scan replacements, and identify OCR tied to obsolete image bytes.](https://agent-domain-platforms.github.io/.well-known/agent-skills/check-scan-sequence/SKILL.md) | The 40-page fixture catches a missing page 12, a duplicate page 13 and a misplaced foldout. Only page 22 needs OCR after repair. [Release 0.1.0a1](https://github.com/agent-domain-platforms/archive-scans/releases/tag/v0.1.0a1) |
| [GEDCOM media](https://github.com/agent-domain-platforms/genealogy-media) | [Restore GEDCOM 7 multimedia links after a move using a before-move association and digest baseline.](https://agent-domain-platforms.github.io/.well-known/agent-skills/reconcile-gedcom-media/SKILL.md) | Two photos with the same filename were interchanged. Both associations were restored, one existing link preserved and one missing original reported. [Release 0.1.0a1](https://github.com/agent-domain-platforms/genealogy-media/releases/tag/v0.1.0a1) |
| [Photo handoff](https://github.com/agent-domain-platforms/photo-handoff) | [Reconcile two customer photo selection revisions and copy known additions into a verified local handoff.](https://agent-domain-platforms.github.io/.well-known/agent-skills/verify-photo-handoff/SKILL.md) | Two cameras reused numbers. Two additions and their XMP files were delivered once. One ambiguous row was withheld. [Release 0.1.0a1](https://github.com/agent-domain-platforms/photo-handoff/releases/tag/v0.1.0a1) |

## Tablebranch for tabletop RPG campaigns

[Tablebranch](https://agent-domain-platforms.github.io/tablebranch/) is a separate local tool for game masters and agents. Keep campaign records private and check player-specific exports before sharing.

- [Prepare a session for an absent player](https://agent-domain-platforms.github.io/tablebranch/#prepare-session)
- [Rehearse a branch without recording it](https://agent-domain-platforms.github.io/tablebranch/#rehearse-branch)
- [Exchange Foundry v13 journal text and compare a delivery CSV](https://agent-domain-platforms.github.io/tablebranch/#exchange-data)
- [Transfer one journal page after GM review](https://agent-domain-platforms.github.io/tablebranch/#journal-pages)

[Session prep skill (MIT)](https://agent-domain-platforms.github.io/.well-known/agent-skills/trpg-session-prep/SKILL.md) · [Agent workflows (JSON)](https://agent-domain-platforms.github.io/tablebranch/agent.json) · [한국어](https://agent-domain-platforms.github.io/tablebranch/ko/) · [日本語](https://agent-domain-platforms.github.io/tablebranch/ja/)

## Try a subtitle recut offline

[Follow a cut list across Korean and English SRT tracks](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/examples/decisions/subtitles/README.md). See why one cue shifts by one second and another needs a decision.

Extract the [tested source ZIP](https://github.com/agent-domain-platforms/agent-domain-platforms/archive/75f9f4181819ce3458e4986d39e1b14d608e95ab.zip). From the extracted root, run these commands with Python 3.12 and a fresh output directory.

```sh
python -I -S -B tools/try_workflow.py subtitles --checkout --out local-subtitles
python -I -S -B tools/try_workflow.py subtitles --verify local-subtitles
```

The subtitle example uses known cuts, prepared review decisions and two SRT tracks. The WIF, quilt-table and lighting examples also run without package installation. PDF table review requires the quilting PDF extra.

## Choose a workflow for your own files

- [First checks](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/first-checks/README.md) list supported inputs, version checks and what the commands will write.
- [Browse the skills](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/skills) or use the skills CLI to list them without installing.
- [Releases](https://github.com/agent-domain-platforms/agent-domain-platforms/releases) and [capability index](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/capabilities.json) provide versioned archives, SHA-256 hashes, constraints and command arguments.

```sh
skills add https://agent-domain-platforms.github.io/ --list
```

[Source and contributions](https://github.com/agent-domain-platforms/agent-domain-platforms) · [Alpha 10 verification](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/v0.1.0-alpha.10/docs/verification-alpha10.md) · [Report a result or blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml)

Reports are optional and public. Use a synthetic example and omit private information. Agents need user permission before posting.
