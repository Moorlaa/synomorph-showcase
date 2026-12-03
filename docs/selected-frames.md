# Selected image to image frames

These two composited output frames were extracted losslessly from a private workflow execution on 3 December 2026. They show selected transformations of approved source footage.

| Asset | Output frame, zero based | Output time | Dimensions |
| --- | ---: | ---: | --- |
| [Industrial night scene](../media/selected-img2img-night-road.png) | 439 | 18.2917 s | 1280 × 720 |
| [Transformed forest scene](../media/selected-img2img-forest.png) | 336 | 14.0000 s | 1280 × 720 |

The stills are selected composited results. They are not frame aligned before and after pairs, and they do not establish temporal consistency or musical timing.

## Execution evidence

The original Kaggle image processing and editing logic ran on a single Tesla T4 for diffusion. All 73 recorded image to image calls returned changed images, with no inference errors. The resulting 20 second H.264/AAC export contained 480 frames at 1280 × 720 and 24 fps and decoded completely. A compatibility adjustment selected the notebook's existing CPU compression path.

This records execution with those inputs. It is separate from the non generative Synomorph renderer checks and from any customer specific video model benchmark.

## Model provenance

- [RealVisXL V4.0 Lightning](https://huggingface.co/SG161222/RealVisXL_V4.0_Lightning/tree/39b41eff57c9d10c62119590901d6771863b426d), model card revision `39b41eff57c9d10c62119590901d6771863b426d`, OpenRAIL++.
- [SDXL fp16 VAE fix](https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/tree/207b116dae70ace3637169f1ddd2434b91b3a8cd), revision `207b116dae70ace3637169f1ddd2434b91b3a8cd`, MIT.

Model use restrictions apply. This repository distributes selected output images, not model weights or the private implementation. Rights in original contributions are reserved as described in [Rights](../RIGHTS.md); this is not a blanket claim of exclusive copyright in AI generated content. Source footage, music, prompts and private execution records are not distributed.

## Asset identities

```text
selected-img2img-night-road.png
SHA256 fd5a00b182128b8f2ba317b7a00b3f2bbff18f9938d56bd10b0638e935715084

selected-img2img-forest.png
SHA256 465511c3664088ddafdb059ffd50a54aad6f3c251e68aa3d449780ef4e245ced
```
