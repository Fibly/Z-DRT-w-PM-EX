# Z-DRT w/PM-EX

**Z-DRT w/PM-EX** (Z-DRT with PixelManager Extended) adds Zircron45's Z-DRT as an OCIO display view to an extended PixelManager configuration updated for current Blender. Release folders and archives use the file-safe name `Z-DRT-w-PM-EX`.

This fork starts from the official [PixelManager v.2.0-RC6 release](https://github.com/Joegenco/PixelManager/tree/v.2.0-RC6), commit `d3ca750dc964ec75e66d9b213b1a251e94f300b4`, rather than upstream `master`. Earlier development builds used the label "PixelManager-v.2.0-RC6 + Z-DRT"; that name is retired.

**Z-DRT's Blender compositor and original transform were created by [Zircron45](https://github.com/Zircron45). [Fibly](https://github.com/Fibly) converted that compositor into an OCIO transform and integrated it into this PixelManager fork.**

The project adds Z-DRT and other transforms absent from RC6, updates selected existing transforms, and ships separate legacy and modern OCIO editions.

**v1.0.0-beta is the first release.** It is a public beta: the Z-DRT view is far closer to Zircron45's compositor than earlier development builds, but it does not yet pass every acceptance check this project set for itself (see [Known limitations](#known-limitations-v100-beta)). Download it from [GitHub Releases](https://github.com/Fibly/Z-DRT-w-PM-EX/releases). The repository's runtime files still contain the RC6 baseline; the release archives contain the complete configs.

- [Editions and additions](#editions-and-additions)
- [Unclamped display](#unclamped-display)
- [Blender versions and the compositor clamp](#blender-versions-and-the-compositor-clamp)
- [Known limitations (v1.0.0-beta)](#known-limitations-v100-beta)
- [Creation process](#creation-process)
- [Development tools and commands](#development-tools-and-commands)
- [Credits and transform sources](#credits-and-transform-sources)
- [Software and reference resources](#software-and-reference-resources)

## Editions and additions

| Archive | Config | Intended hosts | Configuration |
|---|---|---|---|
| `Z-DRT-w-PM-EX-v1.0.0-beta-legacy.zip` | `config.ocio` (profile 2.0) | Applications using older OCIO 2.x libraries (OCIO 2.1 or newer), including Blender 4.2 to 5.0 | The extended transform collection expressed using compatible OCIO operators. |
| `Z-DRT-w-PM-EX-v1.0.0-beta-modern.zip` | `config.ocio` (profile 2.5) | Blender 5.1 and 5.2 and other hosts using OCIO 2.5 or newer | Native output transforms, display integration, and HDR-related metadata. |

Choose the edition that matches your application's OCIO version. Each archive contains one config named `config.ocio` so Blender can load it directly, along with every LUT folder it needs. Keep the folder together: the config finds its LUTs through relative paths. A host with an older OCIO library refuses the modern config with a version message; it does not crash. In this repository's build output, the modern config is named `config_v2.5.ocio`.

The additions and updates include:

- **Z-DRT**, converted from Zircron45's compositor into an OCIO display view on the sRGB display. It rebuilds the graph's clamped HueSat stage with exact OCIO operators and a 121³ saturation LUT, then forms the image with a 127³ LUT. It targets the sRGB display and its pure gamma-2.2 encoding; it is not an HDR or P3 Z-DRT reference.
- **Unclamped display**, with **Z-DRT Unclamped** and **Raw Unclamped** views for HDR and wide-gamut monitors (see below).
- **flim 1.2.0**, including **flim (nostalgia)** alongside the default and silver views.
- **Native ACES 2.0 output transforms** in the modern edition. The existing Resolve-baked **ACES 2** views remain distinct.
- Blender integration through matched color-space identifiers, encoding metadata, and modern display/view separation.
- Selected fixes to Khronos Neutral on sRGB and AgX Kraken view routing, plus corrected Sony s709 naming. These changes are applied individually to the RC6 base.

## Unclamped display

For strongly saturated, out-of-gamut colors, the Z-DRT graph produces negative channel values. The standard **sRGB → Z-DRT** view clamps the image to 0..1, as an SDR display requires. The **Unclamped** display preserves those values:

| Display → view | Output |
|---|---|
| **Unclamped → Z-DRT Unclamped** | The Z-DRT image without the final 0..1 clamp. Out-of-gamut values stay negative, using a sign-preserving 2.2 encoding. Clipped to 0..1, it is identical to the standard Z-DRT view. |
| **Unclamped → Raw Unclamped** | The data passed to the screen unchanged, with no transform or clamp. |

Both color spaces are flagged `hdr-video`, so Blender 5.2 and later draw them into a float buffer instead of clamping them. Negative values are visible only on an HDR or wide-gamut display with Windows HDR turned on. When Blender's Color Management panel reports **HDR display not supported**, the viewport is clamped to 0..1 regardless of the view. Saved files and the compositor are not affected by either display.

**Why the unclamped view needs its own transform.** An earlier testing build reused the standard Z-DRT transform for "Z-DRT Unclamped" and changed only the color-space flag. Its single LUT stored display values already clipped to 0..1 during fitting, so most negatives were gone before Blender received them. The flag cannot restore them.

The current construction keeps the graph's signed output inside its LUT and clamps only in the final operators. The unclamped view omits that clamp.

Measured on the development color sets, negative channels match the original graph's out-of-gamut values: 0.81% of channels in both, with a mean error of 0.4 code values on the affected pixels.

## Blender versions and the compositor clamp

Zircron45 built the Z-DRT graph in **Blender 5.1** because **Blender 5.2's compositor clamps values the graph relies on**, changing its output. The unclamped 5.1 compositor is the source of truth for the OCIO view.

- **Reference values:** all reference values used to build and check Z-DRT come from the official **Blender 5.1.2** build `ec6e62d40fa9`, with the compositor running on GPU at full precision. Blender 5.2 data was not used as reference truth.
- **Comparing against the original compositor:** open Zircron45's `.blend` in **Blender 5.1.x**. Under 5.2, differences can come from the compositor clamp rather than the OCIO view.
- **Using the Z-DRT view:** as an OCIO transform, the view is unaffected by the compositor clamp. It renders the unclamped 5.1 result in any host that loads the config.

| Blender | Status for Z-DRT |
|---|---|
| 5.1.0, 5.1.2 | Unclamped compositor; 5.1.2 is the pinned reference. The view draws and passes its checks. |
| 5.2.3 LTS | Usable. The previous PixelManager-based Z-DRT build drew and passed the native GPU checks here; v1.0.0-beta's GPU checks were run on 5.1.2. |
| 5.2.0 beta `30341a1f775f` | **Avoid.** It crashes inside OpenColorIO when drawing Z-DRT; 5.2.3 does not. |

On development test colours, the 5.1.2 and 5.2.3 compositors differed by at most 0.004 ten-bit code values, so those inputs did not trigger the clamp. References remain pinned to 5.1.2 so other inputs cannot introduce the clamp into the reference data.

## Known limitations (v1.0.0-beta)

The Z-DRT view was checked against Blender 5.1.2's compositor on 24 development color sets (about 5 million colors), with frozen acceptance gates set before the work began. It passes black, gray, both-edition agreement, other-view preservation, and the per-set mean and p99 limits. It is more accurate than the previous single-LUT build on almost every set. Four gates are still missed, each by a small margin:

| Check | Result | Limit |
|---|---|---|
| Rows more than 10 code values worse than the previous build | About 10 bright, saturated colors (worst 12.6) in two of 24 sets | Effectively none |
| Hue-wrap seam probe | 0.23 code values; the wrap itself is continuous (0.0 between faces) | 0.1 |
| GPU versus CPU, worst pixel | 2.4 (compositor) and 2.7 (OCIO shader) code values, on a few strongly out-of-gamut colors with a near-zero channel | 1.0 |
| OCIO 2.1 and 2.2 versus 2.5 | Up to 0.11 code values; OCIO 2.3 to 2.6 match exactly | 0.01 |

These differences are small but measurable; report anything visible. A future release aims to remove them.

## Creation process

Z-DRT's appearance comes from Zircron45's Blender compositor. The conversion samples that existing color function and approximates it with an OCIO transform; it does not claim authorship of the original look.

1. **Pin the inputs.** Start from PixelManager's RC6 tag, Zircron45's source `.blend`, the exact OCIO configuration expected by that graph, the flim 1.2.0 assets, and Blender's bundled color-management data. Record the source hashes, Blender build, OCIO version, and parameters used for a build.
2. **Inspect the compositor.** Follow the active output path and check the working space and view settings. The bake requires a per-pixel color function: blur, glare, and other operations that depend on neighboring pixels cannot be represented by a single RGB LUT. Unexpected exposure, gamma, looks, curves, missing color spaces, and unsupported active spatial nodes are rejected.
3. **Evaluate the original graph.** Feed known float RGB values through Blender's compositor and record float EXR results. The development workflow uses full-precision evaluation, identity calibration, and checks for non-finite values. Reference evaluation and the final OCIO processor are separate paths.
4. **Find the graph's structure.** The output depends on the input only through the graph's clamped HueSat stage. That clamp creates a sharp crease. A single 3D LUT indexed on the input interpolates across the crease, causing large errors near saturated and out-of-gamut colors.
5. **Rebuild the clamp exactly.** Compute the HueSat stage with OCIO operators: a matrix, RGB-to-HSV, a 121³ saturation-only LUT, HSV-to-RGB, and an exact Range clamp. The LUT rescales saturation using values sampled from the graph, not fitted. Its hue and value outputs pass through as exact half-float values. Its axes are shaped to keep near-black noise and the extended-HSV corner resolvable.
6. **Form the image with a second LUT.** Use a 127³ LUT, indexed on HSV of the graph's own Log5 stage, to map the clamped HueSat result to the display. Clamped channels lie exactly on a lattice face, and hue sectors lie on lattice nodes. The LUT stores the graph's signed display-linear output in a moncurve encoding. Keep the final clamp as a separate operator so the Unclamped view can omit it.
7. **Fit the second LUT.** Refine the sampled values with regularized least squares under tetrahedral interpolation. Use Blender 5.1.2 training colors, never the evaluation sets. Reweighting protects colors that would otherwise get worse than the previous build or the sampled values. Pin black, and tie the hue-wrap faces and the neutral axis. This is numerical fitting, not neural-network training.
8. **Build and validate the configs.** Use OCIO itself to serialize the same Z-DRT and Unclamped definitions into the legacy and modern configs. Score the packaged result against the compositor with real OCIO processors on 24 development color sets. Check it on Blender 5.1.2's GPU through both the compositor and the OCIO shader, with half-float LUT textures. Check loading under OCIO 2.1 to 2.6 according to each edition's supported versions, and compare other views with the base package.
9. **Assemble the release.** Archive each edition with all of its assets. Record source and output hashes, LUT settings, and node provenance in `Z-DRT.manifest.json`.

The two `.cube` files require their matching OCIO operators and color-space definitions. Loading either file as an ordinary scene-linear cube gives a meaningless result. A finite LUT is an approximation, and a lower average error alone does not show that rare artifacts are acceptable.
Development and review of the conversion tooling have used AI assistance. The bake itself runs locally through Blender, OpenColorIO, and numerical fitting, without calling a generative AI service. This tooling assistance is separate from Zircron45's compositor authorship and Fibly's conversion work.

## Development tools and commands

These tools currently exist in the development workspace. They and Zircron45's source `.blend` have **not yet been uploaded to this repository**, so the present checkout is not a complete rebuild environment.

| Tool | Role |
|---|---|
| `tools/pixelmanager_build.py` | Build the RC6-based legacy config and generate the modern config. |
| `tools/zdrt_blender_worker.py` | Inspect and evaluate the original Blender compositor. |
| `tools/zdrt_lattice.py` | Sampling coordinates, tetrahedral interpolation, constraints, and numerical fitting. |
| `tools/zdrt_pipeline.py` | Bake, install, and validate the earlier single-LUT Z-DRT package. |
| `tools/zdrt_graph_model.py` | NumPy model of the compositor graph, used for node targets and diagnostics. |
| `tools/zdrt_xprefix.py` | The v1.0 construction: LUT nodes, fitting, screening, staging and scoring of the two-LUT Z-DRT and its Unclamped view. |
| `tools/zdrt_release_qualify.py` | OCIO 2.1 to 2.6 compatibility, other-view preservation and native GPU checks of a staged package. |
| `tools/zdrt_build_release.py` | Assemble the legacy and modern release archives with SHA-256 sums, then verify the extracted archives under OCIO 2.1 to 2.6. |
| `tools/pixelmanager_verify.py` | Compare actual display/view outputs between configs. |
| `tools/zdrt_ocio_compat.py` | Check config loading, processors, and GPU shader generation across OCIO versions. |

The command outline below uses the development tools. Set `$BlenderPython` to the matching Blender build's bundled Python with NumPy, PyOpenColorIO, and OpenImageIO, and `$BlenderExe` to that build's Blender executable. Set the input paths to the pinned RC6 archive, extracted flim assets, Blender config, source `.blend`, and the unchanged reference OCIO config used by the graph. Use a **new** `$PackageDir` and `$WorkDir`. The package step requires a complete config and assets without an existing Z-DRT view.

```powershell
& $BlenderPython -I tools/pixelmanager_build.py legacy `
  --rc6-zip $RC6Archive --flim $FlimAssets `
  --blender-config $BlenderConfig --out $PackageDir

& $BlenderPython -I tools/zdrt_xprefix.py nodes --work $WorkDir `
  --na 121 --a-sbreak 1.9 --a-tau 0 --g0 0.015625 --b-log-min -12 --vb-max 16

& $BlenderPython -I tools/zdrt_xprefix.py fit   --work $WorkDir
& $BlenderPython -I tools/zdrt_xprefix.py stage --work $WorkDir --unclamped
& $BlenderPython -I tools/zdrt_xprefix.py score --work $WorkDir

py -3.10 tools/zdrt_build_release.py build  --stage <staged package> --version v1.0.0-beta
py -3.10 tools/zdrt_build_release.py verify --stage <staged package> --version v1.0.0-beta
```

The bake is a substantial numerical job. These commands describe the current development workflow; this README update does not represent a new bake, a finalized release, or acceptance of experimental candidates. Final release records will identify the exact source and parameter set used.

## Credits and transform sources

The acknowledgements below cover the named creators and sources identified in the RC6 config, its source list, and this conversion's inputs. Project links identify provenance; they do not imply that the latest version from each project has been included.

| Component | Credit and resources |
|---|---|
| **Original Z-DRT** | **[Zircron45](https://github.com/Zircron45)** — Blender compositor, original transform, and appearance. |
| **OCIO conversion and this fork** | **[Fibly](https://github.com/Fibly)** — conversion of Zircron45's compositor, PixelManager integration, and release editions. |
| PixelManager RC6 | **Genco Uney / [Joegenco](https://github.com/Joegenco)**, with contributions credited to **Nihal Rahman**. [RC6 source](https://github.com/Joegenco/PixelManager/tree/v.2.0-RC6) and [config credits](https://github.com/Joegenco/PixelManager/blob/v.2.0-RC6/config.ocio). |
| Filmic, original AgX / Kraken, AgX-Resolve, and SB2383 work | **Troy James Sobotka**. [Filmic](https://github.com/sobotka/filmic-blender), [AgX](https://github.com/sobotka/AgX), [AgX-Resolve](https://github.com/sobotka/AgX-Resolve), and [SB2383 configuration generation](https://github.com/sobotka/SB2383-Configuration-Generation). |
| Blender/Eary AgX variant | **Eary Chow**, **Mark Faderbauer**, and **Sakari Kapanen**, as credited by the inherited config. [EaryChow/AgX](https://github.com/EaryChow/AgX). |
| flim / grace | **Hadi Farid (Bean)**. [flim source](https://github.com/bean-mhm/flim) and [releases](https://github.com/bean-mhm/flim/releases). The conversion uses the 1.2.0 assets. |
| OpenDRT and JzDT | **Jed Smith / Jedy Pod**. [open-display-transform](https://github.com/jedypod/open-display-transform). |
| JP-2499DRT | **Juan Pablo Zambrano**. [DCTL sources](https://github.com/JuanPabloZambrano/DCTL). The inherited version comes from RC6. |
| TCAMv2 and TCAMv3 | **FilmLight**. [Truelight Colour Spaces resources](https://www.filmlight.ltd.uk/support/customer-login/colourspaces/colourspaces.php). |
| Khronos PBR Neutral | **Khronos Group and contributors**. [ToneMapping sources](https://github.com/KhronosGroup/ToneMapping). |
| ACES and OCIO ACES configs | **Academy of Motion Picture Arts and Sciences**, **Academy Software Foundation**, and their contributors. [ACES core](https://github.com/ampas/aces-core) and [OpenColorIO-Config-ACES](https://github.com/AcademySoftwareFoundation/OpenColorIO-Config-ACES). The RC6 header identifies [config release v2.0.0](https://github.com/AcademySoftwareFoundation/OpenColorIO-Config-ACES/releases/tag/v2.0.0) for ACES 1.3. |
| ARRI image-formation LUTs | **ARRI**. [LUT generator](https://www.arri.com/en/software/postproduction-software/legacy/lut-generator). |
| Blackmagic Gen 5 Film to Extended Video and Resolve-baked ACES 2 | **Blackmagic Design**. [Camera resources](https://www.blackmagicdesign.com/support/family/professional-cameras) and [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve). RC6's header records its ACES 2 LUTs as generated through Resolve 20.1; native ACES 2.0 is a separate modern-edition path. |
| Canon Cinema Gamut / Canon Log 3 LUTs | **Canon**. The inherited assets identify Canon LUT version 2.0, dated 2019-10-24. [Canon Log technical reference](https://www.usa.canon.com/content/dam/canon-assets/white-papers/pro/white-paper-canon-log-gamma-curves.pdf) and [current Canon LUT resources](https://color.ssw.imaging-saas.canon/color/en/pc/log/). |
| RED IPP2 image formation | **RED Digital Cinema**. [IPP2 output presets](https://www.reddigitalcinema.com/download/ipp2-output-presets). |
| Sony s709 / sP3 monitor-look LUTs | **Sony**. [s709 Monitor Look resources](https://pro.sony/en_ME/product-resources/knowledge-panel/s709-monitor-look-white-paper). |
| Unreal Engine viewport approximation | **mlleemiles**. [UE5 ACES DCTL](https://github.com/mlleemiles/UE5_ACES_DCTL). |

The inherited Filmic acknowledgements also name **Guillermo, Claudio Rocha, Bassam Kurdali, Eugenio Pignataro, Henri Hebeisen, Jason Clarke, Haarm-Peter Duiker, Thomas Mansencal, and Timothy Lottes** for feedback and contributions. These credits are preserved here without carrying over the upstream README's installation instructions or compatibility claims.

Upstream code, LUTs, and other assets retain their respective copyright and license terms. The final archives will need their applicable notices alongside these credits; this README does not assign a new license to third-party work.

## Software and reference resources

- **Blender Foundation and Blender contributors:** compositor evaluation, Python/GPU APIs, and bundled color-management data. [Blender](https://www.blender.org/), [color-management manual](https://docs.blender.org/manual/en/latest/render/color_management.html), and [Python API](https://docs.blender.org/api/current/).
- **OpenColorIO and its contributors / Academy Software Foundation:** OCIO operators, config processing, and GPU shader generation. [Project](https://opencolorio.org/) and [OCIO 2.0 transform API](https://opencolorio.readthedocs.io/en/v2.0.0/api/transforms.html).
- **NumPy contributors:** array processing and numerical fitting. [NumPy](https://numpy.org/).
- **OpenImageIO contributors / Academy Software Foundation:** float image input/output and reference EXR handling. [OpenImageIO](https://github.com/AcademySoftwareFoundation/OpenImageIO).
- **Python Software Foundation and Python contributors:** development scripting. [Python](https://www.python.org/).
- **OpenEXR sample-image authors and Academy Software Foundation:** external validation material, with the dataset's own per-image credits and notices. [Pinned openexr-images source](https://github.com/AcademySoftwareFoundation/openexr-images/tree/e38ffb0790f62f05a6f083a6fa4cac150b3b7452). Development records identify `Chromaticities/Rec709.exr`, `ScanLines/Carrots.exr`, and `TestImages/WideColorGamut.exr`; their interpreted color spaces are recorded with the validation data.
- **Attribution reference:** [PixelManager RC6's original source list](https://github.com/Joegenco/PixelManager/blob/v.2.0-RC6/README.md). This is a provenance reference, not installation guidance for this fork.
