# Synomorph

**A hybrid generative music video system: local prompt refinement, external video generation and proprietary audiovisual processing.**

Synomorph is my audiovisual production system for Moorla. I built it around a specific creative workflow: describe the video, develop that direction into a generation prompt, create or import footage, then shape it around the music through my editing and image to image pipeline.

## Original Kaggle motion

[**Watch three original RealVisXL video excerpts**](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md). These historical outputs come from my earlier Kaggle workflow, using RealVisXL and my own algorithm for music driven editing and audiovisual finishing.

They show the earlier audiovisual work from which the finishing layer developed. Synomorph's generation architecture and synthetic renderer checks are documented separately below.

## Selected creative work

[TSTYF, completed music film](https://www.youtube.com/watch?v=NgfX6W-jX7w), published on my artist channel, Moorla. This is a finished example of my audiovisual practice. The rendering checks below document software behaviour separately.

## Earlier short music video selections

| Architectural transformation | Concert visual treatment |
| --- | --- |
| [![Architectural transformation](media/selected-original-01.jpg)](media/selected-original-01.mp4) | [![Concert visual treatment](media/selected-original-02.jpg)](media/selected-original-02.mp4) |
| [Play the 3.08 second excerpt](media/selected-original-01.mp4) | [Play the 3.58 second excerpt](media/selected-original-02.mp4) |

Earlier short selections from the same historical Kaggle / RealVisXL exports, with their original audio and timing. The first shows architectural transformation; the second shows a graphic concert treatment. [Selection and technical scope](docs/selected-excerpts.md).

## Selected image to image frames

| Industrial night | Industrial skyline | Alien landscape |
| --- | --- | --- |
| ![Selected industrial night scene](media/selected-img2img-night-road.png) | ![Selected industrial skyline](media/selected-img2img-forest.png) | ![Selected alien landscape](media/selected-planet-img2img.jpg) |

Selected output frames from my image to image video workflow. Existing footage passes through diffusion processing and the editing pipeline before export. [Earlier frame provenance and verification](docs/selected-frames.md) · [Alien landscape study](docs/selected-excerpts.md#separate-image-to-image-study).

![Synomorph audio editor preview](media/editor-preview.jpg)

*Actual editor interface in a local preview using synthetic media. The preview session is separate from the rendering checks below.*

## How it works

The description first goes through a **local language model**, guided by a prompt structure I developed. That stage turns the visual brief into a more controlled generation prompt. The enhanced prompt is then sent to an **external video generation API**.

Generated clips and imported footage feed a separate **music driven editing and finishing layer**, including image to image transformation. The artist can choose the audio passage, select clips, adjust the treatment and export the result. Generation supplies material; the finishing pipeline determines how that material becomes an edit.

[Architecture](architecture.md) · [Selected verification](TESTING.md) · [Synthetic export example](media/demo.mp4)

The editing and image to image layer grew out of my Kaggle audiovisual work. Related native workflows are documented in [Moorla visual tools](https://github.com/Moorlaa/moorla-visual-tools).

## My engineering work

1. Designed the creative workflow and the local prompt direction layer, including the prompting specification.
2. Integrated video generation services with job submission, status tracking, output retrieval and local media handling.
3. Developed the music driven editing and image to image processing pipeline.
4. Built the editing workflow around audio selection, waveform navigation, clip choice, treatment controls and preview/export.

**Stack across the private development versions:** JavaScript/React, Node.js/Express, Python, local language model inference, PyTorch/Diffusers, audio processing libraries and FFmpeg.

## Recorded renderer checks

The **3 December 2026** record reports **5.000, 10.000 and 15.000 second H.264/AAC exports at 1280 × 720 and 24 fps**, with 120, 240 and 360 frames and complete decoding. Missing audio, corrupt video and empty selections were rejected. These checks used synthetic video test charts and a synthesized soundtrack through the saved non generative rendering path.

The earlier **27 November 2026** record includes an **8.000 second H.264/AAC export at 1280 × 720 and 24 fps** from synthetic audio and two synthetic test clips. A separate trim from 2 to 5 seconds produced the requested **3.000 second output**. Both files decoded completely without errors. The [eight second synthetic export](media/demo.mp4) remains available as that dated renderer example.

The checks verify duration, frame count, encoding and full file decodability. They are separate from creative output selection and from generative model quality or deployment benchmarks. [Full dated record](TESTING.md).

## About this repository

This showcase presents the product design across Synomorph's development versions. It contains documentation and selected demonstration assets. It does not publish the Synomorph implementation, prompting specification, model configuration, editing methods, working source media or credentials. Historical Kaggle outputs retain their own provenance.

Publishing selected outputs does not grant a licence to proprietary implementation or working materials.
