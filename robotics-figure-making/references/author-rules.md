# Author's figure rules

These are the author's own rules, collected from explicit instructions between 2026-11-17 and 2026-11-25. They are personal choices, not rules of the figures4papers house style that this fork started from. Where a rule here disagrees with another file in `references/` (font size 16 to 24, ultra-wide canvases, legend panels, value labels above bars, hidden x ticks), this file wins. A project `CLAUDE.md` or an instruction in the conversation wins over this file.

Each rule carries the date the author gave it. When the author changes a rule, edit the rule here and keep the date of the change.

## 1. Hard rules for every paper figure

| Rule | Value | Date |
|---|---|---|
| Tool | Python only, for data processing and for plotting | 2026-10-14 |
| Font | Arial, 10 pt, for all text (titles, axis labels, ticks, legends) | 2026-11-19 |
| Smaller text | 6 pt, only for exceptions the author approved by name (circled part numbers, node labels inside a dense map) | 2026-11-19 |
| Width | Set by the target journal (Section 1.1). IEEE is the default: 245 pt for one panel across, 490 pt for two or more panels across | 2026-11-25 |
| Legend | Above or below the axes, never inside the data area. One legend location per figure | 2026-11-17 |
| Added text | None beyond axis labels, tick labels and a legend, unless the author asks. No titles, captions, footnotes, value labels or annotations | 2026-11-17 |
| Panel letters | Bold A, B, C, ... outside the top-left corner of every panel | 2026-11-18 |
| Layout | Tight. No loose white space between panels, legends and margins | 2026-11-18 |
| Greyscale | Every figure must read from a black-and-white printer | 2026-11-17 |
| Colour vision | Every figure must be colour-blind safe | 2026-11-17 |
| Colour roles | One colour per recurring variable, the same in every figure, and never reused for anything else | 2026-11-19 |
| Reuse | A result shown in one figure does not appear again in a later figure. Flag duplicates | 2026-11-18 |
| Glyph style | One glyph style inside a figure. A panel added to an existing figure takes that figure's arrows, loops, boxes and colours, not the style of another figure | 2026-12-07 |
| Schematic states | A pathway that is not activated is a dashed line in its own colour, not grey. Module boxes stay white unless the author asks for a fill | 2026-12-07 |

### 1.1 Figure width by journal (author, 2026-11-25)

