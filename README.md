# Z-DRT w/PM-EX

Use [Zircron45’s Z-DRT](https://github.com/Zircron45) as a display view in applications that support custom OpenColorIO configs. [Fibly](https://github.com/Fibly) converted the original compositor to OCIO and integrated it into PixelManager Extended.

**[Open the interactive viewer](https://fibly.github.io/Z-DRT-w-PM-EX/)** · [Download RC1](#download-rc1) · [Static gallery](#compare-all-35-views) · [Setup](#setup) · [Reference accuracy](#reference-accuracy)

| AgX | Z-DRT |
|:---:|:---:|
| [![AgX](docs/gallery/02.webp)](docs/gallery/02.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

[Download the scene-linear EXR](images/scene-linear.exr) · [Standard](docs/gallery/01.webp) · [AgX](docs/gallery/02.webp) · [ACES 2.0](docs/gallery/24.webp) · [Z-DRT](docs/gallery/14.webp)

## Download RC1

**v1.1.0-RC1** uses Zircron45’s revised saturation setup. Choose the ZIP by the OpenColorIO version your application uses. Both editions include the same Z-DRT views.

| Host OCIO version | Download | Config profile |
|---|---|---|
| 2.5 or newer | [Modern ZIP](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/download/v1.1.0-RC1/Z-DRT-w-PM-EX-v1.1.0-RC1-modern.zip) | 2.5 |
| 2.1 through 2.4 | [Legacy ZIP](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/download/v1.1.0-RC1/Z-DRT-w-PM-EX-v1.1.0-RC1-legacy.zip) | 2.0 |

[Release notes](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/tag/v1.1.0-RC1) · [SHA-256 checksums](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/download/v1.1.0-RC1/SHA256SUMS.txt) · [Previous beta](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/tag/v1.0.0-beta)

Use one of the two ZIPs above. GitHub’s automatic source archives contain the PixelManager baseline and omit the complete Z-DRT setup.

## Compare all 35 views

**[Compare any two views in your browser](https://fibly.github.io/Z-DRT-w-PM-EX/)**. Pick a view for each side, then choose a test region for a closer look. Use **Split view** to drag a divider across the same pixels.

The gallery below keeps Z-DRT on the right. Open a group to see more comparisons or select an image for full resolution. For offline use, open `docs/index.html` with the `gallery` folder beside it.

| Standard | Z-DRT |
|:---:|:---:|
| [![Standard](docs/gallery/01.webp)](docs/gallery/01.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| AgX | Z-DRT |
|:---:|:---:|
| [![AgX](docs/gallery/02.webp)](docs/gallery/02.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| ACES 2.0 | Z-DRT |
|:---:|:---:|
| [![ACES 2.0](docs/gallery/24.webp)](docs/gallery/24.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

<details>
<summary>AgX variants</summary>

| AgX Kraken | Z-DRT |
|:---:|:---:|
| [![AgX Kraken](docs/gallery/03.webp)](docs/gallery/03.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| AgX Kraken 800T | Z-DRT |
|:---:|:---:|
| [![AgX Kraken 800T](docs/gallery/04.webp)](docs/gallery/04.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| AgX-Resolve Default | Z-DRT |
|:---:|:---:|
| [![AgX-Resolve Default](docs/gallery/05.webp)](docs/gallery/05.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| AgX-Resolve Bombastic | Z-DRT |
|:---:|:---:|
| [![AgX-Resolve Bombastic](docs/gallery/06.webp)](docs/gallery/06.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| AgX NR2383 | Z-DRT |
|:---:|:---:|
| [![AgX NR2383](docs/gallery/07.webp)](docs/gallery/07.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| AgX SB2383 | Z-DRT |
|:---:|:---:|
| [![AgX SB2383](docs/gallery/08.webp)](docs/gallery/08.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

<details>
<summary>flim, JP2499DRT and Filmic</summary>

| flim (default) | Z-DRT |
|:---:|:---:|
| [![flim (default)](docs/gallery/09.webp)](docs/gallery/09.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| flim (silver) | Z-DRT |
|:---:|:---:|
| [![flim (silver)](docs/gallery/10.webp)](docs/gallery/10.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| flim (nostalgia) | Z-DRT |
|:---:|:---:|
| [![flim (nostalgia)](docs/gallery/11.webp)](docs/gallery/11.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| JP2499DRT | Z-DRT |
|:---:|:---:|
| [![JP2499DRT](docs/gallery/12.webp)](docs/gallery/12.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| Filmic | Z-DRT |
|:---:|:---:|
| [![Filmic](docs/gallery/13.webp)](docs/gallery/13.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

<details>
<summary>TCAM, OpenDRT and JzDT</summary>

| TCAMv2 | Z-DRT |
|:---:|:---:|
| [![TCAMv2](docs/gallery/15.webp)](docs/gallery/15.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| TCAMv3 | Z-DRT |
|:---:|:---:|
| [![TCAMv3](docs/gallery/16.webp)](docs/gallery/16.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| OpenDRT Default | Z-DRT |
|:---:|:---:|
| [![OpenDRT Default](docs/gallery/17.webp)](docs/gallery/17.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| OpenDRT Colorful | Z-DRT |
|:---:|:---:|
| [![OpenDRT Colorful](docs/gallery/18.webp)](docs/gallery/18.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| OpenDRT Umbra | Z-DRT |
|:---:|:---:|
| [![OpenDRT Umbra](docs/gallery/19.webp)](docs/gallery/19.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| JzDT | Z-DRT |
|:---:|:---:|
| [![JzDT](docs/gallery/20.webp)](docs/gallery/20.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

<details>
<summary>ACES, ACES GamutComp and Resolve-baked ACES 2</summary>

| ACES | Z-DRT |
|:---:|:---:|
| [![ACES](docs/gallery/21.webp)](docs/gallery/21.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| ACES GamutComp | Z-DRT |
|:---:|:---:|
| [![ACES GamutComp](docs/gallery/22.webp)](docs/gallery/22.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| ACES 2 | Z-DRT |
|:---:|:---:|
| [![ACES 2](docs/gallery/23.webp)](docs/gallery/23.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

<details>
<summary>UnrealEngine and Khronos Neutral</summary>

| UnrealEngine | Z-DRT |
|:---:|:---:|
| [![UnrealEngine](docs/gallery/25.webp)](docs/gallery/25.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| Khronos Neutral | Z-DRT |
|:---:|:---:|
| [![Khronos Neutral](docs/gallery/26.webp)](docs/gallery/26.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

<details>
<summary>ARRI, RED, Sony, Blackmagic and Canon</summary>

| ARRI K1S1 | Z-DRT |
|:---:|:---:|
| [![ARRI K1S1](docs/gallery/27.webp)](docs/gallery/27.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| ARRI ALF2 | Z-DRT |
|:---:|:---:|
| [![ARRI ALF2](docs/gallery/28.webp)](docs/gallery/28.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| ARRI Reveal | Z-DRT |
|:---:|:---:|
| [![ARRI Reveal](docs/gallery/29.webp)](docs/gallery/29.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| RED IPP2 | Z-DRT |
|:---:|:---:|
| [![RED IPP2](docs/gallery/30.webp)](docs/gallery/30.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| Sony s709 | Z-DRT |
|:---:|:---:|
| [![Sony s709](docs/gallery/31.webp)](docs/gallery/31.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| Blackmagic Extended Video | Z-DRT |
|:---:|:---:|
| [![Blackmagic Extended Video](docs/gallery/32.webp)](docs/gallery/32.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| Canon 201911 | Z-DRT |
|:---:|:---:|
| [![Canon 201911](docs/gallery/33.webp)](docs/gallery/33.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

<details>
<summary>Utility views · False Color and None</summary>

| False Color | Z-DRT |
|:---:|:---:|
| [![False Color](docs/gallery/34.webp)](docs/gallery/34.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

| None | Z-DRT |
|:---:|:---:|
| [![None](docs/gallery/35.webp)](docs/gallery/35.webp) | [![Z-DRT](docs/gallery/14.webp)](docs/gallery/14.webp) |

</details>

### Reading the chart

Each view uses the same 1920 × 1360 test image. To try it in your application, open the [32-bit float EXR](images/scene-linear.exr) as **Linear Rec.709**, choose **sRGB**, and start at **0 EV** with no extra look. Keep negative values intact. The labels are added only to the previews.

| Test | What to look for |
|---|---|
| Twelve glossy spheres | The second row has four times the scene light. Compare the hue around the white reflections and watch for abrupt edges or a change of color as the surface brightens. |
| Rec.709 and Rec.2020 | Follow one hue upward from −6 to +8 EV. Look for sudden color changes, flat patches or hard boundaries. The wider primaries in the lower panel stress out-of-gamut handling. |
| Saturation | Each column fades from a pure Rec.2020 hue to the same neutral. Check whether a tint persists or the transition breaks into bands. |
| Gray steps and ramp | Count the steps you can distinguish near black and white. Look for tints or stripes in the smooth ramp. The 0 EV patch is 18% gray. |

### Where does an exposure change disappear?

Pink marks samples that produce **the same 8-bit RGB triplet after a +⅛ EV increase**. Standard loses separation across broad highlight regions. The smaller marks near black show where the two exposures round to the same output. Clipping, tone compression and 8-bit rounding can all cause matches.

![Four Rec.2020 sweeps beside maps of unchanged RGB values, with broad highlight plateaus in Standard and scattered shadow matches in the other views](images/detail.webp)

The percentages cover 226,632 samples per view, taken from every other column of the Rec.2020 sweep. They describe this exposure test only. Use the EXR to check suspected banding at higher precision.

[Compare all 35 hue sweeps](images/all-sweeps.webp) · [Read the gamut chart](#gamut-and-highlight-detail)

### Gamut and highlight detail

Each column runs through the full hue circle from left to right. Brightness rises from −6 EV at the bottom to +8 EV at the top. At 0 EV the largest RGB channel is 0.18. The right column uses the same RGB values interpreted as Linear Rec.2020 and converted to Linear Rec.709 before the view.

Watch the yellow and cyan bands above +4 EV. Standard reaches flat patches of color. AgX and Z-DRT move toward white at different rates. Compare the two columns to see how each view handles the more saturated Rec.2020 inputs.

![Four sRGB views across 14 stops, with Rec.709 on the left and Rec.2020 on the right](images/spectrum.png)

<details>
<summary>Why the two columns differ</summary>

![CIE 1931 xy diagram showing the nested Rec.709, Display P3 and Rec.2020 triangles and shared D65 white point](images/gamuts.png)

The corners of each triangle mark the red, green and blue primaries. A pure green RGB triplet lands at a different point in each space. Converting a Rec.2020 green to Linear Rec.709 can produce negative red and blue channels. This makes the right column a useful stress test for the view.

These are SDR previews. They show how colors map into sRGB. They cannot reproduce the full Rec.2020 gamut, HDR brightness or negative output values.

</details>

**Test image and processing** · The scene uses twelve synthetic glossy spheres, evenly spaced RGB hues, and neutral patches. The spheres and saturation patches start in Linear Rec.2020. OpenColorIO converts them to Linear Rec.709 before storing the EXR, so some channels are negative. The gallery uses the RC1 Modern config with OpenColorIO 2.6. Each view is clipped to 0–1 for preview, rounded to 8 bits per channel and saved as lossless WebP.

## Setup

1. Extract the ZIP into its own folder. Keep `config.ocio` and the LUT folders together.
2. Choose that file in your application’s OCIO settings. If the application reads the `OCIO` environment variable, set it to the full config path before launch.
3. Check the input color space for each source. For a scene-linear Rec.709 EXR, select **Linear Rec.709**.
4. Set the display to **sRGB** and the view to **Z-DRT**. Bypass any existing Z-DRT compositor group or output transform that would apply the look twice.

<details>
<summary>Blender setup and Windows launch example</summary>

Use **Modern** for Blender 5.1, 5.2 and 5.3, or **Legacy** for 4.2 through 5.0. Open **Render Properties → Color Management** and select **sRGB** under **Display Device** and **Z-DRT** under **View Transform**.

Adjust both paths to match your installation. This example uses Blender 5.1 and the Modern ZIP.

```powershell
$env:OCIO = 'C:\Color\Z-DRT-w-PM-EX-v1.1.0-RC1-modern\config.ocio'
& 'C:\Program Files\Blender Foundation\Blender 5.1\blender.exe'
```

Launch Blender normally from outside that PowerShell window to return to your usual config. Other hosts can load the same file through their OCIO preferences.

</details>

**If Z-DRT is missing**, check the config path, close Blender and relaunch it with the environment variable set. If the host rejects profile 2.5, use Legacy. A missing LUT error usually means part of the extracted folder was moved.

**Reopening an older project?** RC1 replaces the existing Z-DRT views. Saturated highlights can change. Keep your previous config folder intact and switch back to it to reproduce older renders.

## Displays and views

In addition to sRGB, Modern includes **Display P3** (29 views), **Rec.1886** (28), **AdobeRGB** (27), **Rec.2020** (25), **Rec.2100PQ(1000)** (18), **Log** (11), **Camera Log** (20) and **Unclamped** (2). View availability varies by display.

| Display → View | What it does |
|---|---|
| **sRGB → Z-DRT** | Standard SDR output with pure gamma 2.2. Use this for most work. |
| **Unclamped → Z-DRT Unclamped** | Preserves negative and above-white values through the final display encoding. Clamping the result to 0–1 gives the standard view. |
| **Unclamped → Raw Unclamped** | Passes values through unchanged for inspection. |

The monitor and display path can still clip the viewport. Check the values in a float image before judging the unclamped output.

## Reference accuracy

We compared the sRGB view with `ZDRT PURE_NEWfixingsatclip1.blend` running in Blender 5.1.2 at full GPU precision. Across **8,121,051 finite pixels in four EXRs**, 97.42% matched all three RGB channels exactly after rounding to 8-bit. Only 179 pixels differed by more than one 8-bit step in any channel.

The table uses the largest absolute RGB channel difference per color on a 10-bit scale, before rounding. Lower is closer.

| Test | Mean | 99th percentile | Worst |
|---|---:|---:|---:|
| Four EXRs | 0.077 | 0.489 | 23.76 |
| 500,000 fresh nonnegative RGB colors | 0.082 | 0.420 | 3.49 |
| 500,000 fresh colors allowing negative RGB | 0.192 | 0.859 | 366.83 |

**Check shots with strongly negative scene-linear channels.** In the last test, 242 colors differed by more than 50 steps. If you see an issue, [report it](https://github.com/Fibly/Z-DRT-w-PM-EX/issues) with the application version, edition, display, view and a small scene-linear RGB or EXR sample.

<details>
<summary>Conversion and verification details</summary>

The revised graph bypasses the earlier saturation stage. RC1 samples signed values before a later clamp so interpolation can follow a channel as it crosses zero. OCIO applies that clamp between two 127³ LUTs. The first was fitted with 14.3 million additional Blender samples. The second finishes the display transform. Both LUTs depend on the surrounding OCIO operations. Load the complete config to reproduce the result.

- **Reference** — Blender 5.1.2 build `ec6e62d40fa9`, GPU compositor at full precision. Use this build for comparisons because compositor clamping can vary across versions.
- **Edition agreement** — Modern and Legacy matched bit-for-bit on 4,976,585 development colors for both Z-DRT views. Only those two views changed from the beta across 190 Legacy and 195 Modern display/view pairs.
- **Runtime checks** — Both editions passed the compositor and shader checks in Blender 5.1.2 on an RTX 3090. Modern also passed in Blender 5.2.3, 5.3.0, and 5.3.1. The older Blender 5.2.0 beta build `30341a1f775f` had a known drawing crash. Use 5.2.3 for the 5.2 series.
- **Compatibility** — Legacy uses OCIO profile 2.0 and loaded in OCIO 2.1 through 2.6. Modern uses profile 2.5 and loaded in 2.5 and 2.6. Older libraries rejected Modern as expected.
- **Provenance** — Each archive includes `Z-DRT.manifest.json` with source and LUT hashes, build settings and the Blender version. The original Blender file and development tools are kept separately. [Earlier build notes](https://github.com/Fibly/Z-DRT-w-PM-EX/blob/ed4fcac6f32e00f1bdcb3a880e9f9112ca235fae/README.md#development-tools-and-commands) describe the beta workflow.

Development and review of the conversion tools used AI assistance. Blender, OpenColorIO and numerical fitting run locally to produce the LUTs.

</details>

## What else is included?

This fork starts from [PixelManager v.2.0-RC6](https://github.com/Joegenco/PixelManager/tree/d3ca750dc964ec75e66d9b213b1a251e94f300b4). It includes flim 1.2.0 with **flim (nostalgia)**, updated Blender color-space metadata, Sony s709 naming and fixes for Khronos Neutral and AgX Kraken. Modern also adds native **ACES 2.0** alongside the existing Resolve-baked **ACES 2** view.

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

Upstream code, LUTs, and other assets retain their respective copyright and license terms. Keep the applicable notices with any assets you redistribute.

## Software and reference resources

- **Blender Foundation and Blender contributors:** compositor evaluation, Python/GPU APIs, and bundled color-management data. [Blender](https://www.blender.org/), [color-management manual](https://docs.blender.org/manual/en/latest/render/color_management.html), and [Python API](https://docs.blender.org/api/current/).
- **OpenColorIO and its contributors / Academy Software Foundation:** OCIO operators, config processing, and GPU shader generation. [Project](https://opencolorio.org/) and [OCIO 2.0 transform API](https://opencolorio.readthedocs.io/en/v2.0.0/api/transforms.html).
- **NumPy contributors:** array processing and numerical fitting. [NumPy](https://numpy.org/).
- **OpenImageIO contributors / Academy Software Foundation:** float image input/output and reference EXR handling. [OpenImageIO](https://github.com/AcademySoftwareFoundation/OpenImageIO).
- **Python Software Foundation and Python contributors:** development scripting. [Python](https://www.python.org/).
- **OpenEXR sample-image authors and Academy Software Foundation:** external validation material, with the dataset's own per-image credits and notices. [Pinned openexr-images source](https://github.com/AcademySoftwareFoundation/openexr-images/tree/e38ffb0790f62f05a6f083a6fa4cac150b3b7452). Development records identify `Chromaticities/Rec709.exr`, `ScanLines/Carrots.exr`, and `TestImages/WideColorGamut.exr`; their interpreted color spaces are recorded with the validation data.
- **Attribution reference:** [PixelManager RC6's original source list](https://github.com/Joegenco/PixelManager/blob/v.2.0-RC6/README.md). This is a provenance reference, not installation guidance for this fork.
