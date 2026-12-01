---
title: The fgtools command
section: production
order: 305
summary: The command of the Font.Garden source tools, and the make targets that call it.
introduction: "The tools of all Font.Garden fonts are in one Python package, <a href=\"https://github.com/fontgarden/fgtools\">fgtools</a>, with one command, <code>fgtools</code>. A source repository pins the package to a commit and calls it from its Makefile. Change a general tool in the package and not in a font repository."
background: [tools, sources]
next: [build, qa]
---

## Location of a project

A project is a directory that contains `sources/config.yaml`. The command uses the current directory or the nearest parent with that file. The masters are the `<source>` elements of the designspace, or the single UFO that `config.yaml` names.

Most tools only read the UFO sources. These commands change them, and say so: `fgtools edit`, `fgtools customize`, `fgtools draft-grade`, and `fgtools place-anchors`, `fgtools build-accented-letters`, `fgtools draft-weights` and `fgtools draft-optical-size` with `--write`.

## Commands

| command | make target | use |
| --- | --- | --- |
| `fgtools status` | `make status` | Writes `STATUS.md` from the mark colors. |
| `fgtools queue` | `make queue` | Ranks the glyphs that most composites wait on. |
| `fgtools check-design` | `make check-design` | Checks glyphs against the grid and the stroke targets, and their color in text against the reference fonts. `--ready` lists the composites that can be green. |
| `fgtools report-grid-levels` | | Counts the points on the 8-unit grid, on the 2-unit grid only, and off both, by script and mark color. |
| `fgtools check-accents` | | Lists the accented letters whose mark is not where the other accented letters predict. |
| `fgtools place-anchors` | | Adds the accent anchors that are missing on the base letters and the marks. Writes only with `--write`. |
| `fgtools build-accented-letters` | | Adds the accented letters of a set as purple composites. Writes only with `--write`. |
| `fgtools render-accent-proofs` | | Draws each accented letter beside the reference fonts and measures it against them. |
| `fgtools evaluate-accent-placement` | | Tests the accent placement methods on compiled fonts. |
| `fgtools check-changes` | `make check-changes` | Compares the sources with a base revision. |
| `fgtools lint-glifs`, `lint-curves` | | Structural faults and curve faults. |
| `fgtools build` | `make build` | Builds the fonts with the gftools builder and fontc. |
| `fgtools diff` | `make diff` | Compares two builds with diffenator3. |
| `fgtools qa` | `make test`, `make test-google-fonts`, `make test-fontgarden` | Runs the Fontspector checks: all of them, or the Google Fonts checks or the Font.Garden checks only. |
| `fgtools render` | `make render` | Draws glyphs large in one picture: the change, the filled glyph, its points, other glyphs of the project and the reference fonts. An agent reads the picture before and after every edit. Below each glyph, it shows the glyph in a block of text, sharp and blurred. The same block in a reference font is adjacent, for a comparison of the text color. |
| `fgtools render before.ttf after.ttf --word 'Virtua Grotesk' --thickness-reference 192` | | Compares static instances in one shaped word. Runebender samples each glyph at 512 cells per em in both the editor and the proof. Kerning and shaping position the measured glyphs. The center of the heatmap is a stroke width in the first font’s units. Set `RUNEBENDER_THICKNESS_REFERENCE=192` and turn on Thickness in Runebender to use the same scale. Add `--reference-picture sample.png` for a screenshot of the same line beginning with a flat capital. |
| `fgtools measure-picture` | | Measures the glyphs in a picture of one line of text, for example a screenshot of another font that the designer gives as an example: width, top, bottom and strokes, in cap heights and H stems. |
| `fgtools edit` | | Changes a glyph with a calculated operation: an edge moved to a coordinate, the sidebearings, or a mirrored copy of a donor. It marks the glyph purple and refuses a green glyph. |
| `fgtools check-repository` | `make test` | Checks that each tracked file has a place in the layout. Checks that each file and each `make` target that a document names exists. Checks that a `## Contents` chapter lists the chapters of its document. |
| `fgtools media` | `make media`, `make copy-format` | Renders the marketing media of the project: each format on each of its canvases, as images, carousels and video. Every picture is laid out on the lattice of the typeface and checked before DesignBot draws it. `make specimen` runs it with `--specimen` and writes the print specimen, and `make proof` runs it with `--proof` and writes the print proof. Each is one PDF of A4 pages. The canvases and the default formats are in fgtools. The brand of the font and the formats of this font only are in the project. |
| `fgtools proofs` | `make proofs` | Writes Print and Full proofs, each clean and with a red grid, and a local index at `output/proof/index.html`. Optional page names select the diagnostic pages in Full. |
| `fgtools index` | `make index` | Indexes the finished proofs, specimen, marketing media and family pages at `output/index.html`. It reads existing files and can also run before the first render. |
| `fgtools workflow-status` | | Checks each project’s requirements, installed Git revision and media catalog against the template. |
| `fgtools site` | `make site` | The command packages existing proofs, family pages, specimen and media with their shared index in `output/site/`. Use `make release-site` to render the collections before packaging. |
| `fgtools proof-web` | `make proof-web` | Serves the font beside the reference fonts in a browser. |
| `fgtools draft-weights` | `make masters` in Virtua Grotesk | Drafts the masters of more weights, for example Thin and Black, from two masters and the stroke targets in `CONTEXT.md`. Writes to `output/weights/`. With `--write`, updates the calculated glyphs of these masters in `sources/` and keeps the glyphs that a person corrected. |
| `fgtools draft-optical-size` | `make masters` in Virtua Grotesk | Drafts the masters of the large optical size from the masters of the small one, with the spacing rule in `CONTEXT.md`. Writes to `output/optical-size/`, and to `sources/` with `--write`. |
| `fgtools draft-grade` | | For a project with a grade axis. Drafts the masters of the grade axis into `sources/`: the outlines of a nearby weight on the advances of this weight. |
| `fgtools corrections` | | Lists the reviews of purple drafts from the Git history. |
| `fgtools evaluate-drafting` | | Tests a drafting method on held-out green glyphs. |
| `fgtools fetch-reference-fonts` | `make reference-fonts` | Downloads the shared OFL reference fonts from Google Fonts. |
| `fgtools customize` | `make customize` | Renames a project made from the template. |
| `fgtools install-tools` | `make setup` | Installs the pinned fontc and Fontspector binaries, and compiles the pinned DesignBot. |

