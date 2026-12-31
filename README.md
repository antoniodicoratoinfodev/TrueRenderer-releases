<p align="center"><img src="assets/truerenderer-logo.png" width="135" alt="TrueRenderer"></p>

<h1 align="center">TrueRenderer</h1>

<p align="center"><strong>RAW development, colour grading and layered retouching for macOS and Windows</strong><br>Coming soon for Windows on Arm, Intel Macs, Linux (x64 and ARM64), Android and iOS</p>

<p align="center"><strong>The best demosaicing engine for your RAW files. Bring out the best in your photographs.</strong></p>

<p align="center">TrueRenderer’s next generation demosaicing engine makes the most of the data captured by today’s sensors, revealing fine textures, subtle shifts in colour and smooth tonal transitions. TrueRenderer gives the same care to RAW files from earlier generations of cameras, including models long out of production, to bring out their full potential and reveal details that modern RAW developers often overlook.</p>

<p align="center"><strong>Because a camera that’s no longer in production deserves just as much attention as one that’s just hit the market.</strong></p>

<p align="center">Create multiple versions of any photograph. Each version has its own edit history in your local catalogue, so you can revisit an earlier step or pick up where you left off without affecting the other versions. Editing is non-destructive, so your original file always stays intact.</p>

<p align="center"><strong><a href="#downloads">Download the beta</a></strong> · <a href="mailto:truerenderer@gmail.com?subject=TrueRenderer%20beta%20access">Request beta access</a> · <a href="#mac-beta">Mac beta · Colour, merging &amp; AI</a> · <a href="#key-features">Key features</a> · <a href="#workspace-themes">Workspace themes</a></p>

<p align="center"><a href="assets/readme-theme-standard.jpg"><img src="assets/readme-theme-standard.jpg" width="1000" alt="Grand Teton – Sunrise in the Develop workspace with white balance, Light controls and the filmstrip"></a></p>

## Downloads

<!-- macos-download:start -->

| Platform | Download | Version |
|---|---|---|
| **macOS · Apple Silicon** | **[Download for Mac — Installer PKG · 113 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.3.4.0.193-macos.20261230/TrueRenderer-0.3.4.0.193-macos-arm64.pkg)** | 0.3.4.0.193 · Beta |
| **Windows · x64** | **[Download for Windows — Installer EXE · 33 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.3.1.0.181-windows.20261222/TrueRenderer-0.3.1.0.181-Setup-x64.exe)** | 0.3.1.0.181 · Beta |
| **Windows · ARM64** | **Coming soon** | — |
| **macOS · Intel** | **Coming soon** | — |
| **Linux · x64** | **Coming soon** | — |
| **Linux · ARM64** | **Coming soon** | — |
| **Android** | **Coming soon** | — |
| **iOS** | **Coming soon** | — |

<!-- macos-download:end -->

**[Request beta access by email](mailto:truerenderer@gmail.com)** · Editing works offline after sign-in.

- **Mac** · Apple Silicon, macOS 13 or later. The PKG is unsigned. The app is ad-hoc signed and has no Apple notarization.
- **Windows** · Windows 10 or 11 x64. The EXE installer is unsigned.
- **Windows on Arm, Intel Macs, Linux (x64 and ARM64), Android and iOS** · Coming soon. System requirements will be listed here at launch.

*Screenshots show earlier Mac betas.*

### Updates, release notes and checksums

For updates, quit TrueRenderer and back up your catalogue and projects before installing.

[Mac release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.3.4.0.193-macos.20261230) · [Windows release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.3.1.0.181-windows.20261222)

[Mac checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.3.4.0.193-macos.20261230/SHA256SUMS.txt) · [Windows checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.3.1.0.181-windows.20261222/TrueRenderer-0.3.1.0.181-Setup-x64.exe.sha256) · [All releases](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases)

## Key features

