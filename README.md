# Synomorph

**Music-driven video editing for the Moorla creative workflow.**

I started Synomorph to make the music the starting point of an edit: choose a passage, work with its audio, select visual material, and render a cut without rebuilding the same setup in separate tools.

I have developed Synomorph from an early prototype into a newer React application. My work spans product direction, the editing interface, integration of audio and video processing, and continued development of the workflow. This repository documents the product; its implementation remains private.

![Synomorph editor with synthetic audio](media/editor-preview.jpg)

*Actual editor interface with synthetic audio in a local UI fixture; the rendering worker was verified separately.*

## The workflow

1. Import audio and choose the passage, with waveform navigation, trim points and fades.
2. Process the audio, then add or generate candidate video clips and choose which to use.
3. Set the editing style and sensitivity, render a video, then preview or download the result.

The interface keeps the audio selection and clip choices available while moving between stages. The current implementation includes local file uploads, processing status, clip selection, final rendering and MP4 delivery.

## Engineering scope

The application joins an interactive browser editor to background media processing. The public architecture is deliberately simple:

```text
React editor → local application API → private media workers → preview / MP4 export
```

**Stack:** React, Vite, Tailwind CSS, Node.js, Express, Python, FFmpeg and audio/video processing libraries. The local application also includes account and project handling. Third-party model integrations are dependencies, rather than models developed by me.

## Selected workflow verification

[Watch the synthetic export example](media/demo.mp4) · [Read the verification notes](TESTING.md)

The frontend builds from its saved dependency lockfile. The rendering worker produced an eight-second, 1280 × 720 H.264/AAC video at 24 fps from generated audio and two synthetic video sources. A separate trim check produced the requested three-second output. Both exports passed full-file decoding.

[Selected verification](TESTING.md) records export duration, frame counts and input-validation checks for this rendering path.

## Access

Product showcase with original interface screenshots and synthetic demonstration media. Implementation and processing methods remain private. [Rights](RIGHTS.md).
