<h1 align="center">TrueRenderer</h1>

<p align="center"><a href="assets/readme-theme-standard.jpg"><img src="assets/readme-theme-standard.jpg" width="1000" alt="Grand Teton – Sunrise in the Develop workspace with white balance, Light controls and the filmstrip"></a></p>

TrueRenderer is a desktop workspace for choosing photographs, developing RAW files and retouching in layers. The catalogue and edits stay on your computer. You can return to a photograph, compare versions and export a new file while keeping the original intact.

[Download the beta](#downloads) · [Explore the workspace](#explore-the-workspace) · [Browse the tools](#tool-gallery) · [Workspace themes](#workspace-themes)

## Downloads

<!-- macos-download:start -->

| Platform | Download | Version |
|---|---|---|
| **macOS · Apple Silicon** | **[Download for Mac — Installer PKG · 68 MB](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.5-macos.20261129/TrueRenderer-0.2.9.5-macos.20261129-arm64.pkg)** | 0.2.9.5 · Beta |
| **Windows · x64** | **[Download for Windows — EXE](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.2-windows.20261119/TrueRenderer-0.2.9.2-Setup-x64.exe)** | 0.2.9.2 · Beta |

<!-- macos-download:end -->

**Try TrueRenderer in beta.** Request an account at [truerenderer@gmail.com](mailto:truerenderer@gmail.com), then sign in to edit offline.

<details>
<summary>Installation, release notes and checksums</summary>

On macOS, open the PKG installer and launch TrueRenderer from Applications. On Windows 10/11 x64, run the EXE installer and launch TrueRenderer from the Start menu. Quit TrueRenderer before installing an update. Check the release notes for installation details specific to your platform.

[Mac release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.5-macos.20261129) · [Windows release notes](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/tag/v0.2.9.2-windows.20261119)

[Mac checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.5-macos.20261129/SHA256SUMS.txt) · [Windows checksum](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases/download/v0.2.9.2-windows.20261119/TrueRenderer-0.2.9.2-Setup-x64.exe.sha256) · [All releases](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/releases)

</details>

## Explore the workspace

The photographs below are the four National Park Service samples that ship with TrueRenderer. Each image opens the full-screen view from the macOS 0.2.9.5 beta (build 112). The Windows download is version 0.2.9.2 and has a different feature set.

Start in **Develop** to choose a photo profile, set white balance and balance highlights against shadows. Copy selected adjustments to other frames to give a series a consistent starting point. In the macOS beta, grain has separate controls for strength and size.

### Sample a colour on the photograph

In Develop, move over the image to read the pixel in the RGB histogram. Open **Vectorscope → Adjust color**, click a colour on the photograph and drag its point on the scope. The radius sets how far the correction extends into neighbouring colours. **Before correction** lets you check the result before saving it as an editable layer.

<a href="assets/readme-vectorscope.jpg"><img src="assets/readme-vectorscope.jpg" width="940" alt="Grand Teton – Sunrise beside the vectorscope, with source and target chroma points"></a>

*Grand Teton – Sunrise. The two points on the scope mark the sampled colour and the target of the correction.*

### Select a range of tones

Choose **Mask** beside the histogram. The inner handles set the range that receives the full adjustment. The outer handles feather each edge. Switch between the photograph, the overlay and the mask by itself, then apply it and adjust the new layer.

<a href="assets/readme-histogram-mask.jpg"><img src="assets/readme-histogram-mask.jpg" width="940" alt="Luma histogram with four handles and a pink mask overlay on Grand Teton – Sunrise"></a>

*The overlay shows which tones in the clouds, snow and rock fall within the selected range.*

### Select and refine an object

In **Tools → Adjustments → Automatic selection**, drag a box around an object with a small margin of background. Inspect the overlay, then use the add or subtract brush to refine the edge. Applying the mask limits the adjustment to the selected area.

<a href="assets/readme-automatic-selection.jpg"><img src="assets/readme-automatic-selection.jpg" width="940" alt="A turquoise selection covers part of a foreground boulder in Zion – The Watchman"></a>

*The first pass picks up much of the sunlit face of the boulder. Its shaded side can be added with the brush.*

<details>
<summary><strong>Refine the saved mask</strong></summary>

Click the mask thumbnail in **Layers**, then use **Fit mask** to inspect its boundary. The brush and lasso can both add to or subtract from the saved coverage.

<a href="assets/readme-edit-mask.jpg"><img src="assets/readme-edit-mask.jpg" width="940" alt="The mask editor zoomed to the edge of the boulder with brush and lasso controls"></a>

</details>

### Retouch light and texture

Right-click the image with **Dodge/burn** selected to set the brush radius, stroke opacity and exposure in stops. Choose a tonal range, then paint to lighten or darken it. Hold Option while painting on Mac to reverse the stroke.

<a href="assets/readme-dodge-burn.jpg"><img src="assets/readme-dodge-burn.jpg" width="940" alt="Dodge and burn controls open over the snow and shaded rock of Grand Teton – Sunrise"></a>

*The brush settings open beside the point where you are working.*

In a raster project, **Frequency Separation** splits the visible image into independent tone and texture layers. Choose the blur radius in source pixels and inspect the same detail in the 1:1 sample. RGB retains colour detail in the high band. Luminance keeps the texture neutral.

<a href="assets/readme-frequencies.jpg"><img src="assets/readme-frequencies.jpg" width="940" alt="Frequency Separation open on a National Park Service photograph, with the tone and texture preview"></a>

*Compare tone and texture at the same sample point before creating the two bands.*

<details>
<summary><strong>After the split</strong></summary>

In the same project, switch among **Before**, **Low**, **High** and **Recomposed** to check what each band contains. **Retouch tone** and **Retouch texture** select the corresponding band for the next brush stroke.

<a href="assets/readme-frequency-bands.jpg"><img src="assets/readme-frequency-bands.jpg" width="940" alt="Grand Teton – Winter with the recomposed bands selected and the tone and texture retouch commands visible"></a>

</details>

## Tool gallery

Expand a section to see each tool in context. Click any screenshot to inspect the controls at full size.

<details>
<summary><strong>Browse, compare and export</strong></summary>

#### Photo grid

Search filenames or keywords, rate frames and collect photographs in albums. Smart albums update as frames match their filters. Virtual copies let you try another edit of the same original.

<a href="assets/readme-grid-panel.jpg"><img src="assets/readme-grid-panel.jpg" width="940" alt="Grid of the four national park sample photographs"></a>

#### Compare

Choose two frames and use the top toolbar to switch between side-by-side and wipe views. Link their navigation to examine the same region.

<a href="assets/readme-compare-panel.jpg"><img src="assets/readme-compare-panel.jpg" width="940" alt="Two national park photographs in Compare with the comparison toolbar visible"></a>

#### Information

Read dimensions and file format, then assign stars, colour labels or keywords.

<a href="assets/readme-information-panel.jpg"><img src="assets/readme-information-panel.jpg" width="940" alt="Information and rating controls for Grand Teton – Winter"></a>

#### History

Select a saved editing state or step back and forward through changes to the current photograph.

<a href="assets/readme-history-panel.jpg"><img src="assets/readme-history-panel.jpg" width="940" alt="Editing history for the boulder selection in Zion – The Watchman"></a>

#### Export

Choose JPEG, PNG or TIFF, a destination colour profile and the output dimensions. Compatible RAW files can also be exported as a DNG mosaic. Soft proofing sits above the histogram. Editable projects use the `.truerenderer` extension. The advanced project format can embed the source photographs.

<a href="assets/readme-export-panel.jpg"><img src="assets/readme-export-panel.jpg" width="940" alt="Export settings for Grand Teton – Winter with file format, output profile and dimensions"></a>

</details>

<details>
<summary><strong>Retouch, transform and draw selections</strong></summary>

<a href="assets/readme-retouch-overview.jpg"><img src="assets/readme-retouch-overview.jpg" width="940" alt="The Tools tab groups retouch brushes, selections, dodge and burn, and warp tools"></a>

#### Navigate

Inspect the frame or hold Space and drag to pan. The photo menu offers Fit and 1:1 views.

<a href="assets/readme-navigate-panel.jpg"><img src="assets/readme-navigate-panel.jpg" width="940" alt="Navigate in the Tools workspace on Avalanche Lake"></a>

#### Move

Set position, rotation and scale for the photo or selected layer. Drag a corner while holding Option or Alt to preserve proportions.

<a href="assets/readme-transform-panel.jpg"><img src="assets/readme-transform-panel.jpg" width="940" alt="Move in the Tools workspace on Avalanche Lake"></a>

#### Brush

Set the colour, radius, hardness, opacity and spacing, then paint on the selected destination.

<a href="assets/readme-brush-panel.jpg"><img src="assets/readme-brush-panel.jpg" width="940" alt="Brush in the Tools workspace on Avalanche Lake"></a>

#### Eraser

Brush over content to reveal transparency. A softer tip feathers the transition.

<a href="assets/readme-eraser-panel.jpg"><img src="assets/readme-eraser-panel.jpg" width="940" alt="Eraser in the Tools workspace on Avalanche Lake"></a>

#### Clone

Option-click or Alt-click a source point, then paint to copy its texture into the destination.

<a href="assets/readme-clone-panel.jpg"><img src="assets/readme-clone-panel.jpg" width="940" alt="Clone in the Tools workspace on Avalanche Lake"></a>

#### Heal

Sample a source point and brush over the repair. Colour adaptation controls how closely the sampled detail matches its surroundings.

<a href="assets/readme-heal-panel.jpg"><img src="assets/readme-heal-panel.jpg" width="940" alt="Heal in the Tools workspace on Avalanche Lake"></a>

#### Quick heal

Paint over a dust spot or blemish to sample nearby detail automatically.

<a href="assets/readme-quick-heal-panel.jpg"><img src="assets/readme-quick-heal-panel.jpg" width="940" alt="Quick heal in the Tools workspace on Avalanche Lake"></a>

#### Freehand selection

Trace an irregular outline. Set feathering and choose whether to replace, add, subtract or intersect.

<a href="assets/readme-freehand-panel.jpg"><img src="assets/readme-freehand-panel.jpg" width="940" alt="Freehand selection in the Tools workspace on Avalanche Lake"></a>

#### Polygonal selection

Click to place vertices and close the outline at the first point. Drag a vertex to refine it or click an edge to add another.

<a href="assets/readme-polygon-panel.jpg"><img src="assets/readme-polygon-panel.jpg" width="940" alt="Polygonal selection in the Tools workspace on Avalanche Lake"></a>

#### Rectangular selection

Drag between opposite corners. Combine the rectangle with an existing selection and feather the edge as needed.

<a href="assets/readme-rectangle-panel.jpg"><img src="assets/readme-rectangle-panel.jpg" width="940" alt="Rectangular selection in the Tools workspace on Avalanche Lake"></a>

#### Liquify

Drag the brush to reshape a contour. Paint a protection mask to hold the surrounding detail in place.

<a href="assets/readme-liquify.jpg"><img src="assets/readme-liquify.jpg" width="940" alt="Liquify brush and preview on a national park sample"></a>

#### Mesh Warp

Position the mesh over the photograph, then drag its nodes and curve handles to reshape it. Use the before/after loupe to inspect an edge at 100%.

<a href="assets/readme-warp-grid.jpg"><img src="assets/readme-warp-grid.jpg" width="940" alt="An editable warp mesh over a national park photograph"></a>

</details>

<details>
<summary><strong>Light and colour adjustments</strong></summary>

<a href="assets/readme-adjustments-overview.jpg"><img src="assets/readme-adjustments-overview.jpg" width="940" alt="Adjustment palette in Tools beside Grand Teton – Winter"></a>

#### Color editor

Sample a colour on the photograph and refine just that range. Basic, Advanced and Uniformity views help adjust hue, saturation and luminance, control the range and bring its colours closer together.

<a href="assets/readme-sample-editor-panel.jpg"><img src="assets/readme-sample-editor-panel.jpg" width="940" alt="Color editor controls on Grand Teton – Winter"></a>

#### Local light and color

Balance a region with exposure, RGB warmth, tint and saturation in one adjustment. Pair it with a mask to work on a foreground, background or other selected area.

<a href="assets/readme-light-panel.jpg"><img src="assets/readme-light-panel.jpg" width="940" alt="Local light and color controls on Grand Teton – Winter"></a>

#### RGB point curves

Shape contrast and colour with a composite RGB curve or separate red, green and blue curves. Add points and refine their input/output coordinates to control particular parts of the tonal range.

<a href="assets/readme-curves-panel.jpg"><img src="assets/readme-curves-panel.jpg" width="940" alt="RGB point curves controls on Grand Teton – Winter"></a>

#### Tonal levels

Set the input black point, white point and gamma, then refine the output range. Composite and individual channel controls let you balance the overall image or a specific channel.

<a href="assets/readme-levels-panel.jpg"><img src="assets/readme-levels-panel.jpg" width="940" alt="Tonal levels controls on Grand Teton – Winter"></a>

#### Mixer and monochrome

Choose one of eight colour families and adjust its hue, saturation and luminance. Use it to refine a palette or explore a monochrome treatment with the black-and-white option.

<a href="assets/readme-mixer-panel.jpg"><img src="assets/readme-mixer-panel.jpg" width="940" alt="Mixer and monochrome controls on Grand Teton – Winter"></a>

#### Channel mixer

Control how the red, green and blue inputs contribute to each output channel. Per-channel offsets add another way to adjust colour balance and create deliberate colour treatments.

<a href="assets/readme-channels-panel.jpg"><img src="assets/readme-channels-panel.jpg" width="940" alt="Channel mixer controls on Grand Teton – Winter"></a>

#### Four-wheel grading

Choose shadows, midtones, highlights or the global range, then set its hue, chroma and luminance. Tonal transitions control how the ranges meet for a more unified grade.

<a href="assets/readme-grading-panel.jpg"><img src="assets/readme-grading-panel.jpg" width="940" alt="Four-wheel grading controls on Grand Teton – Winter"></a>

#### Black and white mixer

Convert the image to monochrome, then balance the brightness of eight original colour families. These controls help separate subjects that have similar brightness but different colours.

<a href="assets/readme-black-white-panel.jpg"><img src="assets/readme-black-white-panel.jpg" width="940" alt="Black and white mixer controls on Grand Teton – Winter"></a>

#### Color filter

Choose a filter hue and increase density to introduce a warm, cool or creative tint. Luminance preservation lets you retain brightness while changing the colour treatment.

<a href="assets/readme-filter-panel.jpg"><img src="assets/readme-filter-panel.jpg" width="940" alt="Color filter controls on Grand Teton – Winter"></a>

#### Gradient map

Associate dark and bright tones with an editable palette. Add and edit colour stops, reverse the palette and use the amount control to blend the treatment into the photograph.

<a href="assets/readme-gradient-map-panel.jpg"><img src="assets/readme-gradient-map-panel.jpg" width="940" alt="Gradient map controls on Grand Teton – Winter"></a>

#### Selective color

Choose one of nine colour families and refine its cyan, magenta, yellow and black components. Relative and absolute modes provide different responses for subtle palette changes or stronger colour treatments.

<a href="assets/readme-selective-color-panel.jpg"><img src="assets/readme-selective-color-panel.jpg" width="940" alt="Selective color controls on Grand Teton – Winter"></a>

#### Colorize

Apply a common hue with separate chroma and brightness controls. Increase the amount to blend in the chosen colour and adjust the balance to suit the image.

<a href="assets/readme-colorize-panel.jpg"><img src="assets/readme-colorize-panel.jpg" width="940" alt="Colorize controls on Grand Teton – Winter"></a>

#### Tonal controls

Refine exposure, brightness, contrast, shadows, highlights, blacks and whites on a layer. Mask the layer to give one part of the image its own tonal balance.

<a href="assets/readme-tonal-panel.jpg"><img src="assets/readme-tonal-panel.jpg" width="940" alt="Tonal controls controls on Grand Teton – Winter"></a>

#### Exposure, offset and gamma

Adjust signal gain, offset and gamma in a dedicated layer tool. The controls provide a direct way to shape brightness and tonal response with the order exposure, offset, then gamma.

<a href="assets/readme-exposure-gamma-panel.jpg"><img src="assets/readme-exposure-gamma-panel.jpg" width="940" alt="Exposure, offset and gamma controls on Grand Teton – Winter"></a>

#### Luminance curve

Shape light and contrast with a point curve on luminance while preserving colour differences. Place points to target selected brightness ranges and refine their coordinates numerically.

<a href="assets/readme-luminance-curve-panel.jpg"><img src="assets/readme-luminance-curve-panel.jpg" width="940" alt="Luminance curve controls on Grand Teton – Winter"></a>

#### Parametric curves

Adjust four tonal zones and the three boundaries between them. Choose luminance or RGB to shape the response, then tune zone transitions for the contrast you want.

<a href="assets/readme-parametric-curve-panel.jpg"><img src="assets/readme-parametric-curve-panel.jpg" width="940" alt="Parametric curves controls on Grand Teton – Winter"></a>

</details>

<details>
<summary><strong>Layers and local masks</strong></summary>

Choose **New layer** to keep a correction separate, or select an existing destination. In **Layers**, adjust opacity, tonal fade and shadow or highlight blending. Click the mask thumbnail to edit where the layer acts.

<a href="assets/readme-layers-overview.jpg"><img src="assets/readme-layers-overview.jpg" width="940" alt="The Layers stack with an Automatic selection adjustment above Zion – The Watchman"></a>

#### Brush mask

Paint the region where the selected layer should act. Adjust radius and feathering, invert the mask when useful, and combine components with Add, Subtract or Intersect.

<a href="assets/readme-mask-brush.jpg"><img src="assets/readme-mask-brush.jpg" width="940" alt="Brush mask in the Layers workspace"></a>

#### Gradient mask

Drag on the photograph to set a gradual transition, then refine its angle, width and feathering. Use it to ease an adjustment across the frame, for example between sky and foreground.

<a href="assets/readme-mask-gradient.jpg"><img src="assets/readme-mask-gradient.jpg" width="940" alt="Gradient mask in the Layers workspace"></a>

#### Radial mask

Drag to position a soft elliptical region around the area you want to adjust. Refine the radius and feathering, or invert the mask to work on the surrounding area.

<a href="assets/readme-mask-radial.jpg"><img src="assets/readme-mask-radial.jpg" width="940" alt="Radial mask in the Layers workspace"></a>

#### Luminance mask

Choose the start and end of a brightness range and soften its boundaries with feathering. This lets an adjustment follow the image’s tones across the photograph.

<a href="assets/readme-mask-luminance.jpg"><img src="assets/readme-mask-luminance.jpg" width="940" alt="Luminance mask in the Layers workspace"></a>

#### Colour mask

Sample a colour on the photograph and control the hue, chroma and luminance widths of its range. Feather the transition and combine it with other mask components to refine the target area.

<a href="assets/readme-mask-color.jpg"><img src="assets/readme-mask-color.jpg" width="940" alt="Colour mask in the Layers workspace"></a>

</details>

## Workspace themes

**Menu → Appearance** offers six themes, four tab styles and colour or monochrome tool icons. The five alternatives below show Grand Teton – Sunrise. The cover uses the Standard theme.

<table>
<tr><td align="center"><a href="assets/readme-theme-black.jpg"><img src="assets/readme-theme-black.jpg" width="420" alt="Grand Teton – Sunrise in the Black theme"></a><br><strong>Black</strong></td><td align="center"><a href="assets/readme-theme-black-soft.jpg"><img src="assets/readme-theme-black-soft.jpg" width="420" alt="Grand Teton – Sunrise in the Soft black theme"></a><br><strong>Soft black</strong></td></tr>
<tr><td align="center"><a href="assets/readme-theme-neutral-gray.jpg"><img src="assets/readme-theme-neutral-gray.jpg" width="420" alt="Grand Teton – Sunrise in the Neutral gray theme"></a><br><strong>Neutral gray</strong></td><td align="center"><a href="assets/readme-theme-white-80.jpg"><img src="assets/readme-theme-white-80.jpg" width="420" alt="Grand Teton – Sunrise in the White 80% theme"></a><br><strong>White 80%</strong></td></tr>
<tr><td align="center" colspan="2"><a href="assets/readme-theme-white.jpg"><img src="assets/readme-theme-white.jpg" width="420" alt="Grand Teton – Sunrise in the White theme"></a><br><strong>White</strong></td></tr>
</table>

## Rights and credits

TrueRenderer is proprietary software, available with the owner's permission under its [license](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/LICENSE). See [third-party notices and photograph credits](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases/blob/1819af3e1da9c6f5615c5d4ba20effa26ae7532e/docs/NOTICE.md).

The four landscape samples are in the public domain. David Restivo photographed Grand Teton – Sunrise and Avalanche Lake for the National Park Service. Grand Teton – Winter and Zion – The Watchman are credited to the National Park Service.
