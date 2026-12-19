<div align="center">

<img src="pkgbuild/beamdown.svg" alt="Beamdown logo" width="112" height="112">

# Beamdown

**PowerPoint + LaTeX Beamer, but Markdown-driven, for the agentic era.**

<p>
<a href="https://beamdown.sergiogimenez.com"><img alt="Docs" src="https://img.shields.io/badge/docs-beamdown.sergiogimenez.com-3584e4?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
<a href="https://github.com/omacom/hype"><img alt="Forked from omacom/hype" src="https://img.shields.io/badge/forked%20from-omacom%2Fhype-555555?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/github/license/sergio-gimenez/beamdown?style=for-the-badge&color=3584e4"></a>
<br>
<img alt="GNOME, Adwaita" src="https://img.shields.io/badge/GNOME-Adwaita-4a86cf?style=for-the-badge&logo=gnome&logoColor=white">
<a href="https://beamdown.sergiogimenez.com/start/"><img alt="Qt 6.9+" src="https://img.shields.io/badge/Qt-6.9%2B-41cd52?style=for-the-badge&logo=qt&logoColor=white"></a>
<img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599c?style=for-the-badge&logo=cplusplus&logoColor=white">
<a href="https://beamdown.sergiogimenez.com/reference/"><img alt="Markdown-driven" src="https://img.shields.io/badge/Markdown-driven-241f31?style=for-the-badge&logo=markdown&logoColor=white"></a>
<a href="https://beamdown.sergiogimenez.com/agents/"><img alt="Agent skill included" src="https://img.shields.io/badge/agent%20skill-included-c64600?style=for-the-badge&logo=claude&logoColor=white"></a>
<a href="https://ko-fi.com/sergiogimenez"><img alt="Buy me a coffee on Ko-fi" src="https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF6433?style=for-the-badge&logo=kofi&logoColor=white"></a>
</p>

A presentation app for GNOME. Your agent drafts the deck in Markdown, following your<br>
brand guidelines. You finish it in a visual editor, and export to PDF or PowerPoint.

<em>Inspired by <a href="https://github.com/omacom/hype">Hype</a>, which DHH showed in his <a href="https://www.youtube.com/watch?v=vDjW_dRyKXY&t=3081s">Rails World 2026 opening keynote</a>.</em><br>
<em>Beamdown started as a fork of it and has since diverged too much to follow it, so it is now its own app.</em>

[**Documentation**](https://beamdown.sergiogimenez.com) ·
[Get started](https://beamdown.sergiogimenez.com/start/) ·
[Why Beamdown](https://beamdown.sergiogimenez.com/why/)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/editor-dark.png">
  <img src="docs/assets/editor-light.png" alt="The Beamdown editor: slides on the left, the slide in the middle, its Markdown below">
</picture>

</div>

## How it works

1. **Your agent drafts.** Run `beamdown skill install` once. From your notes and a `BRAND.md` with your colors, type and rules, the agent writes `presentation.md`, checks it with `beamdown check` and looks at every slide.
2. **You make it yours.** `beamdown open` the draft and reorder, retype and restyle it, seeing each slide as you type. The agent can keep editing alongside you.
3. **You present.** Full screen with Presenter View, or export to PDF or PowerPoint.

See [Draft with your agent](https://beamdown.sergiogimenez.com/agents/) for an example `BRAND.md`, a prompt, and the deck it produced.

## Highlights

- **One Markdown file.** Slides are separated by `---`, with images and videos beside the file.
- **Beamer's toolbox.** Build steps with `. . .`, real LaTeX math, sections with a running header and slide numbers, and a PDF page per step.
- **A visual editor.** Live preview, drag-and-drop slides, an overview grid, find in every slide, and Markdown colored as you type.
- **At home on GNOME.** Follows your dark style and accent color, with six slide themes built in, from Adwaita to Metropolis and Beamer blue.
- **Diagrams and code.** Mermaid and SVG in the deck's colors and highlighted code, all kept as vectors in the PDF.
- **PDF and PowerPoint.** Present full screen with Presenter View, or export a file that looks the same anywhere.

## Write this, get slides

```markdown
---
title: "Why the radio dominates"
theme: metropolis
header: "Ops review · Q3"
---

<!-- hype: section="Context" -->

# Why the radio dominates

- Latency is **bound** by the air interface

. . .

- So the fix starts at the cell
```

<img src="docs/assets/example.png" alt="That slide, rendered with the metropolis theme" width="640">

## Install

Beamdown builds from source with Qt 6.9 or newer, FFmpeg and GNU source-highlight ([full list](https://beamdown.sergiogimenez.com/start/)):

```sh
git clone https://github.com/sergio-gimenez/beamdown.git
cd beamdown
./bin/build
./build/beamdown open examples/tour/presentation.md
```

## Where it comes from

Beamdown is inspired by [Hype](https://github.com/omacom/hype), the Markdown presentation app that David Heinemeier Hansson (DHH) showed in his [Rails World 2026 opening keynote](https://www.youtube.com/watch?v=vDjW_dRyKXY&t=3081s). It started as a fork of Hype. It has since diverged too much to follow upstream: a GNOME look, built-in slide themes, Beamer's toolbox and an agent-first workflow. So it is now its own app, though it still reads and writes Hype's file format, so a presentation opens in either. [Why Beamdown](https://beamdown.sergiogimenez.com/why/) tells the whole story.

Hype's history and MIT license come with the fork; see [LICENSE](LICENSE).
