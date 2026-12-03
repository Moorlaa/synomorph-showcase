# Synomorph

**A hybrid generative music video system: local prompt refinement, external video generation and proprietary audiovisual processing.**

Synomorph is my audiovisual production system for Moorla. I built it around a specific creative workflow: describe the video, develop that direction into a generation prompt, create or import footage, then shape it around the music through my editing and image to image pipeline.

## From generated footage to a finished treatment

| Before img2img | After processing and finishing |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/planet-before.jpg" alt="Generated planet footage before img2img" width="400"> | <img src="https://raw.githubusercontent.com/Moorlaa/synomorph-showcase/main/media/selected-planet-img2img.jpg" alt="Planet scene after proprietary img2img and finishing" width="400"> |

**Generated footage through Synomorph → proprietary img2img and music led finishing.** Synomorph integrates the external generation service; RealVisXL supplies diffusion processing within my own editing/compositing workflow. The pair follows the recorded correspondence between source and output frames. It is a creative comparison; exact pixel alignment between model input and output is not established. [Comparison and provenance](https://github.com/Moorlaa/synomorph-showcase/blob/main/docs/selected-frames.md).

[Two further source/result comparisons](docs/selected-frames.md#forest-to-industrial-scenes) show forest footage transformed into industrial scenes, with reconstructed correspondence in source time clearly labelled.

## Original audiovisual work

[Watch three continuous visual excerpts](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md), with original audio and provenance. These historical outputs use RealVisXL and my own algorithm for music led editing and audiovisual finishing. Kaggle supplied CUDA GPU compute for the recorded notebook workflow.

The historical excerpts, later img2img execution records, native port and Synomorph renderer checks have separate histories. [Earlier short selections](docs/selected-excerpts.md) remain available as additional creative examples.

<img src="media/editor-preview.jpg" alt="Synomorph audio editor preview" width="400">

*Actual editor interface in a local preview using synthetic media. The preview session is separate from the rendering checks below.*

## How it works

The description first goes through a **local language model**, guided by a prompt structure I developed. That stage turns the visual brief into a more controlled generation prompt. The enhanced prompt is then sent to an **external video generation API**.

Generated clips and imported footage feed a separate **music driven editing and finishing layer**, including image to image transformation. The artist can choose the audio passage, select clips, adjust the treatment and export the result. Generation supplies material; the finishing pipeline determines how that material becomes an edit.

[Architecture](architecture.md) · [Selected verification](TESTING.md) · [Synthetic export example](media/demo.mp4)

The editing and image to image layer grew out of my original audiovisual processing work. Related native workflows are documented in [Moorla visual tools](https://github.com/Moorlaa/moorla-visual-tools).

## My engineering work

1. Designed the creative workflow and the local prompt direction layer, including the prompting specification.
2. Integrated video generation services with job submission, status tracking, output retrieval and local media handling.
3. Developed the music driven editing and image to image processing pipeline.
4. Built the editing workflow around audio selection, waveform navigation, clip choice, treatment controls and preview/export.

**Stack across the private development versions:** JavaScript/React, Node.js/Express, Python, local language model inference, PyTorch/Diffusers, audio processing libraries and FFmpeg.

## Recorded renderer checks

The **3 December 2026** record reports **H.264/AAC exports lasting 5.000, 10.000 and 15.000 seconds at 1280 × 720 and 24 fps**, with 120, 240 and 360 frames and complete decoding. Missing audio, corrupt video and empty selections were rejected. These checks used synthetic video test charts and a synthesized soundtrack through the saved rendering path with generation disabled.

The earlier **27 November 2026** record includes an **H.264/AAC export lasting 8.000 seconds at 1280 × 720 and 24 fps** from synthetic audio and two synthetic test clips. A separate trim from 2 to 5 seconds produced the requested **3.000 second output**. Both files decoded completely without errors. The [synthetic export lasting eight seconds](media/demo.mp4) remains available as that dated renderer example.

The checks verify duration, frame count, encoding and full file decodability. They are separate from creative output selection and from generative model quality or deployment benchmarks. [Full dated record](TESTING.md).

## About this repository

This showcase presents the product design across Synomorph's development versions. It contains documentation and selected demonstration assets. It does not publish the Synomorph implementation, prompting specification, model configuration, editing methods, working source media or credentials. Historical Kaggle outputs retain their own provenance.

Publishing selected outputs does not grant a licence to proprietary implementation or working materials.

