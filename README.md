<p align="center"><img src="assets/truerenderer-logo.png" width="135" alt="TrueRenderer"></p>

<h1 align="center">TrueRenderer</h1>

<p align="center"><strong>RAW development, colour grading and layered retouching for macOS and Windows</strong></p>

<p align="center">One RAW file. A warm sunrise in colour and a study of the same ridge in black and white.<br>Each version has its own edit history in your local catalogue. The original stays untouched.</p>

<p align="center"><strong><a href="#downloads">Download the beta</a></strong> · <a href="mailto:truerenderer@gmail.com?subject=TrueRenderer%20beta%20access">Request beta access</a> · <a href="#mac-preview">Mac preview · Colour, merging &amp; AI</a> · <a href="#key-features">Key features</a> · <a href="#workspace-themes">Workspace themes</a></p>

<p align="center"><a href="assets/readme-theme-standard.jpg"><img src="assets/readme-theme-standard.jpg" width="1000" alt="Grand Teton – Sunrise in the Develop workspace with white balance, Light controls and the filmstrip"></a></p>

## Downloads

<!-- macos-download:start -->

| Platform | Download | Version |
|---|---|---|
| **macOS · Apple Silicon** | **[Download for Mac — Installer PKG · 86 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.7.155-macos.20261217/TrueRenderer-0.2.9.7.155-macos-arm64.pkg)** | 0.2.9.7.155 · Beta |
| **Windows · x64** | **[Download for Windows — Installer EXE · 25 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.138-windows.20261204/TrueRenderer-0.2.9.6.138-Setup-x64.exe)** | 0.2.9.6.138 · Beta |

<!-- macos-download:end -->

**[Request beta access by email](mailto:truerenderer@gmail.com)** · Editing works offline after sign-in.

- **Mac** · Apple Silicon, macOS 13 or later. The PKG is unsigned. The app is ad-hoc signed and has no Apple notarization.
- **Windows** · Windows 10 or 11 x64. The EXE installer is unsigned.

