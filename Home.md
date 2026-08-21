# Specnaut

**The documentation lives at [specnaut.com](https://specnaut.com).**

This wiki is not the canonical source and is no longer generated from the
repository. It is kept as a pointer so that links to it still lead somewhere
true.

| What you want | Where it is |
| :--- | :--- |
| Install, commands, harnesses, agents | [specnaut.com](https://specnaut.com) |
| Machine-readable docs for an LLM | [specnaut.com/llms.txt](https://specnaut.com/llms.txt) |
| What changed between releases | [CHANGELOG.md](https://github.com/specnaut/specnaut-cli/blob/main/CHANGELOG.md) |
| Upgrading across a breaking change | [UPGRADING.md](https://github.com/specnaut/specnaut-cli/blob/main/UPGRADING.md) |
| Contributing | [CONTRIBUTING.md](https://github.com/specnaut/specnaut-cli/blob/main/CONTRIBUTING.md) |
| Issues and discussion | [Issues](https://github.com/specnaut/specnaut-cli/issues) |

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/specnaut/specnaut-cli/main/install.sh | bash
```

Then, in any project:

```sh
specnaut init --here
```

## Why this page is short

These pages previously carried a full copy of the documentation, synced from
the repository by a workflow that no longer exists. The copy stopped being
updated and kept answering — under the project's former name, pointing at its
former repository, describing an install path that only still resolves because
GitHub redirects renamed repositories.

A second source of documentation is only useful while something keeps it
honest. Nothing did, so it now points at the one that is maintained.