| Workspace | What you can do |
| --- | --- |
| [Photo management](#photo-management-and-comparison) | Compare the same detail across a burst and group your favourite frames. |
| [RAW development](#raw-development) | Give a series a consistent look while keeping each frame editable. |
| [Light and colour](#light-and-colour-adjustments) | Shift the blue of a sky or shape the contrast of a monochrome print. |
| [Selections and masks](#selections-and-masks) | Isolate a face, a mountain skyline or a narrow band of midtones. |
| [AI tools for Mac](#ai-assistant) | Find similar photos, compare edits and fill a selection on a new layer. |
| [Retouching](#retouching-and-transformations) | Even out skin tone while keeping fine texture on a separate layer. |
| [Layers and composition](#layers-and-composition) | Combine photographs, editable type and vector shapes in a single project. |
| [Film development](#film-development) | Bring a roll into the catalogue with a different conversion for each negative. |
| [Import and export](#import-and-export) | Share layered projects or export finished photographs for print and screen. |

## Mac beta

*One look across a series, several exposures in a single frame, and an AI assistant when you want a second opinion.*

[Match colour](#colour-across-a-series) · [Merge photos](#merge-photos) · [AI tools](#ai-assistant) · [RAW development](#raw-development)

### Colour across a series

One sunset can set the palette for a whole collection. **Match colour** can extract a look from one photograph, adapt it to a different scene or learn from aligned before-and-after versions of the same shot. The grade stays on an editable layer.

**Learning from a pair** (Mac preview) · A touch of warmth on one cheek can stay local. Match colour gives less weight to small retouched areas when learning the overall grade.

**Check series** previews which photographs would change, which already fit and which need individual attention. A reusable style card can carry a global colour layer between TrueRenderer and TrueNegative. Each frame can retain its own light.

#### Colour samples, palettes and LUTs

- **Selective matching** lets you bring two skies closer in colour while protecting skin tones, neutrals and hand-picked hues. Pairs of colour samples guide the match, with separate control over shadows, midtones and highlights.
- **Extract look** estimates a grade from the reference alone. A locked look repeats the same transformation across photographs. A movable divider reveals the change.
- **Palettes** bring favourite colours from different photographs together in a collection you can share with a designer.
- **3D LUT export** saves a colour treatment for use in other projects.

### Merge photos

A landscape can hold detail from the nearest rock to the distant ridge. A night sequence can trace headlights along a winding road. **Merge photos** brings a sequence of RAW files or developed photographs together in a single image.

| Mode | Result |
| --- | --- |
| **HDR** | Combines exposures for detail in bright skies and dark foregrounds. |
| **Noise reduction** | Averages repeated exposures to reduce random noise. |
| **Focus stacking** | Brings detail from different focus distances into one photograph. |
| **Astrophotography** | Aligns stars across exposures to bring out faint detail in the night sky. |
| **Light trails** | Builds continuous trails from the brightest parts of successive exposures. |

Overlay and difference views make it easier to spot a misaligned frame. Each exposure can have its own framing, light and colour. Ghost reduction helps keep moving subjects from appearing twice. You can revisit each frame in a layered project or export the finished photograph as a TIFF.

### AI assistant

Find photos by description or example. Preview a colour match across a series, then compare skin tones and fine detail at **1:1**. You decide which edits to keep.

#### Generate and edit

Brush over a cable to remove it, extend a frame or create an image from text. Keep the result on a separate layer.

Local tools need no AI subscription. You choose which optional third-party models to download. Each model has its own licence. External API requests require confirmation and may cost extra.

**In development for Mac** · Preview **noisenotwelcome v9** on RAW and RGB images with separate noise reduction and sharpening controls. Match colour with the built-in algorithm, local masks or a compatible two-image service. When a tool needs **People and objects**, you can approve the download in **AI models**.

**noisenotwelcome v11.1** (Mac preview) · A further option for RAW and RGB photographs. **AI models** lists tools that are ready to use, shows download sizes and lets you find a model by name or by what it does.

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

At sunrise, the peaks catch the first light while the valley is still in shade. A gentle tone curve reveals the folds of the hillside and keeps the snow bright. White balance sets how much of that early warmth comes through.

In **Develop**, the same white balance can carry across a series while each frame keeps its own exposure and crop. Lens corrections, noise reduction, sharpening and grain give you control over the final details.

### RAW support for 89 camera models · Mac beta

| Brand | Camera models |
| --- | --- |
| **Canon** | EOS 1200D, EOS 1300D, EOS 200D, EOS 400D, EOS 60D, EOS 800D, EOS 250D, EOS M50 Mark II, EOS M6 Mark II, EOS R, EOS R100, EOS R5, EOS R50, EOS R7, EOS R8 |
| **Fujifilm** | GFX100S II, GFX50S II, X-A7, X-S20, X-T20, X-T200, X-T5 |
| **Nikon** | 1 S1, D300, D3000, D3100, D3200, D3300, D3400, D3500, D3X, D40, D500, D5100, D6, D60, D7100, D750, D780, D800, D850, D90, Z f, Z fc, Z5II, Z6II, Z6III, Z8 |
| **OM System** | OM-1, OM-3 |
| **Olympus** | E-450, E-510, OM-D E-M10 Mark II, OM-D E-M10 Mark IIIs, PEN E-P7, PEN E-PL10 |
| **Panasonic** | Lumix G10, Lumix G100 (DC-G100 and DC-G110), Lumix G100D, Lumix G2, Lumix G7, Lumix G9 II, Lumix G90, Lumix GF2, Lumix GF8, Lumix GH5 II, Lumix GM1, Lumix GM1S, Lumix S1 IIE, Lumix S1R II, Lumix S5 IIX |
| **Sony** | FX2, FX30, α1, α380, α560, α58, α6000, α6100, α6700, α7 II, α7 III, α7 V, α7C, α7R, α7R V, α7S III, α900, α99 |

*RAW support varies by recording mode, even on the same camera.*

**Photographic v9** (Mac preview) · Colour adjustments take the camera, hue and brightness into account. Saved edits keep their earlier rendering. The test collection now covers **91 camera models and 111 recording modes**, including the Panasonic Lumix DMC-TZ70.

### From the whole shoot to the finest detail

Lightweight previews make it easy to browse a shoot. At full resolution, you can check focus on an eyelash, judge the grain in a shadow or inspect the edge of a repair. Preview size leaves the final export resolution unchanged.

**Preview quality** (Mac preview) · Two controls beside the zoom show the setting for the whole shoot and the one for the current photograph. A single frame can open in full detail while the rest of the series keeps its lightweight previews.

<a href="assets/readme-performance.jpg"><img src="assets/readme-performance.jpg" width="510" alt="Performance settings with photo history, display precision and processing controls"></a>

## Light and colour adjustments

The **Vectorscope** lets you shift the blue of the winter sky above Grand Teton while keeping the snow neutral. A narrow adjustment picks out one shade of blue. A wider one brings neighbouring hues along. The change stays editable on its own layer.

<a href="assets/readme-vectorscope.jpg"><img src="assets/readme-vectorscope.jpg" width="880" alt="Adjust color showing a sampled sky colour, its target and the radius of the correction on Grand Teton in winter"></a>

### Light and colour controls

Sixteen adjustments range from precise RGB curves to four-wheel grading and black-and-white mixing. A mask can limit any of them to a single part of the photograph.

<a href="assets/readme-adjustments-overview.jpg"><img src="assets/readme-adjustments-overview.jpg" width="330" alt="The Adjustments palette with search, automatic selection, vectorscope and sixteen layer adjustments"></a>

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

### 24 quick adjustments and a handwritten signature · Mac beta

Each quick adjustment creates an editable layer. Hue and saturation masks, tonal blending and sky selection narrow its reach. The saturation histogram separates muted, medium and vivid colours. A mask can hold the foreground steady as the night sky gains contrast. A handwritten signature has its own colour, size and position.

| Group | Quick adjustments |
| --- | --- |
| **Color** | Balance color cast · Pale yellows · Blue haze · Cool highlights · Twilight · Strong colors · Warm light |
| **Light and sky** | Deep sky · Select sky · Quick development · Compress range · Tone and color · Bright lights |
| **Night** | Green lights · Night filter · Milky Way · Hot pixels |
| **Finishing** | Soft glow · Lift lights · Protected whites · Soft contrast · Lifted blacks · Soft vignette · Adaptive sharpening |

**Photo actions** (Mac beta) · A favourite sequence of Develop adjustments and new layers can become a reusable treatment for the next shoot. One undo reverses the whole sequence.

## Selections and masks

The turquoise overlay follows the snowy ridge. Automatic selection isolates the peak, and a brush or lasso refines the saved mask. Portrait selections can target individual facial features. Nine selection tools cover geometric shapes, colour ranges and freehand outlines.

| Automatic selection · mountain peak | Saved mask · edge refinement |
| --- | --- |
| <a href="assets/readme-automatic-selection.jpg"><img src="assets/readme-automatic-selection.jpg" width="440" alt="Guided box and foreground and background strokes around a snowy peak with the selection in turquoise"></a> | <a href="assets/readme-edit-mask.jpg"><img src="assets/readme-edit-mask.jpg" width="440" alt="The saved Summit mask in turquoise with brush, lasso and edge controls"></a> |

### Luminance preview

Histogram masks can target luminance or an individual RGB channel. This luminance mask picks out the midtones in pink. Four handles on the histogram set the brightness range and soften the transition into shadow and snow.

<a href="assets/readme-histogram-mask.jpg"><img src="assets/readme-histogram-mask.jpg" width="880" alt="Four luma handles select midtones in the winter landscape, shown in pink"></a>

### Mask tools

| Tool | Controls |
| --- | --- |
| **Brush mask**<br><br>Defines an area with adjustable brush size and feathering. | <a href="assets/readme-mask-brush.jpg"><img src="assets/readme-mask-brush.jpg" width="290" alt="Brush mask controls"></a> |
| **Gradient mask**<br><br>Fades an adjustment along a straight line. | <a href="assets/readme-mask-gradient.jpg"><img src="assets/readme-mask-gradient.jpg" width="290" alt="Gradient mask controls"></a> |
| **Radial mask**<br><br>Targets the inside or outside of a soft ellipse. | <a href="assets/readme-mask-radial.jpg"><img src="assets/readme-mask-radial.jpg" width="290" alt="Radial mask controls"></a> |
| **Luminance mask**<br><br>Isolates a range of brightness values. | <a href="assets/readme-mask-luminance.jpg"><img src="assets/readme-mask-luminance.jpg" width="290" alt="Luminance mask controls"></a> |
| **Colour mask**<br><br>Targets a sampled range of hue, chroma and luminance. | <a href="assets/readme-mask-color.jpg"><img src="assets/readme-mask-color.jpg" width="290" alt="Colour mask controls"></a> |

## Retouching and transformations

**Clone** repeats a sampled texture. **Heal** blends it into the colour of its new surroundings. Both work on the current layer or a separate retouching layer, with pressure support for pen tablets.

### Live brush previews

The same striped sample produces two different repairs below. The preview shows how radius, hardness and spacing affect the stroke before it touches the photograph.

| Brush · paint a stroke | Clone · copy texture | Heal · match the background |
| --- | --- | --- |
| <a href="assets/readme-paint-trial.png"><img src="assets/readme-paint-trial.png" width="284" alt="Blue brush stroke and tip preview"></a> | <a href="assets/readme-clone-trial.png"><img src="assets/readme-clone-trial.png" width="284" alt="Clone preview repeating a warm striped texture"></a> | <a href="assets/readme-heal-trial.png"><img src="assets/readme-heal-trial.png" width="284" alt="Heal preview blending the same texture into blue"></a> |

### Brushes, repairs, transforms and selections

<a href="assets/readme-retouch-overview.jpg"><img src="assets/readme-retouch-overview.jpg" width="330" alt="Tools showing the layer destination, brush tools, warps and nine selection tools"></a>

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

### Canvas, layer and filter tools

A new canvas can hold empty transparent layers and imported images. The layer stack controls order, visibility, opacity and blending. A duplicate keeps one layer’s settings, while a copy of the visible composite captures the combined result.

A selection can become a layer mask. Copying or cutting the selected pixels puts them on a separate layer. Editable blur softens detail on a chosen layer. Multiscale noise reduction treats luminance and colour noise independently.

## Film development

Two negatives on the same strip can need very different colour corrections. On Mac, TrueRenderer imports TIFF batches from [TrueNegative](https://github.com/antoniodicoratoinfodev/TrueNegative-releases) with each frame’s orientation, film base, white balance and development settings. Colour conversion offers automatic analysis, manual RGB ranges and linear density. In the Mac beta, the combined plan includes launching TrueNegative from the catalogue and sending masters directly back to TrueRenderer.

## Import and export

**Soft proofing** gives you a preview of how colours will look in print. JPEG, PNG and TIFF exports let you tailor size and colour to each delivery. DNG export is also available for supported RAW files.

**Mac beta** · Web, Smartphone and Social presets create JPEGs sized for sharing, with camera details and GPS location left out. A vertical crop gives a portrait room to fill a phone screen.

<a href="assets/readme-export-panel.jpg"><img src="assets/readme-export-panel.jpg" width="290" alt="JPEG export settings for Grand Teton – Sunrise with quality, colour profile and output size"></a>

### PSD and PSB

**Import** keeps supported layers, groups, text, shapes and objects editable. A magazine cover can gain a new headline or a different crop without rebuilding the layout. You can also open the finished composition as one image.

**Layered export** keeps supported elements editable for the next round of revisions, with RGB options for screen and CMYK for print.

Some effects may flatten, and blending or colours can change in other apps. The native project preserves the editable original. Attachments may include hidden layers and metadata.

## Workspace themes

Floating tools and saved layouts keep the controls you use most within reach. In the **Mac beta**, each edge can hide independently, including the top bars and filmstrip. Individual Develop sections switch off and back on with their settings intact.

**Menu and tools** (Mac preview) · The menu groups commands by category. The Tools grid gives every tool the same space and type size. Develop switches come in ten styles, from a round graphite button to a power symbol with a text label.

Six themes, four tab styles and colour or monochrome icons customise the workspace. The cover shows Standard. The other five themes appear below.

<table>
<tr><td align="center"><a href="assets/readme-theme-black.jpg"><img src="assets/readme-theme-black.jpg" width="420" alt="Grand Teton – Sunrise in the Black theme"></a><br><strong>Black</strong></td><td align="center"><a href="assets/readme-theme-black-soft.jpg"><img src="assets/readme-theme-black-soft.jpg" width="420" alt="Grand Teton – Sunrise in the Soft black theme"></a><br><strong>Soft black</strong></td></tr>
<tr><td align="center"><a href="assets/readme-theme-neutral-gray.jpg"><img src="assets/readme-theme-neutral-gray.jpg" width="420" alt="Grand Teton – Sunrise in the Neutral gray theme"></a><br><strong>Neutral gray</strong></td><td align="center"><a href="assets/readme-theme-white-80.jpg"><img src="assets/readme-theme-white-80.jpg" width="420" alt="Grand Teton – Sunrise in the White 80% theme"></a><br><strong>White 80%</strong></td></tr>
<tr><td align="center" colspan="2"><a href="assets/readme-theme-white.jpg"><img src="assets/readme-theme-white.jpg" width="420" alt="Grand Teton – Sunrise in the White theme"></a><br><strong>White</strong></td></tr>
</table>

<p align="center"><strong><a href="#downloads">Download for Apple Silicon or Windows x64</a></strong> · <a href="mailto:truerenderer@gmail.com?subject=TrueRenderer%20beta%20access">Request beta access</a><br>Coming soon for Windows on Arm, Intel Macs, Linux (x64 and ARM64), Android and iOS</p>

## Rights and credits

TrueRenderer is proprietary software. Beta use requires the owner’s permission. See the [TrueRenderer licence](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/LICENSE) and the third-party notices supplied with your version in `ThirdPartyNotices`.

The Alpi illustration is a TrueRenderer project. The four landscape samples are in the public domain. David Restivo photographed Grand Teton – Sunrise and Avalanche Lake for the National Park Service. Grand Teton – Winter and Zion – The Watchman are credited to the National Park Service.