**Version differences** · The screenshots show Mac builds 164 and 165. The [Mac preview](#mac-preview) covers newer features through build 180, ahead of the downloads above. Windows build 138 predates per-frame film development, editable text and shapes, and PSD/PSB exchange.

<details>
<summary><strong>Updates, release notes and checksums</strong></summary>

For updates, quit TrueRenderer and back up your catalogue and projects before installing.

[Mac release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.7.155-macos.20261217) · [Windows release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.6.138-windows.20261204)

[Mac checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.7.155-macos.20261217/SHA256SUMS.txt) · [Windows checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.6.138-windows.20261204/TrueRenderer-0.2.9.6.138-Setup-x64.exe.sha256) · [All releases](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases)

</details>

## Key features

| Workspace | What you can do |
| --- | --- |
| [Photo management](#photo-management-and-comparison) | Compare the same detail across a burst and group your favourite frames. |
| [RAW development](#raw-development) | Give a series a consistent look while keeping each frame editable. |
| [Light and colour](#light-and-colour-adjustments) | Shift the blue of a sky or shape the contrast of a monochrome print. |
| [Selections and masks](#selections-and-masks) | Isolate a face, a mountain skyline or a narrow band of midtones. |
| [Retouching](#retouching-and-transformations) | Even out skin tone while keeping fine texture on a separate layer. |
| [Layers and composition](#layers-and-composition) | Combine photographs, editable type and vector shapes in a single project. |
| [Film development](#film-development) | Bring a roll into the catalogue with a different conversion for each negative. |
| [Import and export](#import-and-export) | Share layered projects or export finished photographs for print and screen. |

## Mac preview

*Mac build 180 · Preview features beyond the downloads above.*

[Match colour](#colour-across-a-series) · [Merge photos](#merge-photos) · [AI assistant](#ai-assistant) · [RAW camera coverage](#raw-development)

### Colour across a series

One sunset can set the palette for a whole collection. **Match colour** can extract a look from one photograph, adapt it to a different scene or learn from aligned before-and-after versions of the same shot. The grade stays on an editable layer.

**Check series** previews which photographs would change, which already fit and which need individual attention. A reusable style card can carry a global colour layer between TrueRenderer and TrueNegative. Each frame can retain its own light.

<details>
<summary><strong>Colour samples, palettes and LUTs</strong></summary>

- **Selective matching** compares regions or links up to six colour pairs. Shadows, midtones and highlights have independent controls, with protection for skin tones, neutrals and up to six chosen hues.
- **Extract look** estimates a grade from the reference alone. A locked look repeats the same transformation across photographs. A movable divider reveals the change.
- **Palettes** show HEX, RGB and OKLCH values. Collections hold up to 12 hand-picked colours from different photographs and export to ASE, SVG, CSV or CSS.
- **3D LUT export** supports sRGB `.cube` at 17³, 33³ or 65³ and Hald 8 as a 16-bit PNG. Native projects read `.cube` grids up to 33³.

</details>

### Merge photos

A landscape can hold detail from the nearest rock to the distant ridge. A night sequence can trace headlights along a winding road. **Merge photos** combines 2 to 1,000 compatible frames of the same dimensions, either all RAW or all developed images.

<details>
<summary><strong>HDR, noise reduction, focus stacking, astrophotography and light trails</strong></summary>

| Mode | Result |
| --- | --- |
| **HDR** | Combines exposures for detail in bright skies and dark foregrounds. |
| **Noise reduction** | Averages repeated exposures to reduce random noise. |
| **Focus stacking** | Brings detail from different focus distances into one photograph. |
| **Astrophotography** | Aligns stars across frames with optional rejection of extreme values. |
| **Light trails** | Builds continuous trails from the brightest parts of successive exposures. |

Overlay and difference views reveal alignment errors. Position, rotation, scale, exposure, contrast, warmth and saturation can be fine-tuned per frame. HDR and noise reduction can suppress ghosting. The result can be a native project or a 32-bit floating-point TIFF in linear Rec.2020. Separate layers keep individual frames editable, up to 256 layers and 2 GiB within available memory.

</details>

### AI assistant

A portrait retouch can look right at screen size and lose too much skin texture up close. The assistant pairs the full photograph with synchronised **1:1 details**, compares variants with the original and flags changes in texture, colour and areas outside sRGB. You decide which proposal enters the edit history. Optional local memory keeps preferences and feedback by project or camera.

<details>
<summary><strong>Visual search, batch edits and portrait retouching</strong></summary>

- **Visual search** finds photographs by description or example within an authorised selection. An optional local model and companion client can narrow a colour proposal to matching frames. Contact sheets bring candidates together for ratings, keywords, albums, stacks and virtual copies.
- **Batch previews** compare a selection before and after a change. A reference frame can supply just the chosen adjustments. Reusable style cards can adapt to a whole image, a region or one face.
- **Measurements** include exposure comparisons, RGB histograms, waveform, vectorscope, false colour and ΔE00 colour differences. An authorised client can compare up to eight edit variants against limits for clipping and texture.
- **Local analysis** maps sharpness, noise, texture, colour, halos, dust and scratches. Selections can isolate a subject, facial features, sky or vegetation. A portrait check compares skin samples before and after the edit. Sampled repair areas and protected regions help preserve fine detail.
- **Compare repairs** tests up to four source areas with cloning, healing or both in sequence. It checks the full width of the repair and can recommend keeping the original.
- **Connected tools** include continuous visual review, a magnifier and a virtual pointer for samples, selections and strokes. Direct controls and measurements work without an AI model. The assistant can use a local vision model or an optional external service. Time-limited access connects authorised clients through the local API, CLI or MCP.

</details>

**No extra AI subscription is required.** If your existing AI subscription includes image editing, **Generate and edit** lets you copy the image and instructions to your provider’s app and paste the result back. You can also run AI models locally on your Mac without a subscription or usage credits.

Optional image API requests require your confirmation and may be billed separately by the provider.

<details>
<summary><strong>Generate and edit · removal, fill, canvas expansion and text to image</strong></summary>

A mask confines a repair to the cable crossing a clear sky. Other options fill a selection, transform the whole photograph, extend the canvas or create an image from text. Up to three variants can be compared at adjustable opacity, with checks for visible seams and changes in grain.

The result can sit on a new masked layer in an existing project. A developed photograph can become a separate layered project or a 16-bit PNG. The built-in manager downloads, verifies and removes six optional model profiles on Apple Silicon with Python 3. LaMa specialises in repairs. SD 1.5, SDXL, SDXL Lightning, FLUX.2 Klein 4B and Z-Image Turbo support local creation up to 4,096 × 4,096 px.

</details>

### A note from Antonio on photography and AI

> For me, photography is a deeply human and personal process. It’s made by people, for people.
>
> From the moment I press the shutter to the final adjustment, I make countless small choices. Sometimes a single change seems insignificant. Then I look at the photograph again and see my vision taking shape in the sum of those choices.
>
> I also know how much AI can help people who make a living from photography. In commercial and industrial work, letting AI repeat the same correction across hundreds of photographs can save hours.
>
> The very step I’d happily leave to AI might be the one you care about most. That’s why I want you to decide whether, when and how to use AI in TrueRenderer.
>
> **Antonio, creator of TrueRenderer**

## Photo management and comparison

Ratings, colour labels and keywords bring the strongest frames from a shoot into view. Smart albums update as your choices change. Stacks keep a burst together, and virtual copies let you explore different edits without duplicating the source file.

<a href="assets/readme-grid-panel.jpg"><img src="assets/readme-grid-panel.jpg" width="1000" alt="Four landscapes in a two-by-two grid with Grand Teton – Sunrise selected and its camera settings on the right"></a>

### Side-by-side and wipe comparisons

Linked zoom keeps the same detail in view across two frames. Side by side, differences in framing stand out. A movable divider reveals subtle changes in focus and colour.

| Side by side | Wipe |
| --- | --- |
| [![Two Grand Teton photographs side by side](assets/readme-compare-panel.jpg)](assets/readme-compare-panel.jpg) | [![A draggable divider between two Grand Teton photographs](assets/readme-wipe.jpg)](assets/readme-wipe.jpg) |

### Photo information and edit history

| Tool | Controls |
| --- | --- |
| **Information**<br><br>Shows camera and lens data, ratings, labels and keywords. | <a href="assets/readme-information-panel.jpg"><img src="assets/readme-information-panel.jpg" width="290" alt="Histogram, file details, camera settings and rating for Grand Teton – Sunrise"></a> |
| **History**<br><br>Tracks edits separately for each virtual copy. | <a href="assets/readme-history-panel.jpg"><img src="assets/readme-history-panel.jpg" width="290" alt="Edit history with an exposure change and the earliest retained state"></a> |

## RAW development

A single white balance correction can carry across an entire shoot. Exposure and crop can stay specific to each frame.

Compatible RAW files offer **Photographic** and **Linear** rendering. The Develop workspace brings together tone curves, lens corrections, noise reduction, sharpening and grain.

**Photographic v6** in the Mac preview refines midtones and colour for selected camera settings, including recognised Sony α7 III and Nikon D850 files. Linear rendering remains available for a neutral starting point.

<details>
<summary><strong>Mac preview · RAW files tested across 89 camera models</strong></summary>

The test set covers 98 original files and 92 recording modes. Compatibility depends on the exact file dimensions, bit depth and compression used by each camera. Other settings on a listed body can produce a different RAW format.

| Camera | RAW | Models in the test set |
|---|---|---|
| Canon | CR2 | EOS 1200D, EOS 1300D, EOS 200D, EOS 400D, EOS 60D, EOS 800D |
| Canon | CR3 | EOS 250D, EOS M50 Mark II, EOS M6 Mark II, EOS R, EOS R100, EOS R5, EOS R50, EOS R7, EOS R8 |
| Fujifilm | RAF | GFX100S II, GFX50S II, X-A7, X-S20, X-T20, X-T200, X-T5 |
| Nikon | NEF | 1 S1, D300, D3000, D3100, D3200, D3300, D3400, D3500, D3X, D40, D500, D5100, D6, D60, D7100, D750, D780, D800, D850, D90, Z f, Z fc, Z5II, Z6II, Z6III, Z8 |
| OM System | ORF | OM-1, OM-3 |
| Olympus | ORF | E-450, E-510, OM-D E-M10 Mark II, OM-D E-M10 Mark IIIs, PEN E-P7, PEN E-PL10 |
| Panasonic | RW2 | Lumix G10, Lumix G100 (DC-G100 and DC-G110), Lumix G100D, Lumix G2, Lumix G7, Lumix G9 II, Lumix G90, Lumix GF2, Lumix GF8, Lumix GH5 II, Lumix GM1, Lumix GM1S, Lumix S1 IIE, Lumix S1R II, Lumix S5 IIX |
| Sony | ARW | FX2, FX30, α1, α380, α560, α58, α6000, α6100, α6700, α7 II, α7 III, α7 V, α7C, α7R, α7R V, α7S III, α900, α99 |

</details>

<details>
<summary><strong>Preview modes and performance settings</strong></summary>

Preview size is independent of export resolution.

| Preview | Detail |
| --- | --- |
| **Embedded** | The camera’s JPEG, when available. Sensor white balance is unavailable. |
| **Standard** | Up to 2,048 pixels on the long edge for browsing and editing. |
| **Full** | Native resolution for checking focus, grain and fine repairs, even on a single frame. |

Processing, display precision, edit history and preview cache size are configurable.

<a href="assets/readme-performance.jpg"><img src="assets/readme-performance.jpg" width="510" alt="Performance settings with photo history, display precision and processing controls"></a>

</details>

## Light and colour adjustments

A sample of the winter sky above Grand Teton sets the starting blue on the **Vectorscope**. A drag shifts that blue towards a new hue. The radius controls how much neighbouring colours change, and the correction stays editable on its own layer.

<a href="assets/readme-vectorscope.jpg"><img src="assets/readme-vectorscope.jpg" width="880" alt="Adjust color showing a sampled sky colour, its target and the radius of the correction on Grand Teton in winter"></a>

### Light and colour controls

Sixteen adjustments range from precise RGB curves to four-wheel grading and black-and-white mixing. A mask can limit any of them to a single part of the photograph.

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

<details>
<summary><strong>24 quick adjustments and a handwritten signature · Mac build 165 preview</strong></summary>

Each quick adjustment creates an editable layer. Hue and saturation masks, tonal blending and sky selection narrow its reach. The saturation histogram separates muted, medium and vivid colours. A mask can hold the foreground steady as the night sky gains contrast. A handwritten signature has its own colour, size and position.

| Group | Quick adjustments |
| --- | --- |
| **Color** | Balance color cast · Pale yellows · Blue haze · Cool highlights · Twilight · Strong colors · Warm light |
| **Light and sky** | Deep sky · Select sky · Quick development · Compress range · Tone and color · Bright lights |
| **Night** | Green lights · Night filter · Milky Way · Hot pixels |
| **Finishing** | Soft glow · Lift lights · Protected whites · Soft contrast · Lifted blacks · Soft vignette · Adaptive sharpening |

</details>

**Photo actions** (Mac preview) · Reusable sequences capture changes to Develop settings and newly added layers in up to 32 steps. A saved `.traction` file repeats the treatment on another photograph. Recorded masks and automatic settings retain their original measurements. One undo reverses the sequence.

## Selections and masks

The turquoise overlay follows the snowy ridge. Automatic selection isolates the peak, and a brush or lasso refines the saved mask. Portrait selections can target individual facial features. Nine selection tools cover geometric shapes, colour ranges and freehand outlines.

| Automatic selection · mountain peak | Saved mask · edge refinement |
| --- | --- |
| <a href="assets/readme-automatic-selection.jpg"><img src="assets/readme-automatic-selection.jpg" width="440" alt="Guided box and foreground and background strokes around a snowy peak with the selection in turquoise"></a> | <a href="assets/readme-edit-mask.jpg"><img src="assets/readme-edit-mask.jpg" width="440" alt="The saved Summit mask in turquoise with brush, lasso and edge controls"></a> |

### Luminance preview

Histogram masks can target luminance or an individual RGB channel. This luminance mask picks out the midtones in pink. Four handles on the histogram set the brightness range and soften the transition into shadow and snow.

<a href="assets/readme-histogram-mask.jpg"><img src="assets/readme-histogram-mask.jpg" width="880" alt="Four luma handles select midtones in the winter landscape, shown in pink"></a>

<details>
<summary><strong>Explore five mask controls</strong></summary>

| Tool | Controls |
| --- | --- |
| **Brush mask**<br><br>Defines an area with adjustable brush size and feathering. | <a href="assets/readme-mask-brush.jpg"><img src="assets/readme-mask-brush.jpg" width="290" alt="Brush mask controls"></a> |
| **Gradient mask**<br><br>Fades an adjustment along a straight line. | <a href="assets/readme-mask-gradient.jpg"><img src="assets/readme-mask-gradient.jpg" width="290" alt="Gradient mask controls"></a> |
| **Radial mask**<br><br>Targets the inside or outside of a soft ellipse. | <a href="assets/readme-mask-radial.jpg"><img src="assets/readme-mask-radial.jpg" width="290" alt="Radial mask controls"></a> |
| **Luminance mask**<br><br>Isolates a range of brightness values. | <a href="assets/readme-mask-luminance.jpg"><img src="assets/readme-mask-luminance.jpg" width="290" alt="Luminance mask controls"></a> |
| **Colour mask**<br><br>Targets a sampled range of hue, chroma and luminance. | <a href="assets/readme-mask-color.jpg"><img src="assets/readme-mask-color.jpg" width="290" alt="Colour mask controls"></a> |

</details>

## Retouching and transformations

**Clone** repeats a sampled texture. **Heal** blends it into the colour of its new surroundings. Both work on the current layer or a separate retouching layer, with pressure support for pen tablets.

### Live brush previews

*Mac build 165 preview* · The same striped sample produces two different repairs below. The preview shows how radius, hardness and spacing affect the stroke before it touches the photograph.

| Brush · paint a stroke | Clone · copy texture | Heal · match the background |
| --- | --- | --- |
| <a href="assets/readme-paint-trial.png"><img src="assets/readme-paint-trial.png" width="284" alt="Blue brush stroke and tip preview"></a> | <a href="assets/readme-clone-trial.png"><img src="assets/readme-clone-trial.png" width="284" alt="Clone preview repeating a warm striped texture"></a> | <a href="assets/readme-heal-trial.png"><img src="assets/readme-heal-trial.png" width="284" alt="Heal preview blending the same texture into blue"></a> |

### Brushes, repairs, transforms and selections

<a href="assets/readme-retouch-overview.jpg"><img src="assets/readme-retouch-overview.jpg" width="330" alt="Tools showing the layer destination, brush tools, warps and nine selection tools"></a>

<details>
<summary><strong>Explore 16 navigation, transform, brush and selection panels</strong></summary>

| Tool | Controls |
| --- | --- |
| **Navigate**<br><br>Pans and zooms from a fitted view to native resolution. | <a href="assets/readme-navigate-panel.jpg"><img src="assets/readme-navigate-panel.jpg" width="290" alt="Navigate controls"></a> |
| **Move**<br><br>Positions, rotates and scales photos or layers. | <a href="assets/readme-transform-panel.jpg"><img src="assets/readme-transform-panel.jpg" width="290" alt="Move controls"></a> |
| **Brush**<br><br>Paints with variable size, hardness, opacity and spacing. | <a href="assets/readme-brush-panel.jpg"><img src="assets/readme-brush-panel.jpg" width="290" alt="Brush controls"></a> |
| **Eraser**<br><br>Removes pixels with hard or feathered edges. | <a href="assets/readme-eraser-panel.jpg"><img src="assets/readme-eraser-panel.jpg" width="290" alt="Eraser controls"></a> |
| **Clone**<br><br>Copies texture from a sampled area. | <a href="assets/readme-clone-panel.jpg"><img src="assets/readme-clone-panel.jpg" width="290" alt="Clone brush with three source slots, spacing, alignment and sample preview controls"></a> |
| **Heal**<br><br>Blends sampled texture into the surrounding colour. | <a href="assets/readme-heal-panel.jpg"><img src="assets/readme-heal-panel.jpg" width="290" alt="Heal controls"></a> |
| **Quick heal (Spot)**<br><br>Repairs small blemishes using nearby detail automatically. | <a href="assets/readme-quick-heal-panel.jpg"><img src="assets/readme-quick-heal-panel.jpg" width="290" alt="Quick heal controls"></a> |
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

### Tone and texture

**Dodge and burn** shapes light and shadow with a brush. A temporary black-and-white view makes the shading easier to judge.

**Frequency separation** puts tone and texture on separate layers. In a portrait, that means skin tone can change while fine detail stays intact. The texture layer can retain colour detail or use luminance alone.

| Dodge and burn | Frequency separation | Tone and texture layers |
| --- | --- | --- |
| <a href="assets/readme-dodge-burn.jpg"><img src="assets/readme-dodge-burn.jpg" width="275" alt="Dodge and burn presets, exposure, tonal range and brush settings"></a> | <a href="assets/readme-frequencies.jpg"><img src="assets/readme-frequencies.jpg" width="275" alt="Frequency Separation showing Gaussian radius and the low and high samples from Avalanche Lake"></a> | <a href="assets/readme-frequency-bands.jpg"><img src="assets/readme-frequency-bands.jpg" width="275" alt="Project band views and shortcuts to retouch tone or texture"></a> |

### Liquify and Mesh Warp

Liquify reshapes contours with a brush while protected areas stay in place. Mesh Warp uses an editable grid for broader changes, with a 1:1 comparison against the original.

| Liquify | Mesh Warp |
| --- | --- |
| <a href="assets/readme-liquify.jpg"><img src="assets/readme-liquify.jpg" width="440" alt="Liquify controls and the winter landscape in the preview"></a> | <a href="assets/readme-warp-grid.jpg"><img src="assets/readme-warp-grid.jpg" width="440" alt="A four-by-four mesh positioned across Grand Teton in winter"></a> |

## Layers and composition

<a href="assets/readme-alps.jpg"><img src="assets/readme-alps.jpg" width="1000" alt="The Alpi mountain illustration with editable text and an isolated group in a 20-layer project"></a>

*Alpi combines a sunset, vector shapes and editable type in 20 layers. The title, altitude and colour treatment can each change independently.*

Layer opacity and tonal fades let a second image blend into the shadows while the highlights of the first stay visible. Masks combine painted areas, gradients, brightness ranges and colours.

### Layer controls and native project files

<a href="assets/readme-layers-overview.jpg"><img src="assets/readme-layers-overview.jpg" width="330" alt="Part of the Alpi stack with an adjustment, isolated group and editable text layers"></a>

- **Composition** supports text on paths, vector masks, gradients, patterns and layer effects.
- **Shared objects** update across all instances. **Layer comps** store alternate layouts in one project.
- **Adjustments and filters** support masks, clipping and 3D LUTs from `.cube` files.
- **Saved channels** store selections and support spot plate previews for print.
- **Native projects** (`.truerenderer`) preserve editable settings, selections, masks and frequency bands. The advanced format can embed RAW originals.

<details>
<summary><strong>Canvas, layer and filter tools</strong></summary>

A new canvas can hold empty transparent layers and imported images. The layer stack controls order, visibility, opacity and blending. A duplicate keeps one layer’s settings, while a copy of the visible composite captures the combined result.

A selection can become a layer mask. Copying or cutting the selected pixels puts them on a separate layer. Editable blur softens detail on a chosen layer. Multiscale noise reduction treats luminance and colour noise independently.

</details>

## Film development

Two negatives on the same strip can need very different colour corrections. On Mac, TrueRenderer imports TIFF batches from [TrueNegative](https://github.com/antoniodicoratoinfodev/TrueNegative-releases) with each frame’s orientation, film base, white balance and development settings. Colour conversion offers automatic analysis, manual RGB ranges and linear density. In the Mac preview, the combined plan includes launching TrueNegative from the catalogue and sending masters directly back to TrueRenderer.

## Import and export

Soft proofing previews the destination profile on screen. JPEG, PNG and TIFF exports support custom dimensions and colour profiles. Compatible RAW files also support DNG mosaic export.

**Mac preview** · Web, Smartphone and Social presets produce sRGB JPEGs with long edges of up to 2,048, 1,600 and 1,350 px respectively. A vertical 4:5 crop fits a 1,080 × 1,350 post. These copies omit camera and GPS metadata.

<a href="assets/readme-export-panel.jpg"><img src="assets/readme-export-panel.jpg" width="290" alt="JPEG export settings for Grand Teton – Sunrise with quality, colour profile and output size"></a>

### PSD and PSB

**Import** supports files up to 256 MiB. TrueRenderer can reconstruct compatible layers, groups, text, shapes and objects, or open the saved composite as a single image.

**Layered export** supports 8- and 16-bit RGB, 32-bit floating-point RGB in linear Rec.2020 and compatible 8- or 16-bit CMYK projects with their separations and profile.

Some effects may flatten, and blending or colours can change in other apps. The native project preserves the editable original. Attachments may include hidden layers and metadata.

## Workspace themes

Floating tools and saved layouts keep the controls you use most within reach. In the **Mac preview**, each edge can hide independently, including the top bars and filmstrip. Individual Develop sections switch off and back on with their settings intact.

Six themes, four tab styles and colour or monochrome icons customise the workspace. The cover shows Standard. The other five themes appear below.

<table>
<tr><td align="center"><a href="assets/readme-theme-black.jpg"><img src="assets/readme-theme-black.jpg" width="420" alt="Grand Teton – Sunrise in the Black theme"></a><br><strong>Black</strong></td><td align="center"><a href="assets/readme-theme-black-soft.jpg"><img src="assets/readme-theme-black-soft.jpg" width="420" alt="Grand Teton – Sunrise in the Soft black theme"></a><br><strong>Soft black</strong></td></tr>
<tr><td align="center"><a href="assets/readme-theme-neutral-gray.jpg"><img src="assets/readme-theme-neutral-gray.jpg" width="420" alt="Grand Teton – Sunrise in the Neutral gray theme"></a><br><strong>Neutral gray</strong></td><td align="center"><a href="assets/readme-theme-white-80.jpg"><img src="assets/readme-theme-white-80.jpg" width="420" alt="Grand Teton – Sunrise in the White 80% theme"></a><br><strong>White 80%</strong></td></tr>
<tr><td align="center" colspan="2"><a href="assets/readme-theme-white.jpg"><img src="assets/readme-theme-white.jpg" width="420" alt="Grand Teton – Sunrise in the White theme"></a><br><strong>White</strong></td></tr>
</table>

<p align="center"><strong><a href="#downloads">Download TrueRenderer for Mac or Windows</a></strong> · <a href="mailto:truerenderer@gmail.com?subject=TrueRenderer%20beta%20access">Request beta access</a></p>

## Rights and credits

TrueRenderer is proprietary software, available with the owner's permission under its [license](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/LICENSE). See [third-party notices and photograph credits](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/NOTICE.md).

The Alpi illustration is a TrueRenderer project. The four landscape samples are in the public domain. David Restivo photographed Grand Teton – Sunrise and Avalanche Lake for the National Park Service. Grand Teton – Winter and Zion – The Watchman are credited to the National Park Service.
