# Agent Domain Platforms

Open-source domain platforms for external agents that need to inspect shared state, compose operations, validate a candidate, preserve a committed revision after failure, and export checked results.

[Machine-readable platform index](https://raw.githubusercontent.com/agent-domain-platforms/agent-domain-platforms/main/capabilities.json) · [Choose a platform](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/catalog.md) · [Source repository](https://github.com/agent-domain-platforms/agent-domain-platforms)

| Domain | Current alpha profile | Outputs |
| --- | --- | --- |
| [Publishing](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/publishing.md) | Reflow a four-column A4 product table while tracking row IDs and page changes. Compare approved copy and layout alternatives within a render budget. | Multipage PDF and row locations or a comparison of card candidates |
| [Weaving](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/weaving.md) | Search for treadling changes that meet float limits across repeat boundaries. Edit a four- or eight-shaft WIF while preserving metadata and color assignments. | Ranked alternatives with changed picks and crossing counts |
| [Garment patterns](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/garment.md) | Change a Sandy waistband to 40 or 50 mm while preserving waist and total length. Check three explicit sizes together before exporting a pattern set. | Checked waistband geometry or a validated three-size set |
| [Packaging labels](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/packaging.md) | Check left and right EAN-13 quiet zones in the rendered label PDF. Generate two SKU variants from one template and check each approval separately. | Quiet-zone measurements or separate label outputs for the two SKUs |
| [Stained glass](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/stained-glass.md) | Inspect straight PDF paths for open ends, closed contours and scale discrepancies. Split a rectangular piece vertically and track the resulting three pieces. | Read-only PDF report or a three-piece design with material and lineage checks |
| [Quilting](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/tasks/quilting.md) | Recalculate cuts, assembly counts and purchases from a new quilt grid. Extract cutting rows from a text PDF with page and line evidence for review. | Proposed resize with quantities or reviewable PDF rows |
| [Subtitles](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/tasks/subtitles.md) | Convert a single-source 25 fps CMX 3600 edit list into deletion intervals for SRT review. Distinguish fixed offset, accumulating drift and one timing jump using supplied cue matches. | Source-clock cut evidence or a read-only timing diagnosis, including inconclusive results |
| [Stage lighting](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/tasks/lighting.md) | Reconcile a grandMA3 Patch2PDF CSV with MVR fixtures using explicit mapping. Read single-break GDTF mode footprints to detect understated DMX ranges and hidden overlaps. | Per-row mapping and footprint evidence with unresolved conflicts blocking commit |

The domain architecture is broader than these first supported profiles. Check the input constraints, prerequisites and unsupported tasks in the index, then read the selected version's capability card. Each platform has its own local domain state and JSON CLI. The external agent chooses the operations and recovery steps.

Install the [alpha 9 archives](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.9) and verify SHA256SUMS. The [agent catalog](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/capabilities.json) lists the current versions, inputs and limitations for all eight packages.

[Alpha 9 verification and limits](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/v0.1.0-alpha.9/docs/verification-alpha9.md) · [Earlier verification records](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/README.md#verification-and-boundaries)

## Find a task

[Public task guides and the JSON catalog](https://agent-domain-platforms.github.io/agent-domain-platforms/) describe the supported inputs, first example and limits for each of the eight domains.

[Five Agent Skills](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/skills) provide task descriptions and operational guidance for compatible agents. Search the public GitHub skills directory with task terms, preview the constraints, and select only a fitting profile. A published skill or page is not evidence of independent adoption.

## Domain source repositories

These generated source distributions contain the corresponding released code, tests, examples and exact capability contract. Contributions remain in the canonical monorepo.

- [publishing](https://github.com/agent-domain-platforms/publishing-pdf)
- [weaving](https://github.com/agent-domain-platforms/weaving-wif)
- [garment](https://github.com/agent-domain-platforms/garment-patterns)
- [packaging](https://github.com/agent-domain-platforms/packaging-labels)
- [stained-glass](https://github.com/agent-domain-platforms/stained-glass-design)
- [quilting](https://github.com/agent-domain-platforms/quilting-patterns)
- [subtitles](https://github.com/agent-domain-platforms/subtitles-recut)
- [lighting](https://github.com/agent-domain-platforms/lighting-patch)

[Organization navigation and task guides](https://agent-domain-platforms.github.io/)
