---
title: Proofs and media
section: production
order: 330
summary: The proof review index, print specimen and marketing media of a font, with their layout system.
introduction: "A project from the template has one review index for its proof PDFs, print specimen, images and animations. Each picture uses the lattice of the typeface for its layout, and a checker examines each layout before DesignBot draws it. Git does not track a rendered file."
background: [build, qa]
next: [learning]
---

This chapter is a specification. The column State says what is built. Where it says "planned", the chapter is correct and the tool is not finished.

## The outputs

| Output | Reader | Command | State |
| --- | --- | --- | --- |
| Combined review index | The designer | `make index` | Index of finished outputs |
| Print and Full proofs, clean and with grid | The designer | `make proofs` | Four PDFs and a local index |
| Individual proof | The designer checking selected pages | `make proof`, which runs `fgtools media --proof` | PDF |
| Print specimen | A reader, on paper | `make specimen`, which runs `fgtools media --specimen` | Built |
| Marketing media | The public, on social platforms | `make media`, which runs `fgtools media` | Built, 17 formats |
| Technical images | A reader of a README or an article | The format `glyph` of the media | Built, 1 format |
| All of them | GitHub Pages | `make site`, which collects the rendered files with `fgtools site` | Built |

DesignBot draws the proofs, specimen and media. A glyph looks the same in the proof, in the specimen and in a video.

## The combined review index

Open `output/index.html` to see proofs, the print specimen, images, carousels and animations. Shared Font.Garden layouts and family layouts have separate groups. Each finished edition opens directly from the index. `make index` refreshes the page from the files on disk.

**Current** means the edition matches its recorded inputs. An **Older preview** is still available after its inputs change. **Unverified preview** marks an edition whose inputs cannot be verified. **Missing** means the configured edition has yet to render, and **Retired** marks a saved edition removed from the catalog or the list of canvases. Rebuilding one edition leaves the other previews available.

Serve the whole output directory for a local HTTP preview.

```sh
python3 -m http.server 8770 --bind 127.0.0.1 --directory output
```

Open `http://127.0.0.1:8770/`. The same layout appears in the collected site at `output/site/index.html`.

### Family proof sections

A family can keep its own reading proofs, browser views or other review assets. Its rendering command writes files under `output/` and then runs `fgtools index`. This example registers a browser proof and the font it loads in the family’s existing `documentation/media/brand.toml`.

```toml
[[review.sections]]
title = "Drawing review"
description = "Inspect spacing and letter pairs."
assets = ["proof/ReviewFont.ttf"]

[review.sections.links]
"proof/design.html" = "Letter pairs"
```

Paths start at `output/`. Use the actual names that the renderer writes. The shared index links completed pages, and `fgtools site` collects the family’s listed assets so those pages work in the packaged site. Standard proof filenames, the print specimen and rendered media are discovered automatically.

If the family already uses the standard PDF filenames for its own editions, keep those URLs and direct the shared renderer to its own folder. Add this table before the first `[[review.sections]]` and register the existing family PDFs as links in a section.

```toml
[review]
standard_dir = "proof/standard"
```

## The layout system

A layout is not drawn by hand. It is placed on the lattice of the typeface, with the numbers of the `[layout]` block of `CONTEXT.md` of the project.

| Rule | Value in a font with an em of 1024 units |
| --- | --- |
| The module is the large step of the design grid | 64 pixels |
| Every position is a multiple of the unit | 8 pixels |
| The live area of a canvas is a whole number of modules. The margin is the remaining area | 1080 x 1350 has 16 x 20 modules |
| The text area is the live area less one module on each side, inside the safe area of the platform | 14 x 18 modules |
| Type sizes double | 32, 64, 128, 256, 512, 1024, and 24 for labels. The print page has one size more, 16 pixels, which is 8 points on paper. |
| The cap top of a line stands on a module line, and its start on a column line | |
| A text is chosen to fit its measure. The size never changes to make a text fit. | A word at 256 pixels fills 99% of the measure |
| One label size, one line weight, two inks and one accent | |

At an em of 1024 pixels, 1 pixel is 1 unit of the font. The grid of such a picture is the grid of the drawing.

### The parts