`fgtools COMMAND --help` lists the arguments of a command. The full reference is the [README of fgtools](https://github.com/fontgarden/fgtools#commands).

For a straight stroke, add `--edge-track GLYPH X1 Y1 X2 Y2` to the word proof. Choose a start inside the stroke and an end toward its join, in the first font’s units with y increasing upward. The track direction sets the normal for each cut. The proof draws the contacts and writes the sampled widths, endpoints and font hash to JSON beside the PNG. Measurement stops when the original straight edge pair ends. An agent can compare the valid run to a related stroke, then inspect the filled word to judge the join.

## The pin

`requirements.txt` of a source repository pins fgtools to a commit. To use a newer version, change the commit in `requirements.in` and `requirements.txt`, then run `make setup`. The template’s setup recipe compares the installed commit with the pin and reinstalls fgtools when they differ. Two commits can both report version `0.1.0`.

If an older family uses its own setup recipe, install its updated requirements as usual. Then refresh fgtools and its tool binaries.

```sh
pin=$(sed -n '/^fgtools @ /p' requirements.txt)
.venv/bin/python -m pip install --no-deps --force-reinstall "$pin"
.venv/bin/fgtools install-tools
```

Check the commit shown by pip against the one in the lockfile, then check that the proof command is available.

```sh
grep '^fgtools @ ' requirements.txt
.venv/bin/python -m pip freeze | grep '^fgtools @ '
.venv/bin/fgtools index --help
```

See [Update an existing family](/docs/start/#update-an-existing-family) for the proof and site targets.

## A change to a tool

1. Change the shared command, renderer or index layout in fgtools and run its tests. A family owns its sources, brand, samples and custom proof code. Its Makefile calls the shared command. This lets one layout fix flow through a pin update.
2. To try a layout edit in several families, use their existing environments and point Python to the working copy of fgtools. Run this from the parent directory of the three checkouts, or set the paths to your own checkouts. Each family must have the new `index` target. Each call refreshes that family's `output/index.html` from the proofs and media already on disk.

   ```sh
   tools_dir=$(cd fgtools && pwd)
   PYTHONPATH="$tools_dir" make -C blocksync index
   PYTHONPATH="$tools_dir" make -C virtua-grotesk index
   ```

   Open both pages and check the family-specific links. Test a fresh project from the template as well. Render one format, then confirm that the page still links the other existing files.
3. After the shared revision is available, pin the tested commit in both template requirements files. Bring that pin into family repositories as they are updated. Use the [existing-family procedure](/docs/start/#update-an-existing-family) to preserve each family’s work.
4. From a project with the new tools installed, audit the checkouts you want to compare. Supply the paths for your machine. The command reads the pins and inspects each project’s virtual environment.

   ```sh
   .venv/bin/fgtools workflow-status --template ../font-project-template ../blocksync ../virtua-grotesk
   ```

   A match requires both requirements files, an installed distribution from the expected Git repository and commit, and intact shared layouts with valid family registrations. Missing environments and editable installations are reported. If the template has a virtual environment, its installed catalog is compared too. Check each family's packaged index and custom links after an update.
5. Update the chapter of this guide that describes the command.
