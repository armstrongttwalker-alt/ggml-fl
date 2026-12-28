# ggml-fl Documentation

::::{admonition} Using ggml-fl docs with AI coding assistants
:class: tip flagos-llms-tip flagos-banner-en

This documentation provides [`llms.txt`](https://llmstxt.org/), a compact index for AI coding assistants. Add the URL below to Cursor, Claude, Copilot, or another tool that accepts documentation URLs:

```{raw} html
<div class="flagos-llms-banner">
  <code class="flagos-llms-url"></code>
  <button class="flagos-copy-btn" type="button">Copy URL</button>
</div>
```
::::

**[Getting Started](getting-started.md)**

- [Release notes](release-notes.md) — Version history of the backend, its providers and their acceptance results.
- [Overview](overview.md) — ggml-fl is an out-of-tree backend that builds against unmodified `llama.cpp`, built on FlagOS's unified multi-chip backend.
- [Getting Started](getting-started.md) — Requirements, build and install steps for the backend and its provider plugins, and a first run.
- [User Guide](user-guide.md) — Load the backend into stock llama.cpp binaries, configure it, test it and measure performance.
- [Reference](reference.md) — Measurement reports and investigation notes, with links to their upstream sources.

## Start here

::::{grid} 1 1 2 2
:gutter: 2
:class-container: flagos-home-grid flagos-home-grid-primary

:::{grid-item-card} Run a quick start
:link: quick-start
:link-type: doc

Build the host simulator, check device discovery and operator dispatch, then move to real hardware.
:::

:::{grid-item-card} Choose your target hardware
:link: supported-hardware
:link-type: doc

Review provider status, tested models and operator coverage before installing.
:::

::::

## Browse the documentation

::::{grid} 1 2 2 3
:gutter: 2
:class-container: flagos-home-grid

:::{grid-item-card} Install and configure
:link: install
:link-type: doc

Prepare the toolchain, build providers and configure runtime loading.
:::

:::{grid-item-card} Understand the architecture
:link: architecture
:link-type: doc

See how ggml-fl, llama.cpp and provider plugins work together.
:::

:::{grid-item-card} Test and measure
:link: testing
:link-type: doc

Run acceptance checks and understand the published performance results.
:::

::::

```{toctree}
:caption: Getting started
:maxdepth: 1
:hidden:

getting-started
quick-start
overview
requirements
install
```

```{toctree}
:caption: User guide
:maxdepth: 1
:hidden:

user-guide
features
runtime-configuration
supported-hardware
architecture
directory-layout
testing
performance
```

```{toctree}
:caption: Reference
:maxdepth: 1
:hidden:

reference
release-notes
release-notes-v010
```