| Part | Place | Work |
| --- | --- | --- |
| Lattice | `fgtools/media_layout.py` | Gives each canvas its live area and its text area |
| Typesetter | `fgtools/media_layout.py` | Measures text in the font with HarfBuzz, fits a word to a measure, breaks a paragraph into lines |
| Format | `fgtools/media_formats/`, one Python file for each. The pages of the print proof are in its folder `proofs/`. | Places type, rules and paths on the lattice. It never names a pixel. |
| Checker | `fgtools/media_layout.py` | Finds a size that is not on the scale, a position that is not on the unit and ink outside the text area. Also finds more than two weights or three sizes in a picture |
| Plotter | `fgtools/media_plotter.rs` | DesignBot draws the checked layout. It decides nothing. |

A layout with a fault is not written. The command names each fault and stops with an error.

## Location of each part

| Part | Place | Changes for each font |
| --- | --- | --- |
| The layout system, the default formats, the canvases, the word lists | fgtools | No |
| The numbers of the lattice | `CONTEXT.md` of the project, the `[layout]` block | Yes |
| The brand: the colors and the texts | `documentation/media/brand.toml` | Yes |
| The caption, the alternative text and the canvases of a format | `documentation/media/formats.toml`, optional | Yes |
| The texts of the proofs | `sources/proof-samples.toml`, optional. The web proof uses the same file. | Yes |
| A layout that only this font has | A Python file in `documentation/media/images/`, `carousels/` or `videos/`, optional. The folder says what the format makes. | Yes |
| The rendered files | `output/proof/`, `output/media/` and `output/specimen/`, which Git ignores | Not tracked |

A new project has `brand.toml` and inherits the catalog in its installed revision of fgtools. Keep shared motion and layout changes in fgtools. Set the family's colors, words, and preferred glyphs in `brand.toml`. Its `formats.toml` can set a layout's canvases, caption and alternative text while keeping the shared script.

A font at the start of its design has few glyphs, and the formats use what it has. The command omits a text with a character that the font does not have. A font that has no complete word shows the letters that it has. A picture never shows a system font.

## The canvases

| Canvas | Size | Text area in modules | Use |
| --- | --- | --- | --- |
| `portrait` | 1080 x 1350 | 14 x 18 | Feed image and carousel on Instagram, LinkedIn, X and Mastodon. The page of a LinkedIn document. |
| `vertical` | 1080 x 1920 | 11 x 14 | Instagram Reel and Story, and TikTok |
| `landscape` | 1920 x 1080 | 26 x 14 | Video and wide image on X, LinkedIn and Mastodon |
| `square` | 1080 x 1080 | 14 x 14 | A page or a profile that needs a square |
| `card` | 1200 x 630 | 16 x 6 | The link preview |
| `page` | 1684 x 1190, written at half size | 22 x 14 | The page of the print specimen: A4 landscape, dark ink on a light ground |

The platforms change their safe areas each year, so they are data in `fgtools/media_canvases.toml`. `fgtools media --lattice` draws the lattice and the text area on every picture.

## The formats

| Format | Kind | What it shows | State |
| --- | --- | --- | --- |
| `words` | Image | One word for each weight at 256 pixels. Each word fills the measure. | Built |
| `weights` | Image | One text at each weight, from the lightest to the heaviest | Built |
| `text` | Image | The line of the brand at 64 pixels and the description of the font at 32 pixels | Built |
| `scripts` | Image | One word in each script of the font | Built |
| `release` | Image | The name, and the facts of the font from the font file | Built |
| `link-card` | Image | The picture of a link | Built |
| `glyph` | Carousel | One glyph on the grid of its design, with the points of the drawing and the metrics | Built |
| `characters` | Carousel | The characters in cells of two modules, one group for each page | Built |
| `001` through `007` | Video | Seven independently editable motion studies. Each has a landscape, portrait feed and vertical edition. | Built |
| `type-reel` | Video | An 8.5-second type specimen for landscape, portrait feed and vertical Reels. Works with a single weight. | Built |
| `weight-axis` | Video | One text across the weight axis. A square moves on a line, a whole number of units in each frame. | Built |
| Features: the changed glyph in ink inside a gray word | Image | | Planned |
| Similar characters, for example I, l and 1 | Image | | Planned |
| Masters: the outlines of two masters with lines between matching points | Image or video | | Planned |
| Before and after: one glyph at two commits | Video | | Planned |

### Numbered motion studies

