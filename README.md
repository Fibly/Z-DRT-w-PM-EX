# Z-DRT w/PM-EX

Use [Zircron45’s](https://github.com/Zircron45) Z-DRT compositor look as a view in Blender or another OpenColorIO application. [Fibly](https://github.com/Fibly) converted the look to OCIO and integrated it into PixelManager Extended.

## Download v1.1.0-RC1

**Release candidate 1** uses Zircron45’s revised saturation setup. Both editions give the same Z-DRT image. Choose by application version.

| Blender | Other hosts | Download |
|---|---|---|
| 5.1, 5.2, or 5.3 | OCIO 2.5 or newer | [Modern ZIP](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/download/v1.1.0-RC1/Z-DRT-w-PM-EX-v1.1.0-RC1-modern.zip) |
| 4.2 through 5.0 | OCIO 2.1 through 2.4 | [Legacy ZIP](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/download/v1.1.0-RC1/Z-DRT-w-PM-EX-v1.1.0-RC1-legacy.zip) |

[Release notes](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/tag/v1.1.0-RC1) · [SHA-256 checksums](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/download/v1.1.0-RC1/SHA256SUMS.txt) · [Previous beta](https://github.com/Fibly/Z-DRT-w-PM-EX/releases/tag/v1.0.0-beta)

Use one of the two ZIPs above. GitHub’s automatic source archives contain the PixelManager baseline and omit the complete Z-DRT setup.

## Set up Blender

1. Extract the ZIP into its own folder. Keep `config.ocio` and the LUT folders together.
2. Point Blender at the extracted `config.ocio` before starting it. The Windows example below applies only to Blender launched from that PowerShell window.
3. Open **Render Properties → Color Management**. Set **Display Device** to **sRGB** and **View Transform** to **Z-DRT**. If you already use the original Z-DRT compositor group, bypass it to avoid applying the look twice.

<details>
<summary>Launch Blender with the config on Windows</summary>

Adjust both paths to match your installation. This example uses Blender 5.1 and the Modern ZIP.

```powershell
$env:OCIO = 'C:\Color\Z-DRT-w-PM-EX-v1.1.0-RC1-modern\config.ocio'
& 'C:\Program Files\Blender Foundation\Blender 5.1\blender.exe'
```

Launch Blender normally from outside that PowerShell window to return to your usual config. Other hosts can load the same file through their OCIO preferences.

</details>

**If Z-DRT is missing**, check the config path, close Blender and relaunch it with the environment variable set. If the host rejects profile 2.5, use Legacy. A missing LUT error usually means part of the extracted folder was moved.

**Reopening an older project?** RC1 replaces the existing Z-DRT views. Saturated highlights can change. Keep your previous config folder intact and switch back to it to reproduce older renders.

## Which view should I use?

| Display → View | What it does |
|---|---|
| **sRGB → Z-DRT** | Standard SDR output with pure gamma 2.2. Use this for most work. |
| **Unclamped → Z-DRT Unclamped** | Preserves negative and above-white values through the final display encoding. Clamping the result to 0–1 gives the standard view. |
| **Unclamped → Raw Unclamped** | Passes values through unchanged for inspection. |

The monitor and display path can still clip the viewport. If Blender reports **HDR display not supported**, check the values in a float image before judging the unclamped output.

## How close is RC1 to the original?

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
