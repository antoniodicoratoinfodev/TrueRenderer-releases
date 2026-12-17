<p align="center"><img src="assets/truerenderer-logo.png" width="135" alt="TrueRenderer"></p>

<h1 align="center">TrueRenderer</h1>

<p align="center"><a href="assets/readme-theme-standard.jpg"><img src="assets/readme-theme-standard.jpg" width="1000" alt="Grand Teton – Sunrise in the Develop workspace with white balance, Light controls and the filmstrip"></a></p>

TrueRenderer is a desktop workspace for choosing photographs, developing RAW files, retouching in layers and composing projects with text and shapes. The catalogue and edits stay on your computer. You can return to a photograph, compare versions and export a new file while keeping the original intact.

[Download the beta](#downloads) · [Explore the workspace](#explore-the-workspace) · [Browse the tools](#tool-gallery) · [Workspace themes](#workspace-themes)

## Downloads

<!-- macos-download:start -->

| Platform | Download | Version |
|---|---|---|
| **macOS · Apple Silicon** | **[Download for Mac — Installer PKG · 86 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.155-macos.20261217/TrueRenderer-0.2.9.6.155-macos-arm64.pkg)** | 0.2.9.6.155 · Beta |
| **Windows · x64** | **[Download for Windows — Installer EXE · 25 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.138-windows.20261204/TrueRenderer-0.2.9.6.138-Setup-x64.exe)** | 0.2.9.6.138 · Beta |

<!-- macos-download:end -->

Request beta access by email, then sign in to edit offline. [Contact TrueRenderer](mailto:truerenderer@gmail.com)

### Installation, release notes and checksums

Back up the catalogue and projects, then quit TrueRenderer before updating.

- **Mac** · On an Apple Silicon Mac running macOS 13 or later, open the PKG and follow the installation steps. Launch TrueRenderer from Applications. The beta uses an unsigned installer and an ad-hoc signed app without notarization.
- **Windows** · On Windows 10 or 11 x64, run the EXE installer and launch TrueRenderer from the Start menu. The beta installer is unsigned.

[Mac release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.6.155-macos.20261217) · [Windows release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.6.138-windows.20261204)

[Mac checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.155-macos.20261217/SHA256SUMS.txt) · [Windows checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.138-windows.20261204/TrueRenderer-0.2.9.6.138-Setup-x64.exe.sha256) · [All releases](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases)

## Explore the workspace

These screenshots show **TrueRenderer 0.2.9.6.155 on macOS**. The Mac update adds per-frame film development, editable text and shapes, PSD/PSB exchange and revised Standard previews. The Windows download remains at build 138. Click any screenshot to inspect it at full size.

[Browse and compare](#browse-compare-and-export) · [RAW and previews](#develop-a-photograph) · [Film](#develop-a-film-scan) · [Composition](#compose-a-layered-project) · [PSD and PSB](#exchange-psd-and-psb-files) · [Colour and masks](#sample-a-colour-on-the-photograph)

### Develop a photograph

Start in **Folders**. Use **Go to path…** to open a location, or **Search files and folders…** to find a photograph. The top bar switches between **Grid**, **Preview** and **Compare**. **Find tools** accepts English and Italian tool names. Drag a panel to rearrange the workspace or detach a tab to give the photo more room.

Choose a preview for the task at hand.

| Preview | When to use it |
| --- | --- |
| **Embedded** | Check the camera’s JPEG when a supported RAW contains one. Sensor white balance is unavailable in this view. |
| **Standard** | Browse a folder and adjust tone and colour on previews up to 2,048 pixels along the long edge. Zooming enlarges the available preview. |
| **Full** | Inspect focus, grain and small repairs at native resolution. Use **Full · this photo** to check one frame while keeping the rest of the folder in Standard. |

The preview choice leaves export resolution unchanged. **Settings → Performance** controls processing, display precision and how many editing states to keep. Cache settings let you manage the space used by rebuildable previews.

<a href="assets/readme-performance.jpg"><img src="assets/readme-performance.jpg" width="510" alt="Performance settings with photo history, display precision and processing controls"></a>

In **Develop**, choose a photo profile. On compatible files, **RAW rendition** offers **Photographic** and **Linear**. Set white balance with a neutral sample or adjust temperature and tint. Balance highlights and shadows, shape a point curve, then check crop, geometry, manual lens corrections, noise reduction and sharpening. Grain has separate strength and size controls.

Use **Before/After** to check a change. Copy selected adjustments to the rest of a series, or create a virtual copy to try a different treatment without duplicating the original file.

### Develop a film scan

With [TrueNegative for Mac](https://github.com/antoniodicoratoinfodev/TrueNegative-releases) installed, choose **File → Film scanning…**, mark the frames, then send the batch to TrueRenderer. The first import of each TIFF reads its capture record, including orientation, film base, white balance and per-frame development settings.

In **Film development**, choose **Auto color** to measure a colour negative, **Manual** to keep precise RGB ranges and a common contrast curve, or **Linear density** to control the density scale. For a curve-only inversion, choose **Positive** before reversing the endpoints. Keep the roll and its capture records together.

### Compose a layered project

<a href="assets/readme-alps.jpg"><img src="assets/readme-alps.jpg" width="1000" alt="The Alpi project in full screen, with a mountain illustration, type and an isolated group in a 20-layer stack"></a>

*The Alpi example combines a sunset, mountain shapes and editable type. The Layers panel shows the title and altitude inside the same group.*

In a raster project, choose **Layers → + Compose**. Add text, shapes, fills, adjustments and objects. Set type along a path or inside a box. Combine paths in a vector mask, add a gradient or pattern, then shape the edge with a stroke, shadow or glow.

- **Groups and clipping.** Group related layers, choose isolated or pass-through blending and clip a layer to the one below. Adjust fill opacity separately from layer effects.
- **Shared objects.** Edit the contents once to update every instance. Make an independent copy when one instance needs its own design.
- **Layer comps.** Save named variations of visibility, position and appearance. Switch between them to compare layouts without rebuilding the stack.
- **Saved channels.** In **Layers → Saved channels**, save a named selection to reload, invert or combine later. For print work, preview a spot plate on its own or simulate all plates together.
- **Stack adjustments and filters.** Apply a correction to the visible layers below it. Try colour balance, vibrance, a threshold, posterisation or a 3D LUT from a `.cube` file. Reorder editable filters, mask their effect and compare blur, sharpening, high pass and noise.
- **Project files.** Save as `.truerenderer` to keep editable settings, selections, masks and frequency bands. The advanced format can embed original RAW photographs.

### Exchange PSD and PSB files

1. Choose **File → Import PSD or PSB…**. Import supported layers and groups to continue editing, reconstruct compatible text, shapes and objects, or open the saved composite as one image to preserve its appearance. The import limit is 256 MiB.
2. Save the new project. Use **Compare with composite…** to check effects, edges and blending against the stored rendering. You can also extract the original PSD or PSB from the project.
3. In **Export**, choose PSD or PSB and select **Export layers…**. RGB copies support 8 or 16 bits per channel and 32-bit floating point in linear Rec.2020. Compatible CMYK stacks can retain their print separations and profile at 8 or 16 bits.

When a returned file matches the canvas dimensions, **Keep the open project as well** can retain the original layers underneath the new ones. Check hidden layers and metadata before exporting with attachments.

Keep the native project. Some features render as pixels or merge during exchange. Blends and colour can change when another application recomposes the layers. Check the exported copy before delivery.

### Sample a colour on the photograph

Move over the image to read the pixel in the RGB histogram. Open **Vectorscope → Adjust color**, sample the sky and drag its point on the scope. The radius controls how far the change reaches into neighbouring colours. Use **Before correction** to compare, then apply the correction as an editable layer.

<a href="assets/readme-vectorscope.jpg"><img src="assets/readme-vectorscope.jpg" width="880" alt="Adjust color showing a sampled sky colour, its target and the radius of the correction on Grand Teton in winter"></a>

### Select a range of tones

Choose **Mask** beside the histogram. Drag the inner handles to set the range that receives the full adjustment. The outer handles feather each edge. Switch between the photograph, the overlay and the mask on its own. Apply the mask and adjust the new layer.

<a href="assets/readme-histogram-mask.jpg"><img src="assets/readme-histogram-mask.jpg" width="880" alt="Four luma handles select midtones in the winter landscape, shown in pink"></a>

### Select and refine an object

Open **Tools → Adjustments → Automatic selection**. For a single detail, draw a guided box, mark the foreground and add a background stroke. Here the two strokes separate the summit from the blue sky. For portraits, the same workspace can select detected people and individual features. Use the brush to add or remove coverage before applying the mask.

<a href="assets/readme-automatic-selection.jpg"><img src="assets/readme-automatic-selection.jpg" width="880" alt="Guided box and foreground and background strokes around a snowy peak with the selection in turquoise"></a>

#### Refine the saved mask

Click the mask thumbnail in **Layers** and use **Fit mask** to inspect its boundary. Add or subtract with the brush or lasso. The overlay below shows where the saved Mountain peak layer acts.

<a href="assets/readme-edit-mask.jpg"><img src="assets/readme-edit-mask.jpg" width="880" alt="The saved mountain mask and its brush, lasso and edge controls"></a>

### Retouch light and texture

Use **Blur** to soften a layer, or **Denoise** to reduce luminance and colour noise. Check the result at native resolution before applying it to the whole frame.

Right-click the photograph with **Dodge and burn** selected to set brush radius, stroke opacity and exposure in stops. Choose a tonal range, then paint to lighten or darken. Hold Option on Mac or Alt on Windows to reverse a stroke. **Black & white check** helps judge volume while keeping colour in the output.

<a href="assets/readme-dodge-burn.jpg"><img src="assets/readme-dodge-burn.jpg" width="325" alt="Dodge and burn presets, exposure, tonal range and brush settings"></a>

In a raster project, **Frequency Separation** splits the visible image into independent tone and texture layers. Set the blur radius in source pixels and inspect the same detail in the 1:1 sample. **RGB** keeps colour detail in the high band. **Luminance** keeps the texture neutral.

<a href="assets/readme-frequencies.jpg"><img src="assets/readme-frequencies.jpg" width="325" alt="Frequency Separation showing Gaussian radius and the low and high samples from Avalanche Lake"></a>

#### After the split

Switch between **Before**, **Low**, **High** and **Recomposed**. **Retouch tone** and **Retouch texture** select the corresponding band for the next brush stroke.

<a href="assets/readme-frequency-bands.jpg"><img src="assets/readme-frequency-bands.jpg" width="325" alt="Project band views and shortcuts to retouch tone or texture"></a>

## Tool gallery

[Browse, compare and export](#browse-compare-and-export) · [Retouch and selections](#retouch-transform-and-draw-selections) · [Light and colour](#light-and-colour-adjustments) · [Layers and masks](#layers-and-local-masks)

### Browse, compare and export

#### Photo grid

Find photos by filename or keyword, rate them, apply colour labels and save favourites in albums. Smart albums update as frames match their filters. Switch to **Detailed list** to review metadata. Stack related photos, choose a cover or expand a stack to compare virtual copies. Folder monitoring can refresh selected locations and help relink missing originals.

<a href="assets/readme-grid-panel.jpg"><img src="assets/readme-grid-panel.jpg" width="1000" alt="Four National Park Service samples in the full-screen grid, with the selected photograph in Information"></a>

#### Compare

Select two frames and link their navigation to examine the same region. Use the toolbar to switch from side by side to a wipe, then drag the divider across the photograph.

| Side by side | Wipe |
| --- | --- |
| [![Two Grand Teton photographs side by side](assets/readme-compare-panel.jpg)](assets/readme-compare-panel.jpg) | [![A draggable divider between two Grand Teton photographs](assets/readme-wipe.jpg)](assets/readme-wipe.jpg) |

| Tool | Controls |
| --- | --- |
| **Information**<br><br>Read dimensions, file format, camera settings and lens information. Assign stars, colour labels and keywords, or mark a frame as rejected. | <a href="assets/readme-information-panel.jpg"><img src="assets/readme-information-panel.jpg" width="290" alt="Information controls"></a> |
| **History**<br><br>Step back and forward through changes or select a retained state to return to an earlier edit. Each virtual copy has its own history. | <a href="assets/readme-history-panel.jpg"><img src="assets/readme-history-panel.jpg" width="290" alt="History controls"></a> |
| **Export**<br><br>Choose JPEG, PNG or TIFF, an output colour profile and dimensions. Check soft proofing above the histogram. Compatible RAW files can also be exported as a DNG mosaic. | <a href="assets/readme-export-panel.jpg"><img src="assets/readme-export-panel.jpg" width="290" alt="Export controls"></a> |

### Retouch, transform and draw selections

<a href="assets/readme-retouch-overview.jpg"><img src="assets/readme-retouch-overview.jpg" width="330" alt="Tools showing the layer destination, brush tools, warps and nine selection tools"></a>

Choose **New layer** or **Current layer** before painting. Adjust spacing and pressure response for brush work with a mouse or pen tablet. A selection can become a mask, an adjustment or a new layer. Combine selections with Replace, Add, Subtract or Intersect.

Press **M** to cycle between rectangle and ellipse, **L** for lassos and the selection brush, or **W** for object, quick and magic wand selections. **Option/Alt + 1–4** opens Develop, Layers, Tools or Export. **F8** activates the keyboard pointer, and **F1** opens the shortcut guide.

| Tool | Controls |
| --- | --- |
| **Navigate**<br><br>Inspect the frame or hold Space and drag to pan. The photo menu offers Fit and 1:1 views. | <a href="assets/readme-navigate-panel.jpg"><img src="assets/readme-navigate-panel.jpg" width="290" alt="Navigate controls"></a> |
| **Move**<br><br>Set position, rotation and scale for the photo or selected layer. Drag a corner while holding Option or Alt to preserve proportions. | <a href="assets/readme-transform-panel.jpg"><img src="assets/readme-transform-panel.jpg" width="290" alt="Move controls"></a> |
| **Brush**<br><br>Set the colour, radius, hardness, opacity and spacing, then paint on the selected destination. | <a href="assets/readme-brush-panel.jpg"><img src="assets/readme-brush-panel.jpg" width="290" alt="Brush controls"></a> |
| **Eraser**<br><br>Brush over content to reveal transparency. A softer tip feathers the transition. | <a href="assets/readme-eraser-panel.jpg"><img src="assets/readme-eraser-panel.jpg" width="290" alt="Eraser controls"></a> |
| **Clone**<br><br>Option-click or Alt-click a source point, then paint to copy its texture into the destination. | <a href="assets/readme-clone-panel.jpg"><img src="assets/readme-clone-panel.jpg" width="290" alt="Clone controls"></a> |
| **Heal**<br><br>Sample a source point and brush over the repair. Colour adaptation controls how closely the sampled detail matches its surroundings. | <a href="assets/readme-heal-panel.jpg"><img src="assets/readme-heal-panel.jpg" width="290" alt="Heal controls"></a> |
| **Quick heal**<br><br>Paint over a dust spot or blemish to sample nearby detail automatically. | <a href="assets/readme-quick-heal-panel.jpg"><img src="assets/readme-quick-heal-panel.jpg" width="290" alt="Quick heal controls"></a> |
| **Freehand selection**<br><br>Trace an irregular outline. Set feathering and choose whether to replace, add, subtract or intersect. | <a href="assets/readme-freehand-panel.jpg"><img src="assets/readme-freehand-panel.jpg" width="290" alt="Freehand selection controls"></a> |
| **Polygonal selection**<br><br>Click to place vertices and close the outline at the first point. Drag a vertex to refine it or click an edge to add another. | <a href="assets/readme-polygon-panel.jpg"><img src="assets/readme-polygon-panel.jpg" width="290" alt="Polygonal selection controls"></a> |
| **Rectangular selection**<br><br>Drag between opposite corners. Combine the rectangle with an existing selection and feather the edge as needed. | <a href="assets/readme-rectangle-panel.jpg"><img src="assets/readme-rectangle-panel.jpg" width="290" alt="Rectangular selection controls"></a> |
| **Elliptical selection**<br><br>Drag an ellipse around a detail. Hold Shift to draw a circle or Option/Alt to draw from the centre. | <a href="assets/readme-ellipse-panel.jpg"><img src="assets/readme-ellipse-panel.jpg" width="290" alt="Elliptical selection controls"></a> |
| **Magnetic lasso**<br><br>Trace a high-contrast edge. Set the snap distance and minimum contrast, then close the outline. Hold Option/Alt to guide it by hand. | <a href="assets/readme-magnetic-panel.jpg"><img src="assets/readme-magnetic-panel.jpg" width="290" alt="Magnetic lasso controls"></a> |
| **Selection brush**<br><br>Paint coverage with an adjustable radius, hardness and opacity. Hold Option/Alt to subtract. | <a href="assets/readme-selection-brush-panel.jpg"><img src="assets/readme-selection-brush-panel.jpg" width="290" alt="Selection brush controls"></a> |
| **Object selection**<br><br>Hover over a subject and click its outline, or mark the search area with a rectangle or lasso. Choose the subject or the background. | <a href="assets/readme-object-panel.jpg"><img src="assets/readme-object-panel.jpg" width="290" alt="Object selection controls"></a> |
| **Quick selection**<br><br>Paint inside the subject. Adjust tolerance to control how far the selection grows towards an edge. | <a href="assets/readme-quick-selection-panel.jpg"><img src="assets/readme-quick-selection-panel.jpg" width="290" alt="Quick selection controls"></a> |
| **Magic wand**<br><br>Click a colour. Choose a sample size and tolerance, then limit the result to connected areas or include matching colours across the frame. | <a href="assets/readme-wand-panel.jpg"><img src="assets/readme-wand-panel.jpg" width="290" alt="Magic wand controls"></a> |

#### Liquify

Drag the brush to reshape a contour. Use **Freeze** to protect detail, **Thaw** to release it and **Reconstruct** to restore an area.

<a href="assets/readme-liquify.jpg"><img src="assets/readme-liquify.jpg" width="880" alt="Liquify controls and the winter landscape in the preview"></a>

#### Mesh Warp

Position the mesh over the photograph. Switch to **Deform** and drag nodes or curve handles. Use the before/after loupe to inspect an edge at 100%.

<a href="assets/readme-warp-grid.jpg"><img src="assets/readme-warp-grid.jpg" width="880" alt="A four-by-four mesh positioned across Grand Teton in winter"></a>

### Light and colour adjustments

<a href="assets/readme-adjustments-overview.jpg"><img src="assets/readme-adjustments-overview.jpg" width="330" alt="The Adjustments palette with search, automatic selection, vectorscope and sixteen layer adjustments"></a>

| Tool | Controls |
| --- | --- |
| **Color editor**<br><br>Sample a colour on the photograph and refine just that range. Basic, Advanced and Uniformity views help adjust hue, saturation and luminance, control the range and bring its colours closer together. | <a href="assets/readme-sample-editor-panel.jpg"><img src="assets/readme-sample-editor-panel.jpg" width="290" alt="Color editor controls"></a> |
| **Local light and color**<br><br>Balance a region with exposure, RGB warmth, tint and saturation in one adjustment. Pair it with a mask to work on a foreground, background or other selected area. | <a href="assets/readme-light-panel.jpg"><img src="assets/readme-light-panel.jpg" width="290" alt="Local light and color controls"></a> |
| **RGB point curves**<br><br>Shape contrast and colour with a composite RGB curve or separate red, green and blue curves. Add points and refine their input/output coordinates to control particular parts of the tonal range. | <a href="assets/readme-curves-panel.jpg"><img src="assets/readme-curves-panel.jpg" width="290" alt="RGB point curves controls"></a> |
| **Tonal levels**<br><br>Set the input black point, white point and gamma, then refine the output range. Composite and individual channel controls let you balance the overall image or a specific channel. | <a href="assets/readme-levels-panel.jpg"><img src="assets/readme-levels-panel.jpg" width="290" alt="Tonal levels controls"></a> |
| **Mixer and monochrome**<br><br>Choose one of eight colour families and adjust its hue, saturation and luminance. Use it to refine a palette or explore a monochrome treatment with the black-and-white option. | <a href="assets/readme-mixer-panel.jpg"><img src="assets/readme-mixer-panel.jpg" width="290" alt="Mixer and monochrome controls"></a> |
| **Channel mixer**<br><br>Control how the red, green and blue inputs contribute to each output channel. Per-channel offsets add another way to adjust colour balance and create deliberate colour treatments. | <a href="assets/readme-channels-panel.jpg"><img src="assets/readme-channels-panel.jpg" width="290" alt="Channel mixer controls"></a> |
| **Four-wheel grading**<br><br>Choose shadows, midtones, highlights or the global range, then set its hue, chroma and luminance. Use Balance and Overlap to fine-tune where the ranges meet. | <a href="assets/readme-grading-panel.jpg"><img src="assets/readme-grading-panel.jpg" width="290" alt="Four-wheel grading controls"></a> |
| **Black and white mixer**<br><br>Convert the image to monochrome, then balance the brightness of eight original colour families. These controls help separate subjects that have similar brightness but different colours. | <a href="assets/readme-black-white-panel.jpg"><img src="assets/readme-black-white-panel.jpg" width="290" alt="Black and white mixer controls"></a> |
| **Color filter**<br><br>Choose a filter hue and increase density to introduce a warm, cool or creative tint. Luminance preservation lets you retain brightness while changing the colour treatment. | <a href="assets/readme-filter-panel.jpg"><img src="assets/readme-filter-panel.jpg" width="290" alt="Color filter controls"></a> |
| **Gradient map**<br><br>Associate dark and bright tones with an editable palette. Add and edit colour stops, reverse the palette and use the amount control to blend the treatment into the photograph. | <a href="assets/readme-gradient-map-panel.jpg"><img src="assets/readme-gradient-map-panel.jpg" width="290" alt="Gradient map controls"></a> |
| **Selective color**<br><br>Choose one of nine colour families and refine its cyan, magenta, yellow and black components. Relative and absolute modes provide different responses for subtle palette changes or stronger colour treatments. | <a href="assets/readme-selective-color-panel.jpg"><img src="assets/readme-selective-color-panel.jpg" width="290" alt="Selective color controls"></a> |
| **Colorize**<br><br>Apply a common hue with separate chroma and brightness controls. Increase the amount to blend in the chosen colour and adjust the balance to suit the image. | <a href="assets/readme-colorize-panel.jpg"><img src="assets/readme-colorize-panel.jpg" width="290" alt="Colorize controls"></a> |
| **Tonal controls**<br><br>Refine exposure, brightness, contrast, shadows, highlights, blacks and whites on a layer. Mask the layer to give one part of the image its own tonal balance. | <a href="assets/readme-tonal-panel.jpg"><img src="assets/readme-tonal-panel.jpg" width="290" alt="Tonal controls controls"></a> |
| **Exposure, offset and gamma**<br><br>Adjust signal gain, offset and gamma in a dedicated layer tool. The layer applies exposure first, then offset and gamma. | <a href="assets/readme-exposure-gamma-panel.jpg"><img src="assets/readme-exposure-gamma-panel.jpg" width="290" alt="Exposure, offset and gamma controls"></a> |
| **Luminance curve**<br><br>Shape light and contrast with a point curve on luminance while preserving colour differences. Place points to target selected brightness ranges and refine their coordinates numerically. | <a href="assets/readme-luminance-curve-panel.jpg"><img src="assets/readme-luminance-curve-panel.jpg" width="290" alt="Luminance curve controls"></a> |
| **Parametric curves**<br><br>Adjust four tonal zones and the three boundaries between them. Choose luminance or RGB to shape the response, then tune zone transitions for the contrast you want. | <a href="assets/readme-parametric-curve-panel.jpg"><img src="assets/readme-parametric-curve-panel.jpg" width="290" alt="Parametric curves controls"></a> |

### Layers and local masks

Select a layer to adjust opacity, tonal fade and shadow or highlight blending. Click its mask thumbnail to edit coverage. Combine components with **Add**, **Subtract** or **Intersect**, and invert the result when needed.

<a href="assets/readme-layers-overview.jpg"><img src="assets/readme-layers-overview.jpg" width="330" alt="Part of the Alpi stack with an adjustment, isolated group and editable text layers"></a>

| Tool | Controls |
| --- | --- |
| **Brush mask**<br><br>Paint the region where the selected layer should act. Adjust radius and feathering, invert the mask when useful, and combine components with Add, Subtract or Intersect. | <a href="assets/readme-mask-brush.jpg"><img src="assets/readme-mask-brush.jpg" width="290" alt="Brush mask controls"></a> |
| **Gradient mask**<br><br>Drag on the photograph to set a gradual transition, then refine its angle, width and feathering. Use it to ease an adjustment across the frame, for example between sky and foreground. | <a href="assets/readme-mask-gradient.jpg"><img src="assets/readme-mask-gradient.jpg" width="290" alt="Gradient mask controls"></a> |
| **Radial mask**<br><br>Drag to position a soft elliptical region around the area you want to adjust. Refine the radius and feathering, or invert the mask to work on the surrounding area. | <a href="assets/readme-mask-radial.jpg"><img src="assets/readme-mask-radial.jpg" width="290" alt="Radial mask controls"></a> |
| **Luminance mask**<br><br>Choose the start and end of a brightness range and soften its boundaries with feathering. This lets an adjustment follow the image’s tones across the photograph. | <a href="assets/readme-mask-luminance.jpg"><img src="assets/readme-mask-luminance.jpg" width="290" alt="Luminance mask controls"></a> |
| **Colour mask**<br><br>Sample a colour on the photograph and control the hue, chroma and luminance widths of its range. Feather the transition and combine it with other mask components to refine the target area. | <a href="assets/readme-mask-color.jpg"><img src="assets/readme-mask-color.jpg" width="290" alt="Colour mask controls"></a> |

## Workspace themes

**Menu → Appearance** offers six themes, four tab styles and colour or monochrome tool icons. The five alternatives below show Grand Teton – Sunrise. The cover uses the Standard theme.

<table>
<tr><td align="center"><a href="assets/readme-theme-black.jpg"><img src="assets/readme-theme-black.jpg" width="420" alt="Grand Teton – Sunrise in the Black theme"></a><br><strong>Black</strong></td><td align="center"><a href="assets/readme-theme-black-soft.jpg"><img src="assets/readme-theme-black-soft.jpg" width="420" alt="Grand Teton – Sunrise in the Soft black theme"></a><br><strong>Soft black</strong></td></tr>
<tr><td align="center"><a href="assets/readme-theme-neutral-gray.jpg"><img src="assets/readme-theme-neutral-gray.jpg" width="420" alt="Grand Teton – Sunrise in the Neutral gray theme"></a><br><strong>Neutral gray</strong></td><td align="center"><a href="assets/readme-theme-white-80.jpg"><img src="assets/readme-theme-white-80.jpg" width="420" alt="Grand Teton – Sunrise in the White 80% theme"></a><br><strong>White 80%</strong></td></tr>
<tr><td align="center" colspan="2"><a href="assets/readme-theme-white.jpg"><img src="assets/readme-theme-white.jpg" width="420" alt="Grand Teton – Sunrise in the White theme"></a><br><strong>White</strong></td></tr>
</table>

## Rights and credits

TrueRenderer is proprietary software, available with the owner's permission under its [license](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/LICENSE). See [third-party notices and photograph credits](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/NOTICE.md).

The Alpi illustration is a TrueRenderer project. The four landscape samples are in the public domain. David Restivo photographed Grand Teton – Sunrise and Avalanche Lake for the National Park Service. Grand Teton – Winter and Zion – The Watchman are credited to the National Park Service.