| Number | Motion |
| --- | --- |
| 001 | Two posters slide between the family signature and oversized initials. |
| 002 | Three bands exchange words in the supported scripts, all at one type size per canvas. |
| 003 | Eight horizontal strips slide together to assemble a pair of letters. |
| 004 | A rolling numeral and a ten-position register move in step. |
| 005 | Stacked impressions of one glyph rock beneath its colored face. |
| 006 | A moving nib traces the glyph contours, then the outline fills with ink. |
| 007 | A rotating type wheel stops on a glyph and shows it enlarged. |

Shared studies have three-digit IDs. Keep improvements to their layout and motion in fgtools. Study 002 also accepts a `plates` array in the family's `["002"]` table in `formats.toml`. Each plate holds the Latin, Arabic and Hebrew settings, then two Latin fallback words. Script coverage determines which settings appear.

For an original Python animation, put a script with a family-prefixed ID such as `myface-001.py` in `documentation/media/videos/`. Add the film's table to `documentation/media/formats.toml`.

```toml
[myface-001]
canvases = ["landscape", "portrait", "vertical"]
alt = "The family name moves between its narrow and wide forms."
```

To start a family film from a shared design, run `make copy-format FORMAT=002 AS=myface-001` (the shared command is `fgtools media --copy 002 --as myface-001`). The new ID lets both designs appear together. Copying a layout under its original ID deliberately replaces that design in the family.

After building the font, render a single edition and package the current index.

```sh
make media NO_BUILD=1 FORMAT=002 CANVAS=portrait
make site
```

A family film produced outside the Python layout system can keep its renderer and filenames. Register the source inputs and editions in `documentation/media/brand.toml`. Inputs are relative to the repository. Edition links are relative to `output/`.

```toml
[review.animations.virtua-001]
title = "Virtua 001"
inputs = ["documentation/media/x/animations/weight-axis.rs", "fonts/variable/VirtuaGrotesk[opsz,wght].ttf"]

[review.animations.virtua-001.editions]
"x/weight-axis.mp4" = "Clean"
"x/weight-axis-grid.mp4" = "Grid"
"x/weight-axis-crt.mp4" = "CRT"
```

After a successful encode, run `fgtools index --record-animation x/weight-axis.mp4` for the edition just written. Each edition then appears on the family review index and in the packaged site. A changed source input makes the previous render available for review until a new edition is ready.

## The print proof

Run `make proofs` from the project root and open `output/index.html`. Print and Full each come in two versions. Print gives you a light page with a family overview and reading samples the font can set. Full adds detailed checks on a dark background for screen review. The red-grid PDF of each has the same page sequence as its clean PDF, so you can check margins and alignment by page number. The index and PDF links work when you open the file directly.

The optional `PAGE` argument selects the extra diagnostic formats in Full. The individual proof command, `make proof`, also uses the page formats below.

Virtua Grotesk adds a project-specific Print Proof for reading. Each named weight has one page per script. The upper half sets a passage without diacritics and the lower half repeats the same words with the same line breaks. Arabic uses vowel marks, Hebrew uses vowel points, and the Latin sample uses English words that can take accents, such as “café” and “résumé”. Read across the two sizes to check weight and down the page to check mark placement. The Full Proof opens with these pages and continues with detailed checks.

| Page | What it shows |
| --- | --- |
| Facts | The format `release` |
| Character set | Every encoded character, one in each module |
| Sizes | One line at 128, 64, 32, 16 and 8 points, for each script and each master |
| Reading | A text at 8 on 12 points and at 16 on 24 points, for each script and each master |
| Spacing | Each letter between two straight and two round control letters |
| Kerning and figures | Pairs, words, default and tabular figures |
| Diacritics | Each letter with a mark beside its base letter |
| Weights and interpolation | The format `weights`, and the glyphs of the brand at 11 steps of the axis |
| Grade | The grade axis, for a font that has one |
| Lines | The short samples of fgtools and of the project |
| Arabic joining and Arabic marks | Each letter in its four forms, and each vowel mark on 12 letters |

A sample line that mixes a script from the left with a script from the right is left out: DesignBot sets a line in one direction.

The print specimen is the formats `release`, `text`, `words`, `weights`, `scripts`, `glyph` and `characters` on the `page` canvas, as one PDF.

## A part only

