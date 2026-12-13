---
name: robotics-figure-making
description: >-
  Author's fork of scientific-figure-making for experimental robotics papers.
  Draws and revises publication-ready matplotlib figures (bars, trends, maps,
  multi-panel layouts), schematic slides and videos under the author's own
  rules: Arial 10 pt, figure width set by the target journal (IEEE 245/490 pt
  by default, AAAS and others from a width table), legend outside the data
  area, no added text, bold panel letters, tight layout, greyscale and
  colour-blind safe, fixed colour roles. Use for any paper, slide or report
  figure in the author's projects. Do not use for interactive dashboards or web
  viz (Plotly, Altair, Bokeh) or Illustrator/Figma-first infographics.
---

# Robotics figure making

This skill is a standalone fork of `scientific-figure-making` (figures4papers house style). It does not require or alter that skill. The author's rules replace the house style wherever the two differ.

Open `references/` only as needed; do not preload every file. Start from the table below, then follow links inside the document you opened (and into `figure_*` code via [references/demos.md](references/demos.md)) instead of loading the full reference set up front.

## Author's rules come first

Read [references/author-rules.md](references/author-rules.md) before drawing or revising any figure. It holds the author's own rules (Arial 10 pt, width set by the target journal, legend outside the data area, no added text, bold panel letters, tight layout, greyscale and colour-blind safe, fixed colour roles) and the pre-delivery check. Where that file disagrees with the house style in the other references, that file wins. A project `CLAUDE.md` or an instruction in the conversation wins over both.

When the author gives a new figure rule or changes one, update `author-rules.md` with the date.

## When to load this skill

- Matplotlib figures for **papers, slides, or reports** that must match **this repo’s publication look** (fonts, palette, spines, legends, export).
- Requests involving **grouped bars, trend lines, heatmaps, multi-panel grids**, or **PDF/SVG/high-DPI** output in a scientific-figure context.
- References to **figures4papers** `figure_*` projects or “same style as the repo figures.”

## When not to load

- **Plotly, Altair, Bokeh**, or other interactive / web-first plotting.
- **EDA-only** plots where seaborn or pandas is enough until there is a publication target.
- Primary workflow is **3D, GIS**, or **non-matplotlib** tooling.
- **Illustrator / Figma–first** layout or infographic (not matplotlib data plots).

## Related files

| File | Open when |
|------|-----------|
| [references/author-rules.md](references/author-rules.md) | Always, first. Author's rules, project theme, slide and video rules, pre-delivery check |
| [references/tutorials.md](references/tutorials.md) | End-to-end walkthroughs (bar, trends, heatmap) |
| [references/api.md](references/api.md) | Function signatures, `PALETTE`, validation rules |
| [references/common-patterns.md](references/common-patterns.md) | Layout patterns, legend panel, print-safe bars |
| [references/design-theory.md](references/design-theory.md) | Typography, export policy, palette rationale |
| [references/demos.md](references/demos.md) | Canonical `figure_*` demo links in figures4papers |