The width comes from the target journal. Identify the journal first (project `CLAUDE.md`, manuscript class file, or the author's request). Use the IEEE row when no journal is named. For a journal that is not listed, take the widths from its current author instructions and add a row here.

| Journal family | One column | Wider | Full width | Status |
|---|---|---|---|---|
| IEEE (T-RO, RA-L, ICRA, IROS) | 245 pt | | 490 pt | Author's rule, 2026-11-17 |
| AAAS (Science, Science Robotics, Science Advances) | 5.7 cm = 162 pt | 12.1 cm = 343 pt | 18.4 cm = 522 pt | From memory. Verify against the current AAAS instructions before the first figure |
| Science Robotics | 3.5 in = 252 pt | 5.0 in = 360 pt | 7.3 in = 525.6 pt | Read from the Science Robotics instructions for authors on science.org, 2026-11-25. Author's height limit for a full-width figure: 30 to 35 % of the page (about 238 to 277 pt on US letter) |
| Pneu-rons manuscript (author's rule, 2026-11-25) | | | 468 pt = 6.5 in | The author's reference is the width in the compiled manuscript PDF, not the journal maximum: figures sit at `\linewidth` = 468 pt in `main.pdf`. Build at that size so the figure prints 1:1. In any project, measure the placed width in the current manuscript PDF before choosing a width |
| Nature Portfolio | 89 mm = 252 pt | | 183 mm = 519 pt | From memory. Verify before the first figure |

- In matplotlib the width in inches is `points / 72`.
- The panel rule carries over to every journal: one panel across takes the one-column width, two or more panels across take a wider width.
- Font, legend, text, panel-letter, layout and colour rules do not change with the journal unless the author says so.
- Put the chosen widths in the project theme module (`W1`, `W2`, and `W3` for a three-width journal), so every figure script reads the same values.
- When a paper moves to another journal, change the widths in the theme module and regenerate. Do not rescale exported images.

**Readability comes before the size rules (author, 2026-11-25).** If 10 pt text cannot fit without text overlapping or crowding, use the text sizes of the original figure and its artboard size, and let the manuscript scale it. Never deliver a build with overlapping text. If a change cannot be made cleanly, keep the previous version and say so. Measure the placed width in the manuscript PDF to judge print size; do not rebuild an approved layout at a smaller size.

**Titles inside panels: author-approved exception for the Pneu-rons paper (2026-11-25).** Short titles inside panels stay where the author has them (Fig. 5 D, F, G; Fig. 6 D, E; Fig. 3 A, B). Do not remove them or move them to the caption there. The legend rule still holds: a legend goes outside the data area (applied to Fig. 5 C).

Caption information (data source, what bars and bands represent, which cycles were averaged) goes in the reply or an accompanying note, not in the image.

## 2. Colour and encoding

- Colour maps change lightness monotonically with the value. No blue-white-red diverging map for a one-sided quantity.
- Preferred sequential map: near-white at zero darkening to one deep hue. The author finds YlOrRd and YlGnBu unattractive.
- Colour maps are drawn in stepped bands, not a smooth gradient (2026-11-20). Colour-bar ticks include the end value.
- Exception given by the author on 2026-11-25 for the Pneu-rons regime maps (manuscript Fig. 3): use a continuous colour transition there. The colour shows the mapped quantity (recovery ratio R); the regions (saturation, extinction, stable oscillation) must still be clearly distinct, and the stable region keeps its own device (hatching). A two-sided scale with a pale centre is acceptable in that case because R has a working band in the middle: one hue for too low, another for too high, the high end darker so the sides differ in greyscale. Whether this replaces the stepped-bands rule in other projects has not been stated; ask before applying it elsewhere.
- Every line series also differs by line style or marker.
- Vibration comparisons: solid for off, dashed for on.
- Bars: a hatch carries the condition as well as the colour.
- Check before delivery: convert the PNG to greyscale and confirm each series is still distinguishable.

```python
from PIL import Image
Image.open("fig.png").convert("L").save("fig_grey.png")
```

## 3. Data shown

- Line plots: mean over the steady cycles with a transparent band from the smallest to the largest cycle.
- Bar charts: capped error bars from cycle minimum to cycle maximum around the cycle mean. No scatter dots.
- Preferred bar form for travel: horizontal travel-budget bars, one row per condition.
- Every angle carries a degree sign, including in legend labels.
- A condition such as fin size goes in a panel title ("40 mm fin"), not in the x label. This panel title is the one approved exception to the no-title rule.
- Each panel supports one stated conclusion. Cut panels and conditions that do not.

## 4. Workflow

1. Import the project theme module and call its `apply()` before plotting. Do not hard-code colours or sizes in a figure script.
2. Before replacing a figure script, save a versioned copy next to it (`name_v2_short_description.py`).
3. Save PNG and PDF. A figure export is a flat folder of PNGs named `<name>.png`, with no number prefix.
   **Every export also writes a JPG (author, 2026-12-08):** `<name>.jpg`, white background, 450 ppi at the final figure width. Flatten transparency on white before saving, because JPG has no alpha channel and a transparent PNG turns black. Render at `dpi=450` from the figure at its final size (Section 1.1). Do not rescale another export. Keep chroma subsampling off so thin coloured lines keep their colour.

   ```python
   fig.savefig(stem.with_suffix(".jpg"), dpi=450, facecolor="white",
               pil_kwargs={"quality": 90, "subsampling": 0, "optimize": True})
   ```
4. Move superseded outputs to `_superseded/`. Do not delete them.
5. Figures for internal discussion carry the `internal_` prefix and stay out of the manuscript and the manuscript to-do list.
6. Run the pre-delivery check in Section 7.

If a project has no theme module yet, start from this one.

```python
import matplotlib as mpl
FONT, FS, FS_SMALL = "Arial", 10, 6
W1, W2 = 245.0, 490.0          # pt, IEEE. Other journals: Section 1.1
def apply():
    mpl.rcParams.update({"font.family": FONT, "font.size": FS, "axes.titlesize": FS, "axes.labelsize": FS,
                         "xtick.labelsize": FS, "ytick.labelsize": FS, "legend.fontsize": FS,
                         "svg.fonttype": "none", "pdf.fonttype": 42})
# fig = plt.figure(figsize=(W1 / 72, height_in))
```

## 5. Slides and videos

These rules come from the supplementary video work on 2026-11-21 and 2026-11-24. Slides and videos are not bound by the 10 pt and journal-width rules, and they may carry explanatory text.

- A schematic states that it is a schematic, in the script docstring, and is never presented as data.
- A schematic carries a key for every symbol the viewer must decode: which line is which link, which marker is the center of mass.
- Direction of travel is shown by one plain arrow with a label.
- A colour or flicker that stands for a physical effect is named in the key (for example "Vibrating: reduced drag").
- When a video plays next to a plot of the same quantity, a moving cursor on the plot marks the current time.
- Theme colours keep their roles in slides and videos.

## 6. GM_swimmer project

Apply this section only in the granular swimmer project. The project `CLAUDE.md` is the authority if the two differ.

**Theme (`Figure/theme.py`, copied next to each figure script).**

| Role | Colour | Second cue |
|---|---|---|
| Body | blue `#0072B2` | solid line |
| Fins | orange `#E69F00` | dashed line |
| Always off (000) | grey `#4D4D4D` | solid, no hatch |
| Stroke-synced (111) | vermilion `#D55E00` | dashed, cross hatch |
| Always on (222) | purple `#CC79A7` | dotted, dot hatch |
| Body synced only (100) | sky blue `#56B4E9` | dash-dot, left hatch |
| Fin synced only (011) | yellow `#F0E442` | dash-dot-dot, right hatch |
| Fin size 20 / 40 / 60 / 80 mm | green-to-navy ramp | marker |
| Experiment / baseline / two-scale | black / grey `#999999` / wine `#882255` | line style |

**Terms in figures.**

- Patterns: "Always off", "Always on", "Stroke-synced", "Body synced only", "Fin synced only". Legends keep the capitals.
- Gait halves: "power stroke" and "recovery stroke".
- Travel per cycle: "advance", "back-slip", "total", "net displacement".
- Rotation: "yaw angle", positive to the right. Top-view paths: "forward position" and "lateral position, + = right".
- Force measurements: "drag experiment". Never "bench" or "tow".

**Angles.** Figures show the fin angle from −45° to 90° (paper angle = servo angle − 45). Data and analysis keep the servo angle. Use `Figure/angles.py` (`deg`, `rng`) for labels. A range with a negative start is written "−15 to 90°", otherwise "0–90°". The angle of attack in the drag experiment is not converted.

**Pauses.** Each pause is counted with the stroke it follows. Power stroke = power sweep + the pause after it. Recovery stroke = recovery sweep + the pause after it. No separate "Pauses" segment.

**Pyramid maps.** START × END maps are drawn as a right triangle (apex 90°, matplotlib aspect 0.5, x = window centre, y = amplitude), as a continuous surface in stepped colour bands, not as tiles.

**Data.** Robot data from 2026-11-13 on. When the same condition differs between test sets, name the test set in the note.

**Model claims.** Every statement about a prediction comes with an overlay of the measured and simulated trajectories.

## 7. Pre-delivery check

1. Width matches the target journal (Section 1.1) and the number of panels across.
2. All text is Arial 10 pt. Any smaller text is an approved exception.
3. No text beyond axis labels, tick labels, legend, panel letters and approved panel titles.
4. Legend sits outside the data area. Layout is tight.
5. The greyscale copy is readable. Colours come from the theme and keep their roles.
6. The reply states the data source, the cycles averaged and what the bars and bands represent.
7. The export holds a JPG with a white background at 450 ppi next to the PNG and PDF (Section 4, step 3).
