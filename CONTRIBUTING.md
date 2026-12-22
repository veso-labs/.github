# Contributing to VESO

VESO publishes findings that other people can reproduce. Every claim must point to an exact command and an observed result.

## Ways to contribute

1. Open a **Reproduction attempt** issue when a finding worked or failed on your hardware.
2. Open a **New finding** issue when you have a result that is not in the catalog.
3. Open a **Hardware report** issue when you have a new GPU, driver, backend, or model result.
4. Open a pull request for a finding directory or engine change.

## Evidence rules

Every finding must contain these items:

- The exact model, file, size, license, and SHA-256 when available.
- The commit hash of the engine or test code.
- The GPU model, backend, driver, and Vulkan or ROCm version.
- The exact command line and the context or batch settings.
- Raw logs or measurement files.
- The status: `preliminary`, `replicated`, `negative`, or `retracted`.

Do not infer a format from a model name. Check the file header, tensor types, and metadata.

## Agent-assisted contributions

VESO recommends [ICM](ICM.md) for agent-facing documentation in new workspaces. ICM uses an entry file, a context file, source references, and short linked pages. The layout keeps the loaded context small. A reader can open the cited source before trusting a page.

Findings do not need ICM. Use the finding template and the evidence rules above.

## Pull requests

A pull request must explain what changed and how the contributor tested it. Keep one finding or one code change in each pull request. Do not add model weights to a repository. Link to the model page and record the license.

## Privacy and security

Do not commit secrets, tokens, private hostnames, personal file paths, or privileged recovery scripts. Report a vulnerability through GitHub private vulnerability reporting. Do not open a public issue.

All contributors must follow the [Code of Conduct](https://github.com/veso-labs/.github/blob/main/CODE_OF_CONDUCT.md).
