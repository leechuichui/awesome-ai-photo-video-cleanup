# Awesome AI Photo & Video Cleanup

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-26734d.svg)](CONTRIBUTING.md)

A field guide to choosing a cleanup workflow. Start with the smallest edit that solves the problem. If a boom mic enters the top edge of a shot, a crop preserves the remaining scene. If it crosses a face, try a tracked mask on a short section and inspect the result frame by frame.

## Contents

- [Image inpainting and object removal](#open-source-image-inpainting--object-removal)
- [Background removal](#open-source-background-removal)
- [Super-resolution and face restoration](#open-source-super-resolution--face-restoration)
- [Video inpainting and cleanup](#open-source-video-inpainting--cleanup)
- [FFmpeg recipes](#ffmpeg-recipes)
- [Browser tools](#browser-based-online-tools-no-setup-required)
- [Responsible use](#responsible-use-copyright--ai-disclosure-guidelines)

## Choose a starting point

| What needs to change? | First pass | What to inspect |
| --- | --- | --- |
| A cable against brickwork | Expand a mask just beyond the cable and try LaMa. | Broken mortar lines and surviving shadows |
| A product on a busy backdrop | Export a transparent cutout with rembg. | Fringes on both black and white backgrounds |
| A small archival portrait | Keep the scan and compare several restoration strengths. | Changes to identity, eyes and printed text |
| An obstruction moving across a shot | Split at cuts and use a video model on one shot at a time. | Flicker and smearing when the subject reappears |

The sections below cover open-source software and related research releases. Some projects restrict commercial use or distribute weights under separate terms. Check the license for the exact code, checkpoint and intended use. This list's MIT license covers only its own content.

## Open-Source Image Inpainting & Object Removal

- [LaMa](https://github.com/advimman/lama) fills masked regions using Fourier convolutions. A useful baseline for large gaps in repeated textures such as fences or windows.
- [IOPaint](https://github.com/Sanster/IOPaint) provides a local painting interface for trying several inpainting models. Use the same mask to compare candidates.
- [MAT](https://github.com/fenglinglwb/MAT) uses a mask-aware transformer for large holes. Check the published training domains before choosing a checkpoint.
- [PowerPaint](https://github.com/open-mmlab/PowerPaint) supports object removal, insertion and outpainting. Select the removal task when the goal is a continuation of the background.
- [Stable Diffusion Inpainting via Diffusers](https://github.com/huggingface/diffusers) supports text-guided fills. Fix the seed while changing the mask or prompt to isolate the effect of each edit.

## Open-Source Background Removal

- [rembg](https://github.com/danielgatis/rembg) offers a command line and Python API for single images and batches. After installation, try `rembg i input.jpg cutout.png` and inspect the alpha channel.
- [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) targets high-resolution foreground segmentation. Compare thin boundaries at the output's actual delivery size.
- [DIS](https://github.com/xuebinqin/DIS) provides the IS-Net reference implementation and a dataset for highly detailed object masks. Useful for evaluating silhouettes with many small gaps.
- [BRIA RMBG 2.0](https://huggingface.co/briaai/RMBG-2.0) is a related pretrained option with a gated model card. Review its non-commercial terms and commercial licensing requirements before use.

## Open-Source Super-Resolution & Face Restoration

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) targets real-world degradation. Compare a general model with the animation-specific weights for illustrated material.
- [SwinIR](https://github.com/JingyunLiang/SwinIR) offers separate checkpoints for denoising, JPEG artifact reduction and super-resolution. Match the checkpoint to the damage.
- [GFPGAN](https://github.com/TencentARC/GFPGAN) uses a generative face prior to reconstruct degraded portraits. Compare facial features against the source before accepting an edit.
- [CodeFormer](https://github.com/sczhou/CodeFormer) exposes a fidelity weight for face restoration. Try two settings side by side and retain the original for reference.

Upscaling can invent plausible lettering or facial details. Never treat reconstructed details as evidence.

## Open-Source Video Inpainting & Cleanup

- [ProPainter](https://github.com/sczhou/ProPainter) propagates information across frames. Try a short clip where the hidden background becomes visible, then check fast motion and occlusions.
- [E2FGVI](https://github.com/MCG-NKU/E2FGVI) uses flow-guided inpainting. Check whether your chosen variant resizes the input before comparing results at full resolution.
- [Real-BasicVSR](https://github.com/ckkelvinchan/RealBasicVSR) restores degraded video across frames. Use it for noise and low resolution after any masked edits.
- [FFmpeg](https://github.com/FFmpeg/FFmpeg) handles deterministic crops, filtering and export. See the [filter reference](https://ffmpeg.org/ffmpeg-filters.html) for parameter ranges.

### FFmpeg recipes

These examples use an FFmpeg build with libx264. They write separate outputs and keep the first audio stream if present. Preview a short section before processing a long file.

**Trim a border.** For an even-sized landscape clip, remove 16 pixels from each side and 8 from the top and bottom. This changes the frame dimensions.

```sh
ffmpeg -i input.mp4 -map 0:v:0 -map '0:a:0?' \
  -vf "crop=iw-32:ih-16:16:8" -c:v libx264 -crf 18 -c:a copy cropped.mp4
```

**Test a light denoise pass.** Export five seconds and inspect moving hair, grass and fine grain. Reduce the temporal strengths (the last two values) if edges leave trails.

```sh
ffmpeg -i input.mp4 -t 5 -map 0:v:0 -map '0:a:0?' \
  -vf "hqdn3d=1.5:1.5:3:3" -c:v libx264 -crf 18 -c:a copy preview.mp4
```

## Browser-Based Online Tools (No Setup Required)

Check upload policies, retention and export limits before using a hosted service. Keep confidential material on an approved device.

| Tool | Useful for | Practical check |
| --- | --- | --- |
| [remove.bg](https://www.remove.bg/) | Redirects to Canva for automatic background removal | Inspect hair and translucent edges on the intended backdrop. |
| [Cleanup.pictures](https://cleanup.pictures/) | Brush-based object removal | Include the object's shadow in the mask. |
| [TinyPNG](https://tinypng.com/) | Compressing web images | Compare gradients after compression. |
| [Squoosh](https://squoosh.app/) | Comparing codecs locally in the browser | Adjust quality while viewing a detailed region at 100%. |
| [MochaEraser](https://mochaeraser.com/) | [Photo overlays](https://mochaeraser.com/watermark-remover/), [backgrounds](https://mochaeraser.com/background-remover/), [camera dates](https://mochaeraser.com/remove-date-stamp-from-photo/) and [Gemini corner marks](https://mochaeraser.com/gemini-watermark-remover/) | For authorized video edits, check [Sora overlays](https://mochaeraser.com/sora-watermark-remover/) and [burned-in subtitles](https://mochaeraser.com/video-subtitle-remover/) across several frames. |

**Disclosure:** The maintainer of this list also maintains MochaEraser. Entries are grouped by task and are unranked.

## Responsible Use, Copyright & AI Disclosure Guidelines

- Edit only material you own or have permission to modify. A license to view or share a file may exclude editing.
- Preserve required attribution, copyright notices, provenance and AI disclosures. Check platform rules before changing visible labels. Keep accessible captions available when revising subtitles.
- Keep the source file, masks and export settings. Label synthetic reconstruction when it could affect how viewers interpret a scene.
- For documentary, legal or historical work, provide access to the original and describe material changes.

See [Contributing](CONTRIBUTING.md) to suggest a resource or report a broken link.
