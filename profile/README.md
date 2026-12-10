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

The domain architecture is broader than these first supported profiles. Check the input constraints, prerequisites and unsupported tasks in the index, then read the selected version's capability card. Each platform has its own local domain state and JSON CLI. The external agent chooses the operations and recovery steps.

[Alpha 3 packages and checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.3) are distributed through GitHub Releases under Apache-2.0, with third-party notices in each package. [Verification records](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/docs/verification-alpha3.md) distinguish source CI, public archive installation, supplied-package workflows and the separate public discovery experiments. Independent discovery, voluntary selection and adoption require their own evidence.
