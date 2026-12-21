<a name="synomorph"></a>

<img src="docs/synomorph.png" alt="Synomorph. Generative video editing." width="100%">

# How I cut generated footage to my vocals

When I sing a line, I can hear where the image should change. I built **Synomorph** to choose that moment in my own music videos as Moorla. I can select a passage of the song, try a different look on the same shot and play the cut against the vocal.

[**View the project slide**](docs/Synomorph.pdf) · [Compare three scenes](docs/selected-frames.md) · [Watch earlier notebook edits with sound](https://github.com/Moorlaa/moorla-visual-tools/blob/main/docs/kaggle-video-excerpts.md)

## From generated footage to a finished treatment

| Generated footage | After processing and compositing |
| --- | --- |
| [<img src="media/planet-before.jpg" alt="Source landscape with two planets" width="390">](docs/selected-frames.md) | [<img src="media/selected-planet-img2img.jpg" alt="Towers appear along the horizon" width="390">](docs/selected-frames.md) |

Look at the horizon. Towers appear where the original landscape was empty. Both frames come from the same scene. An external service generated the source footage. I used RealVisXL to redraw images and my editor to combine and time them.

[Frame record](docs/selected-frames.md) · [Forest to industrial scenes](docs/selected-frames.md#forest-to-industrial-scenes)

## My engineering work

I designed the editing workflow, integrated the video generation services and built the controls for selecting clips, changing their appearance and previewing the result against a song. I can also import footage I already have. [How the parts fit together](architecture.md)

<img src="media/editor-preview.jpg" alt="Synomorph editor with waveform and clip controls, shown with synthetic media" width="640">

*The editor in a local session with synthetic media.*

## Recorded renderer checks

I tested the exporter with synthetic video and audio for 5, 10 and 15 seconds at 24 frames per second. The three files decoded in full with **120, 240 and 360 frames**. I also checked how the editor handled missing audio, a damaged video and an empty selection. It rejected each one. These checks cover file handling and timing. The scenes above show the separate creative work.

[Renderer checks](TESTING.md) · [Eight-second test export](media/demo.mp4) · [Earlier selections](docs/selected-excerpts.md) · [Native video tools](https://github.com/Moorlaa/moorla-visual-tools)

React · Node.js · Python · PyTorch · Diffusers · FFmpeg

[Media and implementation rights](RIGHTS.md)
