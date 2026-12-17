# Synomorph

I built Synomorph for my songs as Moorla. A clip can look right on its own and still feel wrong against a vocal. I wanted to work on the footage and the timing of the cut together.

[**View the project slide**](docs/Synomorph.pdf) · [Compare three scenes](docs/selected-frames.md) · [Watch earlier edits with sound](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md)

## From generated footage to a finished treatment

| Generated footage | After processing and compositing |
| --- | --- |
| [![Source landscape with two planets](media/planet-before.jpg)](docs/selected-frames.md) | [![Towers appear along the horizon](media/selected-planet-img2img.jpg)](docs/selected-frames.md) |

The two frames come from the same scene. I used an external service for the source footage and RealVisXL in my own editing and compositing work. [Frame record](docs/selected-frames.md) · [Forest to industrial scenes](docs/selected-frames.md#forest-to-industrial-scenes)

## My engineering work

I designed the creative workflow, integrated video generation services and built the tools for selecting a passage, directing the visual treatment and previewing the edit. The editor works with generated clips and imported footage.

<img src="media/editor-preview.jpg" alt="Synomorph editor with waveform and clip controls, shown with synthetic media" width="640">

*The editor in a local session with synthetic media.*

## Recorded renderer checks

I rendered synthetic video and audio for 5, 10 and 15 seconds at 24 frames per second. The three files decoded in full with **120, 240 and 360 frames**. I also checked how the editor handled missing audio, a damaged video and an empty selection. It rejected each one.

[Renderer checks](TESTING.md) · [Eight-second test export](media/demo.mp4) · [Earlier selections](docs/selected-excerpts.md) · [Native video tools](https://github.com/Moorlaa/moorla-visual-tools)

React · Node.js · Python · PyTorch · Diffusers · FFmpeg

[Media and implementation rights](RIGHTS.md)
