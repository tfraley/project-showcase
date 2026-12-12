# Ink

**A focused native Markdown reader for Mac.**

Ink opens Markdown as a readable document, with source inspection, folder navigation and Finder Quick Look support. It deliberately keeps editing in the user's chosen editor.

## The problem

Reading a README should not require opening a full development environment or importing documents into a notes database. Finder previews and the main app should present the same document clearly.

## Engineering focus

The project combines a native Mac shell with local Markdown-rendering resources and a Quick Look extension. Bundled renderer assets reduce dependence on a remote rendering service. Document handling, rendering, app packaging and extension behavior remain separate implementation and verification concerns.

## Recorded state

Local records describe a TestFlight upload and the live product page offers the Mac beta. The same records leave installed-beta and Finder Quick Look checks open. That distinction is retained here rather than treating a successful archive as proof of every installed workflow.

No bundled fonts, renderer libraries, signing configuration or document content is redistributed in this case study.

[Public product page](https://ink.thomas-ed3.workers.dev)

[Back to the full catalog](../README.md)