To render part of a proof, specimen or media set, give the relevant command a page, format or canvas.

| Wanted | Command |
| --- | --- |
| Refresh the review page from finished files | `make index` |
| The names of the formats, the canvases and the pages | `make formats` |
| Selected checks in Full, with the complete Print proof | `make proofs PAGE="spacing kerning"` |
| Some pages of the individual proof | `make proof PAGE="spacing kerning"` |
| Some pages of the print specimen | `make specimen PAGE=words` |
| One kind of media: `images`, `carousels` or `videos` | `make media FORMAT=videos` |
| Shared layouts using the family’s branding | `make media-generic` |
| Layouts supplied by the family | `make media-custom` |
| Some formats | `make media FORMAT="words glyph"` |
| One format on one canvas | `make media FORMAT=weight-axis CANVAS=landscape` |
| The technical image | `make media FORMAT=glyph` |
| The pictures with the lattice drawn on them | `make media LATTICE=1` |
| A family version alongside the shared format | `make copy-format FORMAT=002 AS=myface-001` |
| A family override of the shared format | `make copy-format FORMAT=words` |

A part of the proof or of the specimen is written to the file of the whole one. The render targets build the font first by default. With a current font build, `make media NO_BUILD=1 FORMAT=weight-axis CANVAS=portrait` renders just the portrait animation and refreshes the combined index. Existing proofs and other canvases stay available.

The last line of each command is `Open:` and the file to look at: the review page of the media, the PDF of the proof or the specimen, a picture or the diff report. Most terminals open the link with a Command-click.

## One render

A render is one file in `output/media/<folder>/<format>/`, named `<family>_<format>_<canvas>` with its extension. The folder is `images`, `carousels` or `videos`. An image is a PNG. A carousel is numbered PNG pages and one PDF, which is the document post of LinkedIn. A video is an MP4: H.264, 30 frames in a second, with a silent audio track.

Beside each render is a JSON record: the format, the canvas, the size, the caption, the alternative text and the commit of the sources. `output/media/index.html` shows every render on one page for review.

## Stages

| Stage | What happens | State |
| --- | --- | --- |
| 1. Compose | Each format places its elements on the lattice of each canvas | Built |
| 2. Check | The checker verifies each layout against the rules | Built |
| 3. Plot | DesignBot draws the layouts | Built |
| 4. Review | The designer reads the review page | Page built, approval planned |
| 5. Publish | Use `make site` to package the current files for review. CI runs `make release-site` for a full render and publishes `output/site/` on a published release or an explicit publish dispatch. Turn Pages on once in the settings of the repository, with the source "GitHub Actions". | Built |
| 6. Post | Posts with a caption, alternative text and a link for each platform, and a record of what was posted | Planned |

## Decisions of a person

- The words of the brand, and the glyphs to show.
- The approval of each render.
- The text of each caption. Alternative text for an image of text states the words, the typeface and the weight.
- The date of a release, and whether a draft glyph can be shown in public.

## Platforms

Each platform encodes a file again. The export for a platform follows from the canvas.

| Placement | Canvas | Export |
| --- | --- | --- |
| Instagram and TikTok picture | `portrait` | JPEG, sRGB, under 8 MB. Instagram accepts 20 pictures in a carousel. |
| LinkedIn, X, Mastodon image | `portrait` or `landscape` | PNG under 5 MB |
| LinkedIn document | `portrait` | PDF |
| Link preview | `card` | PNG or JPEG under 600 KB |
| Instagram Reel and Story, TikTok | `vertical` | MP4, 3 seconds or longer. A Reel can be posted again on TikTok without a change. |
| Video on X and LinkedIn | `landscape` | MP4 |

Mastodon encodes video at a low bit rate that damages thin strokes, so a still image is better there.

If the family has DesignBot scripts in `documentation/media/x/animations/`, run `make x-animation` for all scripts. To render one with existing fonts, use its filename without the `.rs` suffix, for example `make x-animation NO_BUILD=1 ANIMATION=weight-axis`. After rendering, the target refreshes the combined index with the finished `output/x/*.mp4` clips. The template also renders these scripts when making the full media set or running `make release-site`. Virtua Grotesk can further select `VARIANT=clean`, `grid` or `crt`. Its DesignBot script uses `renderer.set_crt(true)` for the CRT export.
