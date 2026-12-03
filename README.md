# Synomorph

**A hybrid generative music video system: local prompt refinement, external video generation and proprietary audiovisual processing.**

Synomorph is my audiovisual production system for Moorla. I built it around a specific creative workflow: describe the video, develop that direction into a generation prompt, create or import footage, then shape it around the music through my private editing and image to image pipeline.

## Selected creative work

[TSTYF, completed music film](https://www.youtube.com/watch?v=NgfX6W-jX7w), published on my artist channel, Moorla. This is a finished example of my audiovisual practice. The rendering checks below document software behaviour separately.

## Selected image to image frames

![Selected industrial night scene](media/selected-img2img-night-road.png)

![Selected transformed forest scene](media/selected-img2img-forest.png)

Selected output frames from my image to image video workflow. Existing footage passes through diffusion processing and the private editing pipeline before export. [Frame provenance and verification](docs/selected-frames.md).

![Synomorph audio editor preview](media/editor-preview.jpg)

*Actual editor interface in a local preview using synthetic media. The preview session is separate from the rendering checks below.*

## How it works

The description first goes through a **local language model**, guided by a prompt structure I developed. That stage turns the visual brief into a more controlled generation prompt. The enhanced prompt is then sent to an **external video generation API**.

Generated clips and imported footage feed a separate **music driven editing and finishing layer**, including image to image transformation. The artist can choose the audio passage, select clips, adjust the treatment and export the result. Generation supplies material; the private pipeline determines how that material becomes an edit.

[Architecture](architecture.md) · [Selected verification](TESTING.md) · [Synthetic export example](media/demo.mp4)

The editing and image to image layer grew out of my Kaggle audiovisual work. Related native workflows are documented in [Moorla visual tools](https://github.com/Moorlaa/moorla-visual-tools).

## My engineering work

1. Designed the creative workflow and the local prompt direction layer, including the prompting specification.
2. Integrated video generation services with job submission, status tracking, output retrieval and local media handling.
3. Developed the music driven editing and image to image processing pipeline.
4. Built the editing workflow around audio selection, waveform navigation, clip choice, treatment controls and preview/export.

**Stack across the private development versions:** JavaScript/React, Node.js/Express, Python, local language model inference, PyTorch/Diffusers, audio processing libraries and FFmpeg.

## Verified export example

A fresh check of the saved rendering worker produced an **8.000 second H.264/AAC video at 1280 × 720 and 24 fps** from synthetic audio and two generated test clips. A separate trim from 2 to 5 seconds produced the requested **3.000 second output**. Both files decoded completely without errors.

The checks verify duration, frame count, audio/video encoding and full file decodability through the non generative rendering path.

## About this repository

This showcase presents the product design across Synomorph's private development versions. It contains documentation and selected demonstration assets. The implementation, prompting specification, model configuration, editing methods, working media and credentials remain private.

No licence to the private implementation is granted by this repository.
