<p align="center"><img src="assets/truerenderer-logo.png" width="135" alt="TrueRenderer"></p>

<h1 align="center">TrueRenderer</h1>

**RAW development, colour grading and layered retouching for macOS and Windows.**

TrueRenderer keeps your catalogue and edits on your computer. Virtual copies let you explore different versions of a photograph while preserving the original.

[Download the beta](#downloads) · [Key features](#key-features) · [Workspace themes](#workspace-themes)

<p align="center"><a href="assets/readme-theme-standard.jpg"><img src="assets/readme-theme-standard.jpg" width="1000" alt="Grand Teton – Sunrise in the Develop workspace with white balance, Light controls and the filmstrip"></a></p>

## Downloads

<!-- macos-download:start -->

| Platform | Download | Version |
|---|---|---|
| **macOS · Apple Silicon** | **[Download for Mac — Installer PKG · 86 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.7.155-macos.20261217/TrueRenderer-0.2.9.7.155-macos-arm64.pkg)** | 0.2.9.7.155 · Beta |
| **Windows · x64** | **[Download for Windows — Installer EXE · 25 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.138-windows.20261204/TrueRenderer-0.2.9.6.138-Setup-x64.exe)** | 0.2.9.6.138 · Beta |

<!-- macos-download:end -->

Beta access is available [by email](mailto:truerenderer@gmail.com). Editing works offline after sign-in.

- **Mac** · Apple Silicon, macOS 13 or later. The PKG is unsigned. The app is ad-hoc signed and has no Apple notarization.
- **Windows** · Windows 10 or 11 x64. The EXE installer is unsigned.

The screenshots preview **macOS build 164** and the brush previews show **build 165**. Both include interface changes since the Mac release linked above. **Windows build 138** predates per-frame film development, editable text and shapes, and PSD/PSB exchange.

### Updating, release notes and checksums

Back up the catalogue and projects, then quit TrueRenderer before updating.

[Mac release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.7.155-macos.20261217) · [Windows release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.6.138-windows.20261204)

[Mac checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.7.155-macos.20261217/SHA256SUMS.txt) · [Windows checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.138-windows.20261204/TrueRenderer-0.2.9.6.138-Setup-x64.exe.sha256) · [All releases](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases)

## Key features

| Workspace | What it does |
| --- | --- |
| [Photo management](#photo-management-and-comparison) | Organises shoots and compares frames at the same magnification. |
| [RAW development](#raw-development) | Applies a consistent treatment across a series. |
| [Light and colour](#light-and-colour-adjustments) | Adjusts individual colours, tonal ranges and contrast. |
| [Selections and masks](#selections-and-masks) | Isolates subjects, portrait features and brightness ranges. |
| [Retouching](#retouching-and-transformations) | Repairs blemishes and separates fine texture from tone. |
| [Layers and composition](#layers-and-composition) | Combines photographs, editable text and vector shapes. |
| [Film development](#film-development) | Converts negatives with settings for each frame. |
| [Import and export](#import-and-export) | Exchanges layered projects and exports finished photographs. |

## Photo management and comparison

The catalogue organises photos by rating, colour label and keyword. Smart albums update automatically, and stacks keep related frames and virtual copies together.

<a href="assets/readme-grid-panel.jpg"><img src="assets/readme-grid-panel.jpg" width="1000" alt="Four landscapes in a two-by-two grid with Grand Teton – Sunrise selected and its camera settings on the right"></a>

### Side-by-side and wipe comparisons

Linked views show the same detail in two frames, side by side or across a movable divider.

| Side by side | Wipe |
| --- | --- |
| [![Two Grand Teton photographs side by side](assets/readme-compare-panel.jpg)](assets/readme-compare-panel.jpg) | [![A draggable divider between two Grand Teton photographs](assets/readme-wipe.jpg)](assets/readme-wipe.jpg) |

### Photo information and edit history

| Tool | Controls |
| --- | --- |
| **Information**<br><br>Shows camera and lens data, ratings, labels and keywords. | <a href="assets/readme-information-panel.jpg"><img src="assets/readme-information-panel.jpg" width="290" alt="Histogram, file details, camera settings and rating for Grand Teton – Sunrise"></a> |
| **History**<br><br>Tracks edits separately for each virtual copy. | <a href="assets/readme-history-panel.jpg"><img src="assets/readme-history-panel.jpg" width="290" alt="Edit history with an exposure change and the earliest retained state"></a> |

## RAW development

The Develop workspace combines white balance, tone curves and lens corrections with noise reduction, sharpening and grain. Compatible RAW files support **Photographic** and **Linear** rendering. Selected adjustments can carry over to a whole series.

### Preview modes and performance settings

Three preview modes leave export resolution unchanged.

| Preview | Detail |
| --- | --- |
| **Embedded** | The camera’s JPEG, when available. Sensor white balance is unavailable. |
| **Standard** | Up to 2,048 pixels on the long edge for browsing and editing. |
| **Full** | Native resolution for checking focus, grain and fine repairs, even on a single frame. |

Processing, display precision, edit history and preview cache size are configurable.

<a href="assets/readme-performance.jpg"><img src="assets/readme-performance.jpg" width="510" alt="Performance settings with photo history, display precision and processing controls"></a>

## Light and colour adjustments

Sixteen adjustments cover exposure, contrast, colour grading and monochrome conversion. Layer masks can limit each adjustment to part of a photograph.

**Vectorscope** adjustments target a sampled colour and nearby hues on an editable layer. Here, the correction targets the blue sky.

<a href="assets/readme-vectorscope.jpg"><img src="assets/readme-vectorscope.jpg" width="880" alt="Adjust color showing a sampled sky colour, its target and the radius of the correction on Grand Teton in winter"></a>

### Light and colour controls

<a href="assets/readme-adjustments-overview.jpg"><img src="assets/readme-adjustments-overview.jpg" width="330" alt="The Adjustments palette with search, automatic selection, vectorscope and sixteen layer adjustments"></a>

<details>
<summary><strong>View all 16 adjustment panels</strong></summary>

| Tool | Controls |
| --- | --- |
| **Color editor**<br><br>Refines hue, saturation and luminance within a sampled colour range. | <a href="assets/readme-sample-editor-panel.jpg"><img src="assets/readme-sample-editor-panel.jpg" width="290" alt="Color editor controls"></a> |
| **Local light and color**<br><br>Combines exposure, warmth, tint and saturation in one local adjustment. | <a href="assets/readme-light-panel.jpg"><img src="assets/readme-light-panel.jpg" width="290" alt="Local light and color controls"></a> |
| **RGB point curves**<br><br>Shapes contrast and colour across RGB or per channel. | <a href="assets/readme-curves-panel.jpg"><img src="assets/readme-curves-panel.jpg" width="290" alt="RGB point curves controls"></a> |
| **Tonal levels**<br><br>Sets black point, white point, gamma and output range. | <a href="assets/readme-levels-panel.jpg"><img src="assets/readme-levels-panel.jpg" width="290" alt="Tonal levels controls"></a> |
| **Mixer and monochrome**<br><br>Tunes eight colour families in colour or monochrome. | <a href="assets/readme-mixer-panel.jpg"><img src="assets/readme-mixer-panel.jpg" width="290" alt="Mixer and monochrome controls"></a> |
| **Channel mixer**<br><br>Remixes the RGB inputs for each output channel. | <a href="assets/readme-channels-panel.jpg"><img src="assets/readme-channels-panel.jpg" width="290" alt="Channel mixer controls"></a> |
| **Four-wheel grading**<br><br>Grades shadows, midtones and highlights separately or the whole image together. | <a href="assets/readme-grading-panel.jpg"><img src="assets/readme-grading-panel.jpg" width="290" alt="Four-wheel grading controls"></a> |
| **Black and white mixer**<br><br>Controls how bright each colour appears in monochrome. | <a href="assets/readme-black-white-panel.jpg"><img src="assets/readme-black-white-panel.jpg" width="290" alt="Black and white mixer controls"></a> |
| **Color filter**<br><br>Adds a tint with optional luminance preservation. | <a href="assets/readme-filter-panel.jpg"><img src="assets/readme-filter-panel.jpg" width="290" alt="Color filter controls"></a> |
| **Gradient map**<br><br>Maps shadows through highlights to an editable gradient. | <a href="assets/readme-gradient-map-panel.jpg"><img src="assets/readme-gradient-map-panel.jpg" width="290" alt="Gradient map controls"></a> |
| **Selective color**<br><br>Adjusts cyan, magenta, yellow and black within nine colour families. | <a href="assets/readme-selective-color-panel.jpg"><img src="assets/readme-selective-color-panel.jpg" width="290" alt="Selective color controls"></a> |
| **Colorize**<br><br>Applies a single hue with independent chroma and brightness controls. | <a href="assets/readme-colorize-panel.jpg"><img src="assets/readme-colorize-panel.jpg" width="290" alt="Colorize controls"></a> |
| **Tonal controls**<br><br>Balances exposure, contrast, shadows, highlights, blacks and whites. | <a href="assets/readme-tonal-panel.jpg"><img src="assets/readme-tonal-panel.jpg" width="290" alt="Tonal controls"></a> |
| **Exposure, offset and gamma**<br><br>Applies gain, offset and gamma in sequence. | <a href="assets/readme-exposure-gamma-panel.jpg"><img src="assets/readme-exposure-gamma-panel.jpg" width="290" alt="Exposure, offset and gamma controls"></a> |
| **Luminance curve**<br><br>Changes contrast while preserving colour differences. | <a href="assets/readme-luminance-curve-panel.jpg"><img src="assets/readme-luminance-curve-panel.jpg" width="290" alt="Luminance curve controls"></a> |
| **Parametric curves**<br><br>Shapes four adjustable tonal zones in luminance or RGB. | <a href="assets/readme-parametric-curve-panel.jpg"><img src="assets/readme-parametric-curve-panel.jpg" width="290" alt="Parametric curves controls"></a> |

</details>

## Selections and masks

Automatic selection isolates subjects and portrait features. Nine selection tools cover shapes, colours and freehand outlines. Saved masks remain editable with a brush or lasso.

| Automatic selection · mountain peak | Saved mask · edge refinement |
| --- | --- |
| <a href="assets/readme-automatic-selection.jpg"><img src="assets/readme-automatic-selection.jpg" width="440" alt="Guided box and foreground and background strokes around a snowy peak with the selection in turquoise"></a> | <a href="assets/readme-edit-mask.jpg"><img src="assets/readme-edit-mask.jpg" width="440" alt="The saved Summit mask in turquoise with brush, lasso and edge controls"></a> |

### Five mask types and luminance preview

**Luminance masks** isolate a brightness range with soft transitions. The pink overlay shows the selected midtones.

<a href="assets/readme-histogram-mask.jpg"><img src="assets/readme-histogram-mask.jpg" width="880" alt="Four luma handles select midtones in the winter landscape, shown in pink"></a>

| Tool | Controls |
| --- | --- |
| **Brush mask**<br><br>Defines an area with adjustable brush size and feathering. | <a href="assets/readme-mask-brush.jpg"><img src="assets/readme-mask-brush.jpg" width="290" alt="Brush mask controls"></a> |
| **Gradient mask**<br><br>Fades an adjustment along a straight line. | <a href="assets/readme-mask-gradient.jpg"><img src="assets/readme-mask-gradient.jpg" width="290" alt="Gradient mask controls"></a> |
| **Radial mask**<br><br>Targets the inside or outside of a soft ellipse. | <a href="assets/readme-mask-radial.jpg"><img src="assets/readme-mask-radial.jpg" width="290" alt="Radial mask controls"></a> |
| **Luminance mask**<br><br>Isolates a range of brightness values. | <a href="assets/readme-mask-luminance.jpg"><img src="assets/readme-mask-luminance.jpg" width="290" alt="Luminance mask controls"></a> |
| **Colour mask**<br><br>Targets a sampled range of hue, chroma and luminance. | <a href="assets/readme-mask-color.jpg"><img src="assets/readme-mask-color.jpg" width="290" alt="Colour mask controls"></a> |

## Retouching and transformations

Clone and healing brushes repair local details on the current layer or a new one. Pressure-sensitive brushes support pen tablets.

**Dodge and burn** lightens or darkens specific tones. A black-and-white preview makes shading easier to judge while preserving the colour image.

**Frequency separation** splits tone and texture into independently editable layers. The texture layer can retain colour detail or use luminance alone.

### Try a stroke before painting

Right-click the image with Brush, Clone or Heal active. Drag across the preview to try a stroke. Change the radius, hardness or spacing to see the result without marking your photograph.

| Brush · paint a stroke | Clone · copy texture | Heal · match the background |
| --- | --- | --- |
| <a href="assets/readme-paint-trial.png"><img src="assets/readme-paint-trial.png" width="284" alt="Blue brush stroke and tip preview"></a> | <a href="assets/readme-clone-trial.png"><img src="assets/readme-clone-trial.png" width="284" alt="Clone preview repeating a warm striped texture"></a> | <a href="assets/readme-heal-trial.png"><img src="assets/readme-heal-trial.png" width="284" alt="Heal preview blending the same texture into blue"></a> |

### Brushes, repairs, transforms and selections

<a href="assets/readme-retouch-overview.jpg"><img src="assets/readme-retouch-overview.jpg" width="330" alt="Tools showing the layer destination, brush tools, warps and nine selection tools"></a>

<details>
<summary><strong>View all brush, repair, transform and selection panels</strong></summary>

| Tool | Controls |
| --- | --- |
| **Navigate**<br><br>Pans and zooms from a fitted view to native resolution. | <a href="assets/readme-navigate-panel.jpg"><img src="assets/readme-navigate-panel.jpg" width="290" alt="Navigate controls"></a> |
| **Move**<br><br>Positions, rotates and scales photos or layers. | <a href="assets/readme-transform-panel.jpg"><img src="assets/readme-transform-panel.jpg" width="290" alt="Move controls"></a> |
| **Brush**<br><br>Paints with variable size, hardness, opacity and spacing. | <a href="assets/readme-brush-panel.jpg"><img src="assets/readme-brush-panel.jpg" width="290" alt="Brush controls"></a> |
| **Eraser**<br><br>Removes pixels with hard or feathered edges. | <a href="assets/readme-eraser-panel.jpg"><img src="assets/readme-eraser-panel.jpg" width="290" alt="Eraser controls"></a> |
| **Clone**<br><br>Copies texture from a sampled area. | <a href="assets/readme-clone-panel.jpg"><img src="assets/readme-clone-panel.jpg" width="290" alt="Clone brush with three source slots, spacing, alignment and sample preview controls"></a> |
| **Heal**<br><br>Blends sampled texture into the surrounding colour. | <a href="assets/readme-heal-panel.jpg"><img src="assets/readme-heal-panel.jpg" width="290" alt="Heal controls"></a> |
| **Quick heal**<br><br>Repairs small blemishes using nearby detail automatically. | <a href="assets/readme-quick-heal-panel.jpg"><img src="assets/readme-quick-heal-panel.jpg" width="290" alt="Quick heal controls"></a> |
| **Freehand selection**<br><br>Traces irregular outlines with optional feathering. | <a href="assets/readme-freehand-panel.jpg"><img src="assets/readme-freehand-panel.jpg" width="290" alt="Freehand selection controls"></a> |
| **Polygonal selection**<br><br>Defines straight edges with editable vertices. | <a href="assets/readme-polygon-panel.jpg"><img src="assets/readme-polygon-panel.jpg" width="290" alt="Polygonal selection controls"></a> |
| **Rectangular selection**<br><br>Isolates rectangular areas with optional soft edges. | <a href="assets/readme-rectangle-panel.jpg"><img src="assets/readme-rectangle-panel.jpg" width="290" alt="Rectangular selection controls"></a> |
| **Elliptical selection**<br><br>Selects circles and ellipses. | <a href="assets/readme-ellipse-panel.jpg"><img src="assets/readme-ellipse-panel.jpg" width="290" alt="Elliptical selection controls"></a> |
| **Magnetic lasso**<br><br>Follows high-contrast edges with adjustable sensitivity. | <a href="assets/readme-magnetic-panel.jpg"><img src="assets/readme-magnetic-panel.jpg" width="290" alt="Magnetic lasso controls"></a> |
| **Selection brush**<br><br>Paints selection coverage with variable opacity and hardness. | <a href="assets/readme-selection-brush-panel.jpg"><img src="assets/readme-selection-brush-panel.jpg" width="290" alt="Selection brush controls"></a> |
| **Object selection**<br><br>Isolates a subject or its background. | <a href="assets/readme-object-panel.jpg"><img src="assets/readme-object-panel.jpg" width="290" alt="Object selection controls"></a> |
| **Quick selection**<br><br>Expands a painted selection towards nearby edges. | <a href="assets/readme-quick-selection-panel.jpg"><img src="assets/readme-quick-selection-panel.jpg" width="290" alt="Quick selection controls"></a> |
| **Magic wand**<br><br>Selects matching colours locally or across the image. | <a href="assets/readme-wand-panel.jpg"><img src="assets/readme-wand-panel.jpg" width="290" alt="Magic wand controls"></a> |

</details>

### Retouching panels

| Dodge and burn | Frequency separation | Tone and texture layers |
| --- | --- | --- |
| <a href="assets/readme-dodge-burn.jpg"><img src="assets/readme-dodge-burn.jpg" width="275" alt="Dodge and burn presets, exposure, tonal range and brush settings"></a> | <a href="assets/readme-frequencies.jpg"><img src="assets/readme-frequencies.jpg" width="275" alt="Frequency Separation showing Gaussian radius and the low and high samples from Avalanche Lake"></a> | <a href="assets/readme-frequency-bands.jpg"><img src="assets/readme-frequency-bands.jpg" width="275" alt="Project band views and shortcuts to retouch tone or texture"></a> |

### Liquify and Mesh Warp

Liquify reshapes contours with a brush while keeping protected areas intact. An editable grid controls local distortions, with a 1:1 preview of the original and warped image.

| Liquify | Mesh Warp |
| --- | --- |
| <a href="assets/readme-liquify.jpg"><img src="assets/readme-liquify.jpg" width="440" alt="Liquify controls and the winter landscape in the preview"></a> | <a href="assets/readme-warp-grid.jpg"><img src="assets/readme-warp-grid.jpg" width="440" alt="A four-by-four mesh positioned across Grand Teton in winter"></a> |

## Layers and composition

<a href="assets/readme-alps.jpg"><img src="assets/readme-alps.jpg" width="1000" alt="The Alpi mountain illustration with editable text and an isolated group in a 20-layer project"></a>

*The Alpi project combines a sunset, vector shapes and editable text in 20 layers.*

Layers support opacity, tonal fades and separate blending for shadows and highlights. Masks can combine painted areas, gradients, brightness ranges and colours.

### Layer controls and native project files

<a href="assets/readme-layers-overview.jpg"><img src="assets/readme-layers-overview.jpg" width="330" alt="Part of the Alpi stack with an adjustment, isolated group and editable text layers"></a>

- **Composition** supports text on paths, vector masks, gradients, patterns and layer effects.
- **Shared objects** update across all instances. **Layer comps** store alternate layouts in one project.
- **Adjustments and filters** support masks, clipping and 3D LUTs from `.cube` files.
- **Saved channels** store selections and support spot plate previews for print.
- **Native projects** (`.truerenderer`) preserve editable settings, selections, masks and frequency bands. The advanced format can embed RAW originals.

## Film development

TrueRenderer imports TIFF batches from [TrueNegative for Mac](https://github.com/antoniodicoratoinfodev/TrueNegative-releases) with each frame’s orientation, film base, white balance and development settings. Negative conversion supports automatic colour analysis, manual RGB ranges and linear density.

## Import and export

JPEG, PNG and TIFF exports support custom dimensions and colour profiles. Compatible RAW files also support DNG mosaic export.

### Export panel

<a href="assets/readme-export-panel.jpg"><img src="assets/readme-export-panel.jpg" width="290" alt="JPEG export settings for Grand Teton – Sunrise with quality, colour profile and output size"></a>

### PSD and PSB

**Import** supports files up to 256 MiB. TrueRenderer can reconstruct compatible layers, groups, text, shapes and objects, or open the saved composite as a single image.

**Layered export** supports 8- and 16-bit RGB, 32-bit floating-point RGB in linear Rec.2020 and compatible 8- or 16-bit CMYK projects with their separations and profile.

Some effects may flatten, and blending or colours can change in other apps. The native project preserves the editable original. Attachments may include hidden layers and metadata.

## Workspace themes

Six themes, four tab styles and colour or monochrome icons customise the workspace. The cover shows Standard. The other five themes appear below.

### Alternative themes

<table>
<tr><td align="center"><a href="assets/readme-theme-black.jpg"><img src="assets/readme-theme-black.jpg" width="420" alt="Grand Teton – Sunrise in the Black theme"></a><br><strong>Black</strong></td><td align="center"><a href="assets/readme-theme-black-soft.jpg"><img src="assets/readme-theme-black-soft.jpg" width="420" alt="Grand Teton – Sunrise in the Soft black theme"></a><br><strong>Soft black</strong></td></tr>
<tr><td align="center"><a href="assets/readme-theme-neutral-gray.jpg"><img src="assets/readme-theme-neutral-gray.jpg" width="420" alt="Grand Teton – Sunrise in the Neutral gray theme"></a><br><strong>Neutral gray</strong></td><td align="center"><a href="assets/readme-theme-white-80.jpg"><img src="assets/readme-theme-white-80.jpg" width="420" alt="Grand Teton – Sunrise in the White 80% theme"></a><br><strong>White 80%</strong></td></tr>
<tr><td align="center" colspan="2"><a href="assets/readme-theme-white.jpg"><img src="assets/readme-theme-white.jpg" width="420" alt="Grand Teton – Sunrise in the White theme"></a><br><strong>White</strong></td></tr>
</table>

## Rights and credits

TrueRenderer is proprietary software, available with the owner's permission under its [license](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/LICENSE). See [third-party notices and photograph credits](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/NOTICE.md).

The Alpi illustration is a TrueRenderer project. The four landscape samples are in the public domain. David Restivo photographed Grand Teton – Sunrise and Avalanche Lake for the National Park Service. Grand Teton – Winter and Zion – The Watchman are credited to the National Park Service.
