# Synomorph architecture

Synomorph connects creative direction, generative footage and music driven finishing in one workflow. I designed the stages so that the artist's brief, the generation provider and the final editing behavior have distinct roles.

```mermaid
flowchart LR
    Brief[Artist's visual brief] --> Local[Local prompt direction model]
    Local --> API[External video generation API]
    API --> Clips[Generated clips]
    Footage[Imported footage] --> Edit[Private editing and image to image pipeline]
    Clips --> Edit
    Music[Artist's music and chosen passage] --> Edit
    Controls[Clip selection and treatment controls] --> Edit
    Edit --> Output[Preview and video export]
```

## Local creative direction

A locally running language model reworks the user's description using a prompting specification I developed for the intended visual workflow. The model is a third party component; the prompt direction design and its integration are my work.

The resulting prompt is sent to an external generation service. Local prompt preparation and the external video generation request are separate stages: the local language model prepares the creative direction; the provider supplies generated footage. The private prompting specification stays out of this showcase.

## Generation and media handling

The application submits the external generation job, tracks its status, retrieves the completed video and stores it for use in the edit. Generated assets then enter the same selection workflow as imported clips. This gives the generation stage a clear lifecycle before the material reaches the private finishing pipeline.

The editor carries audio selection and clip choices between stages. Waveform navigation, trims, fades, clip selection and treatment controls give the artist direct control over the material being prepared for the final render.

## Private editing and finishing

Audio, selected visual material and treatment controls enter my private processing layer. It handles the music driven edit and image to image transformation before producing a previewable video export.

The public architecture intentionally stops at those responsibilities. It does not disclose prompt text, model settings, analysis rules, editing decisions, transformation logic or implementation code.

The editing and image to image layer grew out of my original audiovisual work. [Moorla visual tools](https://github.com/Moorlaa/moorla-visual-tools) documents related native interfaces and deployments of that work.

## Engineering evidence

This architecture follows the product's development across private implementations: local model integration, provider orchestration and the later React/Python editing system.

[Selected verification](TESTING.md) records fresh export checks against the saved rendering worker. The interface preview uses a labelled synthetic media session.


## Selected source/result example

The [planet comparison](docs/selected-frames.md#planet-sequence) follows footage generated through Synomorph into my proprietary img2img and music led finishing path. The external source-generation model/provider is not identified in this record. Kaggle supplied CUDA GPU compute for the recorded notebook img2img run; it is infrastructure context, separate from the algorithm and application architecture.
