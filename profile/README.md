# Agent Domain Platforms

Open-source domain platforms for external agents that need to inspect shared state, compose operations, validate a candidate, preserve a committed revision after failure, and export checked results.

[Machine-readable platform index](https://raw.githubusercontent.com/agent-domain-platforms/agent-domain-platforms/main/capabilities.json) · [Choose a platform](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/catalog.md) · [Source repository](https://github.com/agent-domain-platforms/agent-domain-platforms)

| Domain | Current alpha profile | Outputs |
| --- | --- | --- |
| [Publishing](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/publishing.md) | Edit approved copy and images in two fixed A4 product cards; exchange card positions and recover from overflow | PDF, JSON evidence |
| [Weaving](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/weaving.md) | Edit threading and treadling in an accepted four-shaft WIF; check repeating floats and preserve untouched bytes | WIF, JSON drawdown and float reports |
| [Garment patterns](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/garment.md) | Change supported Sandy waist, length and allowance values; regenerate and validate pattern pieces | SVG, JSON geometry and manifest |
| [Packaging labels](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/packaging.md) | Revise approved label copy, position and size; validate the candidate PDF against the approval specification | PDF, JSON evidence |
| [Stained glass](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/platforms/stained-glass.md) | Scale a two-piece panel, move its shared seam and reassign an existing material within area limits | SVG, DXF, JSON area and validation reports |
| [Quilting](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/tasks/quilting.md) | Check cutting counts and fabric purchases for two sizes, resize one and validate the kit | Findings and JSON cutting kit |
| [Subtitles](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/tasks/subtitles.md) | Retime Korean and English tracks after one or more video cuts and review each crossing cue | Two SRT files and a JSON report |
| [Stage lighting](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/tasks/lighting.md) | Match an MVR design to a venue patch and flag unresolved fixtures or DMX overlaps | Review JSON and verified CSV |

The domain architecture is broader than these first supported profiles. Check the input constraints, prerequisites and unsupported tasks in the index, then read the selected version's capability card. Each platform has its own local domain state and JSON CLI. The external agent chooses the operations and recovery steps.

Install the verified archives for [subtitles](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.8), [quilting and lighting](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.7), [weaving](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.6), [stained glass](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.5), [publishing](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.4), or [garment and packaging](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.3). Use the manifest and checksums listed for the selected package. Distribution is through GitHub Releases under Apache-2.0, with third-party notices in each package.

[Verification records](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/3c05c641128766cecb112a0cf1b79c534e4209f9/docs/verification-alpha4.md) distinguish source CI, public archive installation, old-state handoff and fresh supplied-package consumers. [The publishing alpha 3 defect and separate alpha 4 recheck](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/3c05c641128766cecb112a0cf1b79c534e4209f9/docs/alpha4-consumer-results.md) remain documented. Independent discovery, voluntary selection and adoption require their own evidence.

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
