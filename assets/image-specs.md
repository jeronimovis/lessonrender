# Image specs

Shared rules for images in LessonRender, HomeworkRender and any later tool that uses the same `[img]` markup.

## Shapes

| Shape | Keyword | Ratio | Box height (`padding-top`) |
|---|---|---|---|
| Square | `square` | 1:1 | 100% |
| Tall | `tall` | 4:5 | 125% |
| Wide | `wide` | 7:4 | 57.143% |
| Original | `original` | the picture's own | none: the picture sets the height |

The photo fills the box and is cropped from the centre (`object-fit: cover`).

## Markup

```
[img photo.jpg]
[img photo.jpg wide]
[img photo.jpg tall right "Caption"]
[img logo.svg square left transparent]
```

- Keywords can go in any order and are not case-sensitive.
- Position: `full` (default), `left`, `right`.
- Shape: `square`, `tall`, `wide`, `original`. Leave it out for the automatic shape.
- `zoom`: lets students open the picture whole (see Zoom below).
- Several `[img]` lines in a row make a grid, as before.

## Choosing the shape

In order of priority:

1. **A written shape always wins.**
2. **Automatic:** once the image loads, the page measures its real ratio `r = width / height` and picks the closest shape:
   - `r < 0.894` → tall
   - `0.894 ≤ r < 1.323` → square
   - `r ≥ 1.323` → wide

   The cut-offs are halfway between the shapes on a ratio scale (√(0.8 × 1) = 0.894 and √(1 × 1.75) = 1.323), so each photo gets the shape that crops it least.
3. **Before the image loads, or if it is missing:** the position default.
   - `full` → wide
   - `left` / `right` → square

### Exceptions

- **Left and right:** the automatic choice picks only square or tall. A photo that would be wide becomes square, because a 7:4 box floated beside text is too thin. Writing `wide` still works.
- **Grids (several images in a row):** every image in the row uses the same shape, so the bottoms line up.
  - If any image in the row has a written shape, the row uses the first written shape.
  - Otherwise the row uses the shape most of its images get automatically. If it's a tie, it uses square.
  - Before the images load: square.

### Known cost

Ordinary landscape phone photos (4:3, r = 1.33) become wide and lose about a quarter of their height, from the top and bottom. To crop less, raise the square/wide cut-off (for example to 1.4). Don't change the ratio.

## Original

- Nothing is cropped. The picture is never stretched past its own size.
- Width follows the position, as in the table below (full width: up to 520px; beside the text: 42%, up to 300px). Height is at most 70% of the screen (`max-height:70vh`); 100mm in print. Print width at full width: 80mm.
- Auto never picks it. In the editor, when the automatic shape would cut off more than 30% of a single picture (for example a 3:1 graph in a 7:4 box), the Auto line suggests Original.
- In a row, each picture keeps its own height; they line up at the top.
- A missing original picture shows the dashed box in the wide shape.

## Zoom

- Off by default; one keyword per picture (`zoom`), a tick box in the editor.
- A round magnifier button (34px) sits in the bottom-right corner of the picture. Tapping the picture or the button opens a `<dialog>`:
  - the whole picture, never cropped, even when the page shows it cropped;
  - as big as fits (screen minus 32px across, minus 84px down for the caption), never bigger than the picture's own size;
  - white behind the picture, dark backdrop, the caption below, a ✕ in the top-right corner;
  - a tap anywhere or Esc closes it.
- Not printed. Labels: "Enlarge the picture" / "Ampliar la imagen", "Close" / "Cerrar".
- On phones the box is only as wide as the phone; students can pinch-zoom inside it.

## Sizes on screen

| Position | Square | Wide | Tall |
|---|---|---|---|
| `full` (centred) | max 520px wide | max 640px wide | max 400px wide |
| `left` / `right` | 42% wide, max 300px | 42% wide, max 300px | 32% wide, max 230px |
| grid | columns at least 170px wide (as now) | same | same |

On screens narrower than 560px, left and right images stop floating and follow the `full` sizes.

## Sizes in print

| Position | Square | Wide | Tall |
|---|---|---|---|
| `full` | 60mm wide | 80mm wide | 48mm wide (60mm tall) |
| `left` / `right` | 45mm wide | 45mm wide | 36mm wide |
| grid | 4 columns | 4 columns | 4 columns |

## Look

- **Corners:** 4px radius in every look, including looks whose other boxes have square corners.
- **Background while loading:** the look's `--slab` colour.
- **Transparent images** (`transparent`, `clear`, or any `.svg`): no background, no rounded corners, shown whole (`object-fit: contain`). The shape still sets the size of the box, and automatic shape still applies.
- **Missing image:** a dashed box in the default shape with the text "Cannot find *file* in this folder".

## Implementation notes

About 15 lines of CSS and 20 lines of JavaScript (around 1.5 KB). Built into HomeworkRender (homework page and editor) on 8 December 2026.

Built into LessonRender on 8 December 2026: index.html and the LessonRender copy inside editor.html (used for the preview and Save as HTML) got the same changes. The LessonRender editor's form covers single pictures only; a row of pictures is still edited as Markdown. Zoom labels are Spanish when the page's `lang` starts with `es`. The editor's thumbnail loads the picture from next to editor.html, or from the folder index.html opened if the browser already allows reading it.

**CSS:** the shape class sits on the wrapper (`.imgwrap` or `.imgrid`), and the box keeps the `padding-top` trick, which works in every browser:

```css
.sq{position:relative;padding-top:100%;overflow:hidden;background:var(--slab);border-radius:4px}
.wide .sq{padding-top:57.143%}
.tall .sq{padding-top:125%}
.sq img{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover}
.sq.transparent{background:none;border-radius:0}
.sq.transparent img{object-fit:contain}
.imgwrap.full{clear:both}
```

A full-width picture clears floats above it. Otherwise its box shrinks beside a floated picture while the padding keeps the full height, which stretches it.

**Parser:** `imgParts()` also reads `square` / `tall` / `wide`. A written shape goes in the wrapper's class (`imgwrap full wide`). With no written shape, the wrapper gets the position default plus a `data-auto` attribute.

**JavaScript:**

1. On each `img` load event inside a `[data-auto]` box, read `naturalWidth / naturalHeight`, pick the shape with the cut-offs above, apply the left/right exception, and set the class.
2. For a grid, wait until every image in the row has loaded or failed, then give the whole row the majority shape.
3. Images that are already loaded from the cache fire no load event, so check `img.complete` once after rendering.

**Editor:** Position and Shape are rows of buttons (Full width · Left · Right, and Auto · Square · Tall · Wide · Original). Zoom is a tick box on each picture's row, next to Transparent. Auto writes no keyword. A line under Shape says what Auto picked and the picture's ratio, and the thumbnails show the picture in its shape. The shape is written on every line of a row of pictures.
