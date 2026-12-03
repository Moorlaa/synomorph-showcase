# Source footage and processed results

These comparisons make the starting material visible. My contribution is the proprietary music led editing, img2img orchestration, compositing and finishing workflow. External models supply the underlying generation and diffusion processing. Selected images are creative examples; complete video episodes are needed to judge motion and musical timing.

## Planet sequence

| Before img2img | After processing and finishing |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/planet-before.jpg" alt="Generated planet footage before img2img" width="400"> | <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-planet-img2img.jpg" alt="Planet scene after proprietary img2img and finishing" width="400"> |

**Generated footage through Synomorph → proprietary img2img and music led finishing.** Synomorph integrates the external generation service; RealVisXL supplies diffusion processing within my own editing/compositing workflow. The pair follows the recorded correspondence between source and output frames. It is a creative comparison; exact pixel alignment between model input and output is not established. [Comparison and provenance](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md).

The source footage was generated through Synomorph, as identified by its creator, Matteo Orlandin. Synomorph integrates an external generation service; the reviewed record does not identify that clip's external model/provider/revision.

The execution log maps decoded source frame 162 at 30 fps (requested source time 5.3863 s) to global output frame 207, excerpt frame 91 at 24 fps. A fresh img2img call occurred at that output point. The final image includes luminance matching, temporal stabilization and compositing. The displayed source is decoded from the recorded source frame. It is not a recovered copy of the exact preprocessed model input tensor; identity of the model input pixels was not established. This is separate from the current Mac port quality work and its visual acceptance.

## Forest to industrial scenes

| Corresponding source | Composited result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/forest-before-skyline.jpg" alt="Forest source corresponding to the skyline result" width="400"> | <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-img2img-forest.png" alt="Industrial skyline result" width="400"> |

**Forest → industrial skyline.** Source at approximately 6.00 s; composited output at 14.00 s (frame 336 at 24 fps). Source time is reconstructed from the effective executed editing plan. This illustrates reconstructed timing; exact pixel alignment between input and output is not established.

| Corresponding source | Composited result |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/forest-before-industrial-night.jpg" alt="Forest source corresponding to the industrial night result" width="400"> | <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-img2img-night-road.png" alt="Industrial night result" width="400"> |

**Forest → industrial night scene.** Source at approximately 3.99 s; composited output at 18.29 s (frame 439 at 24 fps). Source time is reconstructed from the effective executed editing plan and corroborated by adjacent untreated output frames. Both results come from the forest source. Filenames are retained for existing links; they do not describe the source scene.

## Execution and model provenance

The planet selection belongs to a distinct RealVisXL V4.0 Lightning img2img study with 21 calls. The forest results belong to a separate execution with 73 calls on a single Tesla T4, with no recorded inference errors. Its H.264/AAC output lasting 20 seconds contains 480 frames at 1280 × 720, 24 fps and decodes completely. A compatibility adjustment selected the notebook's existing CPU compression path. These counts are separate from synthetic Synomorph renderer checks and from historical finished excerpts.

- [RealVisXL V4.0 Lightning](https://huggingface.co/SG161222/RealVisXL_V4.0_Lightning/tree/39b41eff57c9d10c62119590901d6771863b426d), revision `39b41eff57c9d10c62119590901d6771863b426d`, OpenRAIL++.
- [SDXL fp16 VAE fix](https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/tree/207b116dae70ace3637169f1ddd2434b91b3a8cd), revision `207b116dae70ace3637169f1ddd2434b91b3a8cd`, MIT.

Kaggle was the CUDA GPU hosting environment for these notebook runs. My algorithm, prompt specifications and implementation remain private. Selected source stills are published for this comparison; full source footage, working music, prompts/configuration and execution logs are not distributed. Model use restrictions apply. [Media and implementation rights](../RIGHTS.md).

The web source stills are proportionally resized and JPEG encoded, without cropping or added creative treatment. The results are selected composited outputs. The original source and full resolution result identities are retained privately; the existing public result PNG identities remain:

```text
selected-img2img-night-road.png
SHA256 fd5a00b182128b8f2ba317b7a00b3f2bbff18f9938d56bd10b0638e935715084

selected-img2img-forest.png
SHA256 465511c3664088ddafdb059ffd50a54aad6f3c251e68aa3d449780ef4e245ced
```
